# 🛠️ Troubleshooting

개발 중 겪은 문제와 원인, 해결 방법을 기록한다. 같은 문제를 다시 겪지 않기 위한 메모다.

***

## 1. 주문 상세 → 주문 내역으로 돌아올 때 화면이 멈추고 깨지는 듯 보임

### 문제

주문 내역에서 주문 상세로 들어갔다가 다시 주문 내역으로 돌아오면,

- 돌아오는 데 시간이 오래 걸리고
- 제목("주문 내역")과 "데모 회원님의 주문 N건" 문구까지 **화면 전체가 사라졌다가 다시 그려졌다.**

사용자에게는 화면이 순간적으로 멈추고 깨지는 것처럼 보인다. 바뀌는 것은 주문 데이터뿐인데, 데이터와 상관없는 제목까지 다시 그려지는 것이 문제였다.

### 원인

원인은 두 가지가 겹쳐 있었다.

**① 돌아가기 링크가 한 번 더 이동했다.**
주문 상세의 "← 마이페이지로" 링크가 `/mypage`로 가도록 되어 있었다. 로그인 상태에서 `/mypage`는 다시 `/mypage/orders`로 이동(redirect)한다. 그래서 `/mypage` 화면을 그리기 시작 → 이동 → 주문 내역 화면을 처음부터 그리는 과정을 거쳐, 화면 전체를 두 번 그리고 시간도 그만큼 더 걸렸다.

**② 화면 전체가 하나의 로딩 단위였다.**
주문 내역 페이지 전체(제목 + 건수 + 필터 + 카드)를 `<Suspense>` 하나로 감싸고, 로딩 중에는 카드 모양 스켈레톤만 보여 주었다. 데이터를 기다리는 동안 데이터가 필요 없는 제목까지 스켈레톤으로 바뀌었다가 다시 나타났다.

```
변경 전
<Suspense fallback={카드 스켈레톤}>      ← 페이지 전체가 여기 들어 있음
  제목 · "데모 회원님의 주문 N건" · 필터 · 카드
</Suspense>
```

### 해결

**① 돌아가기 링크를 목적지로 바로 보낸다.**
회원(로그인 상태)은 "← 주문 내역으로" 링크로 `/mypage/orders`에 바로 이동한다. 비회원 조회로 들어온 경우만 기존처럼 "← 마이페이지로"를 쓴다. 중간 이동(redirect)이 없어져 화면을 한 번만 그린다.

**② 데이터가 필요한 부분만 Suspense로 나눈다.**
화면 틀(제목, "님의 주문 …건" 문구)은 데이터 없이 바로 그리고, 데이터가 필요한 곳만 각각 나중에 채운다.

```
변경 후
제목 "주문 내역"                       ← 바로 그림 (데이터 없음)
"데모 회원님의 주문 [N]건"
                    └ <Suspense> 건수 숫자만
<Suspense fallback={필터 + 카드 자리}>  ← 실제와 같은 높이의 자리 표시
  상태 필터 · 주문 카드
</Suspense>
```

- 빌드 결과도 `/mypage/orders`가 **부분 사전 렌더링(Partial Prerender)** 으로 바뀌었다. 화면 틀은 미리 만들어 두고, 데이터 부분만 요청 때 채운다.
- 자리 표시(fallback)는 실제 필터 · 카드와 같은 높이로 두어, 데이터가 들어올 때 아래 내용이 밀리지 않게 했다.

**③ 주문 목록을 캐시한다.**
주문 목록 조회를 `'use cache'` + `cacheTag('orders')`로 캐시했다. 매번 DB를 읽지 않고, 주문이 생길 때(주문 생성 Server Action) `updateTag('orders')`로 갱신한다. 관리자 화면에서 주문 상태를 바꾸는 Server Action도 같은 태그를 갱신해야 한다.

### 결과

상세 → 주문 내역 이동을 3번 반복해 측정했다 (헤드리스 Chrome, 25ms 간격 기록).

- 이동 경로: `상세 → /mypage → /mypage/orders`(두 번 이동)에서 `상세 → /mypage/orders`(한 번)로 줄었다.
- 카드가 보이기까지 약 84ms (개발 서버 기준)
- 이동 중 제목이 사라진 순간: 0회

### 배운 점

- **Suspense 경계는 "데이터가 필요한 가장 작은 단위"로 둔다.** 페이지 전체를 감싸면 데이터와 상관없는 부분까지 로딩 화면이 된다.
- **링크는 최종 목적지로 바로 보낸다.** 중간에 redirect를 거치면 사용자는 화면을 두 번 보게 된다.
- **자리 표시는 실제 내용과 같은 크기로 만든다.** 크기가 다르면 데이터가 들어올 때 화면이 밀린다.

***

## 2. `usePathname()` outside of `<Suspense>` 빌드 에러

### 문제

마이페이지 아이콘에 로그인 드롭 메뉴를 붙인 뒤, 주문 상세(`/mypage/orders/[orderNo]`)에서 서버 로그에 다음 에러가 났다. 브라우저 콘솔에는 보이지 않고 서버 로그에만 찍혔다.

```
Error: Route "/mypage/orders/[orderNo]": Next.js encountered URL data `usePathname()`
in a Client Component outside of `<Suspense>`.
```

### 원인

로그인 상태(쿠키)는 요청 때만 알 수 있어 아이콘을 `<Suspense>`로 감쌌는데, **로딩 중에 보여 줄 대체 아이콘(fallback)이 현재 주소를 읽는 컴포넌트(`usePathname`)를 그대로 썼다.** fallback은 Suspense 경계 *바깥*에서 그려지므로, Next.js 16(Cache Components)에서는 주소를 읽는 코드가 경계 밖에 있는 것으로 판단해 사전 렌더링을 막는다.

### 해결

fallback을 주소를 읽지 않는 단순한 링크(`AccountMenuFallback`)로 분리했다. 실제 아이콘(현재 위치 표시, 로그인 시 드롭 메뉴)은 Suspense 안에서만 그린다.

### 배운 점

- **Suspense의 fallback도 경계 바깥 코드다.** fallback에는 `usePathname` · `useSearchParams`처럼 요청 시점 값을 읽는 컴포넌트를 넣지 않는다.
- 화면 확인은 브라우저 콘솔뿐 아니라 **서버 로그와 `pnpm build`까지** 본다.

***

<details>
<summary>💻 Code</summary>

- 주문 내역: `src/features/shop/mypage/components/MemberOrderList.tsx`, `src/app/(shop)/mypage/orders/page.tsx`
- 돌아가기 링크: `src/features/shop/mypage/components/OrderDetail.tsx`
- 주문 목록 캐시: `src/server/services/order/member.ts`
- 마이페이지 아이콘: `src/features/shop/layout/AccountMenu.tsx`, `AccountEntry.tsx`
</details>

<details>
<summary>📎 Reference</summary>

- [Next.js — Suspense와 스트리밍](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Next.js — use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache)
</details>
