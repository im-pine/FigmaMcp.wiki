# 🧩 Components

본 프로젝트의 UI 컴포넌트는 Figma 컴포넌트와 코드 컴포넌트를 1:1로 대응시킨다.

Figma에서 먼저 컴포넌트를 만들고, 모든 화면은 그 컴포넌트의 인스턴스로 조합했다. 코드에서도 같은 이름 · 같은 속성(텍스트, 상태)으로 구현해 디자인과 구현이 어긋나지 않게 한다.


## 설계 목적

- 디자인 수정이 컴포넌트 한 곳에서 모든 화면으로 전파되도록 한다.
- 색 · 모서리 · 그림자 값은 하드코딩하지 않고 디자인 토큰에 연결한다.
- 반복 UI(Dialog, Select, Table 등)는 shadcn/ui를 바탕으로 만들고 스타일만 토큰으로 맞춘다.

### 구조 개요

- 공통
  - 데스크톱 · 모바일에서 함께 쓰는 컴포넌트
- 데스크톱 전용 / 모바일 전용
  - 같은 역할이라도 화면 크기에 맞게 구조가 다른 컴포넌트 (예: Header ↔ MobileHeader + BottomTabBar)

***

## 🧩 공통

Component | 속성 | Description
-- | -- | --
Button | Type = Primary · Secondary · Inverse · Disabled | Primary는 주요 행동(장바구니 담기, 주문하기), Inverse는 어두운 배너 위, Disabled는 준비 중 기능(카카오 로그인)
Badge | Label | 장바구니 개수, 주문 상태, 신상품 표시
Chip | State = Default · Selected | 카테고리 필터, 결제 수단 선택. 선택 상태는 primary-600
Input | Label, Placeholder | 주문서 · 주문조회 입력
SearchBar | Placeholder | 검색 모달 · 검색 페이지
QuantityStepper | Quantity | 상품 상세 · 장바구니 수량 조절
ProductCard | Name, Subtitle, Price | 상품 목록 카드. 이미지는 카드 폭을 따라가며 정사각형 유지
OrderSummary | Subtotal, Shipping, Total | 장바구니 · 주문서 금액 요약
OrderCard | Date, Items, OrderNo, Amount | 주문 내역(회원) 목록 카드
OrderItemRow | Name, Detail, LineTotal | 주문 상세의 상품 행
Icon | bag, search, arrow-right, minus, plus, x, lock, check, user, grid, menu | 24px, 선 1.5px. 색은 토큰에 연결

## 🧩 데스크톱 전용

Component | 속성 | Description
-- | -- | --
Header | — | 로고 · 카테고리 메뉴(All, Bread, Cake, Cookie, Beverage) · 검색 · 장바구니 · 마이페이지 · 관리자 페이지 버튼
Footer | — | 3단 구성 (쇼핑 · 고객 안내 · 연락처)
CategoryCard | Title, Description | 홈 카테고리 카드. 카테고리 색 배경 + 배경 없는 오브젝트 + 한 줄 설명 + 화살표
CartItem | Name, Subtitle, UnitPrice, LineTotal | 장바구니 상품 행

## 🧩 모바일 전용

Component | 속성 | Description
-- | -- | --
MobileHeader | — | 로고만 표시
BottomTabBar | Active = None · Search · Cart · MyPage · Admin · Products-Open | 하단 고정 탭 바. 가운데 상품 버튼을 누르면 Products-Open 상태
CategoryTab | State = Default · Selected, Label | 원형 카테고리 아이콘 탭. 상품 버블 메뉴의 버블로도 사용
MobileCartItem | Name, UnitPrice, LineTotal | 장바구니 상품 행 (이름 · 삭제 / 수량 · 합계 2줄)
MobileFooter | — | 1단 구성



***

<details>
<summary>💻 Code</summary>

- [컴포넌트 구현] 코드 작업 이후 추가 예정
</details>

<details>
<summary>📎 Reference</summary>

- [[Figma] Components 보드](https://www.figma.com/design/K2JSj6AYetrUr0BpoN4R7u/FigmaMcp?node-id=4-338)
- [shadcn/ui](https://ui.shadcn.com/)
</details>
