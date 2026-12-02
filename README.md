# lala-system

어드민 UI **공통 컴포넌트** 디자인 시스템. 제품 앱 셸이 아니라 **컴ponent catalog** 기준.

## 구조

```
admin/
├── tokens/semantic.css
├── css/
│   ├── typography.css
│   ├── buttons.css
│   ├── forms.css          # FormGrid
│   ├── stacked-form.css   # StackedForm
│   ├── badges.css
│   ├── tabs.css
│   ├── search.css
│   ├── modal.css
│   ├── data-table.css
│   ├── catalog.css        # 카탈로그 네비만
│   └── index.css
├── patterns/
│   ├── component-inventory.md
│   └── admin-ui-common.md
└── preview/               # 컴포넌트별 프리뷰
```

## Catalog menu (preview)

- **Foundations**: Tokens, Typography
- **Actions**: Button
- **Forms**: FormGrid, StackedForm, Input, ControlText, SearchField
- **Data Display**: Badge, DataTable, SimpleTable, StatCard, ListToolbar
- **Charts**: BarChart, StackedBarChart, LineChart, PieChart
- **Navigation**: LineTabs, SegmentedTabs
- **Feedback**: Modal

## 프리뷰

```bash
cd admin && python3 -m http.server 8765
# http://localhost:8765/preview/
```

`preview/` 폴더에서 서버를 띄우면 `../css`가 막혀 스타일이 깨집니다. **반드시 `admin/`에서** 실행하세요.

## 원칙

- DS 사이드바 ≠ 제품 앱 사이드바
- 컴포넌트 이름 = CSS 클래스 계약 (`lala-form-card`, `lala-btn--save`)
- 소스 분석: `admin/patterns/component-inventory.md`
