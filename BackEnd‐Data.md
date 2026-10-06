# 🗃️ Data

## DB 스키마를 타입의 기준으로 사용

데이터 타입을 직접 선언하면 DB 스키마와 TypeScript 타입을 따로 관리해야 하고, 둘 중 하나만 바뀌면 불일치가 생긴다.

그래서 **Prisma 스키마를 데이터 구조의 단일 기준**으로 두고, Prisma가 생성한 모델 타입을 애플리케이션 전체에서 그대로 사용한다.

```ts
// 프론트엔드에서 interface Product를 따로 선언하지 않고, Prisma가 생성한 타입을 그대로 사용
import type { Product } from '@/generated/prisma/client';
```

```
schema.prisma 수정
 └─ prisma generate
     └─ Prisma 타입 + Zod 스키마 재생성
         └─ 해당 타입을 쓰는 코드에서 컴파일 에러로 변경 지점 확인
```

### 가격은 Int

원화는 소수점이 없으므로 가격을 `Int`(원 단위)로 저장한다.
`Decimal`은 객체라서 Server Component에서 Client Component로 전달할 수 없고, JSON으로 보내면 문자열이 된다.

***

## 입력값 검증 — Zod 자동 생성

TypeScript 타입은 실행 시점에 사라지기 때문에, 주문서나 관리자 상품 등록처럼 **사용자가 보낸 값**은 서버에서 따로 검증해야 한다.

Zod 스키마를 직접 작성하면 Prisma 스키마와 같은 정의를 두 번 관리하게 되므로, `prisma-zod-generator`로 **`schema.prisma`에서 Zod 스키마를 자동 생성**한다. 검증 규칙도 `schema.prisma` 주석에 작성한다.

```prisma
model Product {
  id    Int    @id @default(autoincrement())
  /// @zod.min(1)
  name  String
  /// @zod.positive()
  price Int
}
```

데이터 방향 | 담당
-- | --
DB → 화면 (조회 결과) | Prisma 생성 타입
사용자 → DB (폼 입력) | Prisma 스키마에서 생성된 Zod 스키마로 Server Action에서 검증

Zod 스키마가 DB 구조와 어긋나면 `prisma.product.create({ data: parsed })` 호출부에서 컴파일 에러가 나므로, 사람이 두 정의를 맞춰 볼 필요가 없다.
자동 생성된 스키마가 의도대로 검증하는지는 Jest 테스트로 확인한다.

***

## PostgreSQL 선택

Prisma 7은 PostgreSQL과 MySQL을 모두 지원한다.
다만 차세대 버전인 Prisma 8은 PostgreSQL을 먼저 지원하며, Data Contract(`contract.d.ts`)를 기준으로 타입을 관리하는 구조를 제공한다.

**Prisma의 최신 타입 시스템과 migration 구조로 넘어갈 수 있도록** PostgreSQL을 선택했다.
Prisma 8은 아직 RC 단계라, 개발은 Prisma 7로 진행한다.

***

## 데이터 정의

데이터 항목(Product, Order, OrderItem)은 개발 단계에서 `schema.prisma`를 작성하면서 이 페이지에 추가한다.



***

<details>
<summary>💻 Code</summary>

- [schema.prisma] 코드 작업 이후 추가 예정
</details>

<details>
<summary>📎 Reference</summary>

- [Prisma ORM](https://www.prisma.io/docs/orm)
- [Prisma 8 — Data Contract](https://www.prisma.io/docs/orm/contract-authoring/the-data-contract)
- [prisma-zod-generator](https://github.com/omar-dulaimi/prisma-zod-generator)
</details>
