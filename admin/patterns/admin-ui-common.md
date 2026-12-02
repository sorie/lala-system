# Admin UI Guidelines (Layer 1)

관리자·백오피스 UI를 여러 프로젝트에서 재사용할 때 **세 층**으로 나눈다.

## Layer 1 — 공통 (lala-system)

| 포함 | 제외 |
|------|------|
| 1920px 기준 검수 | 특정 제품 라우트 |
| `--lala-*` 토큰 | 실제 컬럼 헤더 문자열 |
| 셸·폼·버튼·테이블 패턴 | 샘플 데이터 |
| AG Grid 원칙 (flex, wrapText) | 저장소 고정 경로 |

## Layer 2 — 프로젝트 전용

각 프로젝트의 CSS Modules, 라우트, 브랜드 로고, AG Grid 클래스 접두.

## Layer 3 — 도메인

`columnDefs`, `field`, 비즈니스 용어 — 코드에만.

---

## 디자인 토큰

| 토큰 | 값 | 용도 |
|------|-----|------|
| `--lala-color-bg` | `#f4f5fa` | 페이지 배경 |
| `--lala-color-bg-sidebar` | `#eff0f6` | 사이드바 |
| `--lala-color-text` | `#1a1e2d` | 본문 |
| `--lala-color-text-title` | `#062a3a` | 브랜드·Save 버튼 |
| `--lala-color-text-secondary` | `#4b5375` | 서브·취소 버튼 |
| `--lala-color-text-muted` | `#7d829b` | 라벨·헤더 |
| `--lala-color-accent` | `#1a6aff` | 활성 nav·링크·카운트 |
| `--lala-color-border` | `#e1e4ef` | 카드·입력 테두리 |

**Primary action**은 accent blue가 아니라 **`--lala-color-action` (#062a3a)** 다크 틸.

---

## 타이포

| 요소 | 크기 | 굵기 | 색 |
|------|------|------|-----|
| 페이지 타이틀 | 40px | 700 | `#1a1e2d` |
| 서브타이틀 | 14px | 400 | `#4b5375` |
| 섹션 제목 | 20px | 600 | — |
| 폼 라벨·입력 | 14px | 500 / 400 | muted / text |

---

## 레이아웃

- **뷰포트**: 1920px 1차 검수. 사이드바(280px) 제외한 콘텐츠 영역 기준.
- **`.lala-screen`**: flex column, gap 48px, 하단 safe-area padding.
- **사이드바**: 280px, 배경 `#eff0f6`, 활성 메뉴 accent blue + white text.
- **콘텐츠 패딩**: 48px 40px.

---

## 폼 (가로형)

```
.lala-form-card
  └── .lala-form-row
        ├── .lala-form-label   (좌: #f4f5f9 배경)
        └── .lala-form-control (우: 입력/텍스트)
```

- **입력**: 높이 40px, radius 6px, placeholder 이탤릭 `#aeb4c9`
- **등록·수정 UI 동일** — 데이터·라벨·disabled만 분기
- **DB 조회값**: `<input>` 흉내 금지 → `.lala-control-text`
- **select**: `.lala-select-wrap` + `appearance: none`

---

## 버튼

| 클래스 | 용도 |
|--------|------|
| `.lala-btn--primary` | Save — `#062a3a`, 48px |
| `.lala-btn--secondary` | Cancel — 흰 배경, `#b0b6ce` 테두리 |
| `.lala-btn--danger` | Delete — `#ef4444` |
| `.lala-btn--xs` | 인라인 액션 — 32px |

---

## 데이터 테이블 (AG Grid)

- `wrapText` + `autoHeight` 기본, `rowHeight` 고정 금지
- flex 셀: `.ag-cell-wrapper`, `.ag-cell-value`에 `min-width: 0`
- 짧은 헤더(No, Edit): `wrapHeaderText: false`
- 열 리사이즈 후 빈 공간: 뒤쪽 열에 `flex` 분배
- `suppressHorizontalScroll`만으로는 부족 — `sizeColumnsToFit` + `minWidth` 함께

---

## CSS 작성 원칙

- 정적 시각(레이아웃·색·간격) → CSS / CSS Modules
- 동적 값(차트 좌표 등)만 inline style
- 데모·목업 설명 → JSX 주석 (CSS에 몰아넣지 않음)
- 화면에 "퍼블" 전용 UI 노출 금지

## 에셋

- 공통 아이콘 → 에셋 루트 평면 한 단계
- 기능 전용 → 기능 폴더
- `common/`, `shared/` 중간 폴더 금지
- 동일 바이너리 중복 금지
