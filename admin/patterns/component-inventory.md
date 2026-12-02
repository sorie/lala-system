# Component Inventory

Source admin UI 분석 결과. **제품 앱 셸(사이드바)은 DS 컴포넌트가 아님** — 카탈로그 네비는 컴포넌트 이름 기준.

## truly shared (centralized)

| DS name | Source | Usage |
|---------|--------|-------|
| **DatePicker** | `src/components/date-picker-field/` | 5 files |
| **FixedBottomModal** | `src/components/FixedBottomModal.*` | 1 (login demo) |
| **Auth views** | `login.module.css` + 3 auth TSX | login flow |
| **AG Grid chrome** | `data-table.css`, `ag-grid.css` | list/detail grids |
| **FormGrid** | `detail.module.css` | 12 imports + 3 copies |

## duplicated (promote to lala-system)

| DS name | Copies | Spec |
|---------|--------|------|
| **PageTitle** | ~11 pages | 40px/700/#1a1e2d |
| **SearchField** | 7 pages | 320×48, 8px radius |
| **ListToolbar** | 4 list pages | count + search + actions |
| **StackedForm** | 3 my-account pages | 48px input, 16px card |
| **LineTabs** | project detail | underline 2px |
| **SegmentedTabs** | 2 pages | #eff0f6 track |
| **Button** | 15+ screens | 3 primary color intents |

## lala-system mapping

| Catalog | CSS file | Class prefix |
|---------|----------|--------------|
| Tokens | `tokens/semantic.css` | `--lala-*` |
| Typography | `css/typography.css` | `.lala-page-title` |
| Button | `css/buttons.css` | `.lala-btn--save/accent/...` |
| FormGrid | `css/forms.css` | `.lala-form-card`, `.lala-form-row` |
| StackedForm | `css/stacked-form.css` | `.lala-stacked-card` |
| SearchField | `css/search.css` | `.lala-search` |
| Badge | `css/badges.css` | `.lala-badge`, `.lala-status-pill` |
| DataTable | `css/data-table.css`, `css/ag-grid.css`, `css/table-panel.css` | `.lala-data-table`, `.lala-ag-grid`, `.lala-table-panel__*` |
| SimpleTable | `css/data-table.css` | `.lala-simple-table` |
| StatCard | `css/charts.css` | `.lala-stat-item` |
| BarChart / LineChart / PieChart | `css/charts.css` | `.lala-chart-card`, `.lala-donut-*`, `--lala-pie-*` |
| LineTabs | `css/tabs.css` | `.lala-tabs-line` |
| SegmentedTabs | `css/tabs.css` | `.lala-tabs-segment` |
| Modal | `css/modal.css` | `.lala-modal-dialog`, `.lala-modal-sheet` |

## not in catalog (Layer 3)

Project card grid, dashboard charts, chat layout, domain column headers, sample data.

## button color intents (normalize)

| Intent | Hex | Use |
|--------|-----|-----|
| Save | `#062a3a` | Form footer primary |
| Accent | `#1a6aff` | Add, active links, count |
| Modal | `#081225` | Dialog/bottom sheet primary |
