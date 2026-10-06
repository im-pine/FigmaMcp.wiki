# 🤖 Figma MCP

## 사용 방식

Claude Code에서 Figma MCP 서버를 연결해, 대화로 요청하면 Figma 파일에 직접 디자인을 생성한다.

도구 | 용도
-- | --
`create_new_file` | Figma 디자인 파일 생성
`use_figma` | Plugin API로 변수 · 텍스트 스타일 · 컴포넌트 · 화면 생성 및 수정
`generate_image` | 텍스트 프롬프트로 이미지 생성
`upload_assets` | 이미지를 Figma 노드의 이미지 채우기로 업로드
`get_screenshot` · `get_design_context` | 디자인 읽기 (개발 단계에서 사용)

### 작업 순서

```
파일 생성
 └─ 디자인 토큰 (색 변수 · 텍스트 스타일 · 그림자)
     └─ 컴포넌트 (토큰에 연결)
         └─ 화면 (컴포넌트 인스턴스로 조합)
             └─ 이미지 생성 → 업로드 → 모든 이미지 자리에 일괄 적용
```

- 색 · 모서리 값은 hex를 직접 넣지 않고 변수에 연결했다. 토큰 값을 바꾸면 모든 화면에 반영된다.
- 변수에 CSS 변수명(`var(--bg-page)` 등)을 함께 기록해 두어, 개발 단계에서 Tailwind 설정으로 그대로 옮긴다.

***

## 플랜과 호출 한도

시트 | 한도
-- | --
View · Collab 시트 (모든 플랜), Starter 플랜 | 월 20회
Dev · Full 시트 (Professional 플랜) | 하루 200회, 분당 15회

- 문서에는 "파일에 쓰는 도구는 한도에서 제외"된다고 되어 있었지만, 실제로는 화면을 그리는 `use_figma`도 한도에 포함됐다.
- Starter 플랜(View 시트)에서 약 25회 호출 후 차단되어, **Professional 플랜 Full 시트($16/월)** 로 전환했다. Dev 시트는 파일 편집 권한이 없어 디자인을 그릴 수 없다.

***

## 이미지 생성

### 크레딧

- `generate_image`는 Figma AI 크레딧을 사용한다. 기본 모델(`gemini-3.1-flash-lite-image`) 기준 1장 6크레딧이다. (Professional Full 시트 월 3,000크레딧)
- 생성된 이미지 URL은 7일 뒤 만료되므로, 생성 즉시 `public/images/`에 저장한다.

### 배치

1. Components 페이지의 Image Assets 보드에 이미지별 사각형을 만든다.
2. `upload_assets`로 이미지를 올린다.
3. `use_figma`로 각 화면의 이미지 자리를 상품명 · 카테고리명으로 찾아 같은 imageHash를 채운다. (상품 이미지 64곳을 한 번에 적용)

### 배경 없는 이미지 (카테고리)

카테고리 카드와 모바일 원형 탭에는 접시 · 그림자 · 테두리 없는 투명 PNG가 필요했다.

시도 | 결과
-- | --
투명 배경으로 바로 생성 | ❌ 세 모델 모두 알파 채널을 출력하지 못한다. `gpt-image` 모델은 투명을 뜻하는 체크무늬를 그림에 그려 넣었다.
흰 배경 생성 + macOS Vision 피사체 분리 | ❌ 크림색 접시가 흰 배경과 구분되지 않아 잘렸다.
대비를 높인 이미지로 Vision 분리 | ❌ 이번에는 어두운 빵이 잘렸다.
회색 배경 생성 + Vision 분리 | ❌ 일부 이미지 가장자리가 여전히 잘렸다.
**순수 파란색 크로마키 배경 생성 + 로컬 키잉** | ✅ 채택

```
파란색(#0000FF) 배경으로 오브젝트만 생성 (접시 · 받침 · 그림자 없이)
 └─ 네 모서리에서 배경색 샘플링
     └─ 파란 기운(b - max(r, g))을 기준으로 알파 계산, 파란 테두리 제거(despill)
         └─ 알파를 1px 침식해 경계선 제거
             └─ 오브젝트 크기에 맞게 자르고 정사각형 가운데 배치 (여백 10%)
```

빵 · 케이크 · 쿠키 · 음료에는 파란색이 거의 없어서, AI 피사체 분리와 달리 오브젝트가 잘리지 않고 가장자리도 부드럽게 남는다.

***

## 주의할 점

- `use_figma`는 호출마다 첫 페이지에서 시작한다. 대상 페이지를 명시적으로 전환하지 않으면 엉뚱한 페이지에 화면이 만들어진다.
- 컴포넌트 변형(variant)을 바꾸면(`swapComponent`) 텍스트 속성이 기본값으로 돌아갈 수 있어 다시 설정해야 한다.
- 오류가 나면 해당 호출의 변경은 모두 되돌려지므로, 원인을 고쳐 같은 호출을 다시 실행하면 된다.



***

<details>
<summary>📎 Reference</summary>

- [Figma MCP Server — Rate limits & access](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)
- [Figma Pricing](https://www.figma.com/pricing/)
- [[Figma] Image Assets 보드](https://www.figma.com/design/K2JSj6AYetrUr0BpoN4R7u/FigmaMcp?node-id=30-2278)
</details>
