# ⏱️ Time

## 측정 목표

쇼핑몰(사용자)과 관리자 페이지를 **1일, 업무 시간 기준 8시간 이내**에 완성하는 것을 목표로 하고, 단계별 실제 소요 시간과 비교한다.

## 측정 단계

순서 | 단계 | 범위 | 실제 소요 시간
-- | -- | -- | --
1 | 프로젝트 설계 | README 작성, 기능 범위 정의, 기술 스택 및 데이터 구조 결정 | 1시간 10분
2 | 레퍼런스 조사 | 레퍼런스 디자인 조사, 디자인 방향 결정 | 44분
3 | 쇼핑몰 디자인 | Figma MCP로 사용자 페이지 디자인 (데스크톱 · 모바일, 이미지 생성 포함) | 2시간
4 | 쇼핑몰 개발 | 사용자 페이지 구현 |
5 | 관리자 디자인 | Figma MCP로 관리자 페이지 디자인 |
6 | 관리자 개발 | 관리자 페이지 구현 |
7 | 마무리 | 테스트 코드 작성, 점검 |
| | **합계** | **목표: 8시간 이내** | 3시간 54분 (진행 중)

***

## 측정 방식

- 측정 도구: macOS 타이머 앱 [Session](https://www.stayinsession.com/)
- 각 단계는 Session의 [URL Scheme](https://www.stayinsession.com/learn/session-url-scheme)으로 시작 · 일시정지 · 종료한다. Claude Code가 단계를 바꿀 때 명령을 직접 실행한다.
- `intent`는 `[Figma-MCP] 단계명` 형식으로 기록해 단계별 시간을 구분한다.

```bash
# 시작 (예: [Figma-MCP] 쇼핑몰 디자인)
open "session:///start?intent=%5BFigma-MCP%5D%20%EC%87%BC%ED%95%91%EB%AA%B0%20%EB%94%94%EC%9E%90%EC%9D%B8&categoryId=<카테고리 ID>&duration=240"
# 일시정지 / 재개 (토글)
open "session:///pause"
# 종료
open "session:///finish"
```

### 기록 조회

Session의 URL Scheme에는 기록을 꺼내는 명령이 없다. 대신 Session이 기록을 로컬 SQLite DB(Core Data)에 저장하므로, DB를 복사해 단계별 시간을 직접 조회한다.

- `ZSESSIONTASK` 테이블: `ZNAME`(intent), `ZSTARTDATE` · `ZENDDATE`(Apple epoch, `+978307200`으로 Unix 시간 변환)
- 일시정지 구간은 `ZMETA`에 JSON(`{"type":"PAUSE", ...}`)으로 들어 있어, 전체 시간에서 빼서 계산한다.

### 규칙

- 단계 사이의 휴식 시간과 단계 중 일시정지 구간은 측정에서 제외한다.
- `duration`은 넉넉히(240분) 둔다. Session은 설정한 집중 시간이 지나면 자동으로 종료된다.

***

## 단계별 기록

### 1. 프로젝트 설계 — 1시간 10분

README 작성 프롬프트를 바탕으로 프로젝트 목적, 기능 범위, 기술 스택과 선택 근거를 정했다.
설계 리뷰 과정에서 다음을 추가로 결정했다.

- Route Handler 대신 Server Action + `lib/services` 계층
- 프론트엔드 별도 interface 없이 Prisma 생성 타입 사용, 가격은 `Int`
- Zod 스키마를 Prisma 스키마에서 자동 생성
- 공개 관리자 페이지는 `ADMIN_PASSWORD`로 변경 보호, 개인정보는 서버에서 마스킹

### 2. 레퍼런스 조사 — 44분

수집해 둔 베이커리 쇼핑몰 레퍼런스를 분석해 디자인 방향을 정했다.

- 레퍼런스 공통점: 밝은 크림 배경 + 강조색 하나, 세리프 제목 + 산세리프 본문, 개성은 상품 사진에서
- 브랜드 그린과 같은 단계 · 같은 밝기의 브라운 스케일을 새로 만들어 색 체계 확정

### 3. 쇼핑몰 디자인 — 2시간

Figma MCP로 디자인 토큰, 컴포넌트, 데스크톱 · 모바일 화면을 만들고 이미지를 생성해 배치했다.
Session 기록은 134.9분이고, 그중 일시정지 14.8분을 뺐다.

- Figma MCP 무료 플랜 한도에 걸려 작업이 중단됐고, 플랜 결정 동안 타이머를 일시정지했다. (Professional 플랜 Full 시트로 전환 후 재개)
- 피드백 반영이 시간의 상당 부분을 차지했다.
  - 모바일 구조 재설계 (하단 탭 바, 원형 카테고리 탭, 상품 버블 메뉴)
  - 마이페이지 사용자 흐름 수정 (비회원은 주문 상세만, 주문 내역은 회원 전용)
  - 카테고리 이미지 재생성 (배경 제거 방식 3회 변경)

### 4~7단계

진행 후 기록한다.



***

<details>
<summary>📎 Reference</summary>

- [Session URL Scheme](https://www.stayinsession.com/learn/session-url-scheme)
- [README 시간 측정 표](https://github.com/im-pine/FigmaMcp#-시간-측정)
</details>
