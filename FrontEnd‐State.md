# 🔀 State

## 상태 관리 구조

상태를 **서버 상태**와 **클라이언트 상태**로 나누고, 각각 다른 도구가 맡는다.

구분 | 데이터 | 저장 위치 | 관리 도구
-- | -- | -- | --
Server State | 상품, 주문, 주문 상태 | PostgreSQL | TanStack Query
Client State | 장바구니, 상품 옵션 선택 | 브라우저 localStorage | Zustand
Local State | 주문서 입력, UI 상태 | 컴포넌트 | React state

***

## TanStack Query

### 선택 이유

관리자가 상품이나 주문 상태를 변경하면 목록 화면에 바로 반영되어야 한다.
캐싱, 재요청, mutation 이후 동기화가 필요하므로 서버 상태 관리를 TanStack Query에 맡긴다.

### 사용 방식

- Server Component에서 미리 조회한 데이터를 `dehydrate` → `HydrationBoundary`로 Query 캐시에 넘겨 첫 화면을 바로 표시한다.
- 변경은 `useMutation` → Server Action 호출 → 성공 시 `invalidateQueries`로 목록을 갱신한다.
- `staleTime`을 설정해 서버에서 받은 첫 데이터를 화면이 뜨자마자 다시 요청하지 않게 한다.

### 규칙

Next.js 16은 Cache Components가 기본이라, Server Component에서 조회한 데이터는 서버 캐시(`'use cache'` + `cacheTag`)에 남는다. 그래서 데이터를 바꾼 뒤에는 두 캐시를 각각 갱신한다.

캐시 | 갱신 방법
-- | --
서버 캐시 (Server Component에서 조회한 데이터) | Server Action 안에서 `updateTag(<tag>)`
클라이언트 캐시 (TanStack Query로 들고 있는 목록) | `useMutation` 성공 시 `invalidateQueries`

- 같은 데이터를 두 경로로 그리지 않는다. 화면마다 서버 조회(Server Component)와 클라이언트 조회(TanStack Query) 중 하나를 고른다.

***

## URL 상태 — 목록의 카테고리 · 검색어 · 정렬

상품 목록의 필터 상태는 store가 아니라 **주소(`?category=&q=&sort=`)** 에 둔다. 새로고침 · 뒤로 가기 · 링크 공유에서 같은 화면이 나오고, 서버 컴포넌트가 같은 값을 바로 읽어 조회하기 때문이다.

- 정렬(`sort=latest|popular`)의 기본값은 인기순이라 주소에서 뺀다. 모르는 값은 인기순으로 처리한다.
- 카테고리 칩 · 검색어 지우기를 눌러도 정렬은 유지한다.
- 정렬 메뉴는 클라이언트 컴포넌트가 `router.push`로 주소만 바꾸고, 목록은 서버가 다시 그린다. `useSearchParams`를 쓰므로 Suspense 안에 둔다.

***

## Zustand

### 선택 이유

클라이언트 상태는 장바구니, 상품 옵션처럼 단순한 전역 상태가 대부분이다.
Jotai처럼 atom 단위로 나누기보다, 장바구니의 상태와 action(담기 · 수량 변경 · 삭제)을 **하나의 store로 묶는 편이 도메인을 이해하기 쉽다**고 판단했다.
초기 설정과 보일러플레이트가 적고 `persist` 적용이 간단해, 개발 속도가 핵심인 이 프로젝트에 맞는다.

### Hydration 처리

`persist`로 저장한 장바구니는 브라우저에만 있어서, 서버가 그린 화면(빈 장바구니)과 브라우저 화면이 달라지는 hydration 불일치가 생길 수 있다.
TanStack Query의 hydration은 서버 데이터만 다루므로 이 문제를 해결하지 않는다.

```
persist 옵션: skipHydration: true
 └─ 클라이언트에서 useEffect → useCartStore.persist.rehydrate()
```

### 장바구니 store

- 저장 키 `pine-bakery-cart`(localStorage). 같은 상품이라도 **포장 옵션(선물 포장)이 다르면 별도 줄**이다 (구분 기준: 상품 id + giftWrap).
- store에는 표시용 상품 정보(이름 · 가격 · 이미지 등 `Product`의 일부)를 스냅샷으로 담는다. 금액은 아래처럼 서버가 다시 계산한다.
- 쇼핑몰 레이아웃의 한 컴포넌트(`CartHydrator`)가 마운트 후 한 번 `rehydrate()`를 호출하고, 수량 배지는 0이면 그리지 않으므로, 서버 렌더(빈 장바구니)와 hydration 직후 화면이 일치하고 그 뒤에 수량이 나타난다.

### 장바구니 금액

장바구니는 브라우저에 저장되므로 사용자가 가격을 바꿔 보낼 수 있다.
주문 금액은 클라이언트가 보낸 가격이 아니라 서버에서 DB 가격으로 다시 계산한다. ([Architecture](https://github.com/im-pine/FigmaMcp/wiki/BackEnd%E2%80%90Architecture) 참고)



***

<details>
<summary>💻 Code</summary>

- `src/features/shop/cart/store.ts`, `src/features/shop/product/components/SortSelect.tsx`
- [Query 설정] 코드 작업 이후 추가 예정
</details>

<details>
<summary>📎 Reference</summary>

- [TanStack Query — Advanced Server Rendering](https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr)
- [Zustand — persist](https://zustand.docs.pmnd.rs/integrations/persisting-store-data)
</details>
