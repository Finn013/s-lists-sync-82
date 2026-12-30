# STATUS — s-lists-sync-82 «NOTTE» (вкладки с rich-text, пароль)

> Handoff-памятка для AI-агентов и разработчиков. Проверено по коду на 2026-12-30.
> Статус: **последняя версия линии s-lists (21.06.2025), заморожена**. Не надмножество `s-lists-sync`: основной интерфейс заменён.

## Назначение
Офлайн-PWA «NOTTE»: произвольные вкладки (добавить/переименовать/удалить через контекстное меню), в каждой — rich-text редактор; поиск по тегам; выбор темы оформления; вход по паролю; «пиксельный енот» на экране загрузки. Интерфейс на русском.

## Стек
React 18 + TypeScript, Vite, Tailwind, shadcn/ui; **Lovable** (`vite_react_shadcn_ts`, тот же Lovable-проект, что у `s-lists-sync`). Данные: вкладки — `localStorage['dynamicTabs']`, тема — `appTheme`, флаг входа — `isAuthenticated`; пароль (SHA-256-хэш) — IndexedDB `SListApp` через `dataManager.ts`.

## Карта файлов
- `src/pages/Index.tsx` — загрузка, регистрация SW (`/s-lists-sync-82/sw.js`), `PasswordManager` → `DynamicTabManager`.
- `src/components/DynamicTabManager.tsx` — **активный главный экран** (вкладки, `RichTextEditor`, `TagSearch`, `ThemeSelector`).
- `RichTextEditor.tsx`, `ThemeSelector.tsx`, `TagSearch.tsx`, `PasswordManager.tsx`, `PWAInstaller.tsx`.
- **Мёртвый код** (унаследован, нигде не импортируется из `Index.tsx`): `ListManager.tsx` и его дерево — `EditableColumn`, `ArchiveRecord`, `ExportImportPanel`, `CopySavePanel`, `ToolbarPanel`, `FormattingToolbar`, `ColorPicker`, `ResizeHandle`, `SeparatorDropdown`, `PasswordChangeDialog`; `utils/cryptoManager.ts`, `exportManager.ts`.
- `public/sw.js`, `public/manifest.json`, `public/.nojekyll`; `.github/workflows/deploy.yml`.

## Как запустить
`npm install && npm run dev`; `npm run build`.

## Что сделано
Динамические вкладки с rich-text, темы, пароль, PWA, серия фиксов деплоя на Pages.

## Не доделано / проблемы
- ⚠️ `vite.config.ts`: `base` = `/s-lists-sync-82/` только при `GITHUB_PAGES=true`, но `deploy.yml` эту переменную **не задаёт** → сборка в CI идёт с `base: '/'`, ассеты на Pages, вероятно, не грузятся. Добавить `env: GITHUB_PAGES: 'true'` в шаг Build или зафиксировать `base`.
- Пароль обходится: после входа в `localStorage` пишется `isAuthenticated=true`, и при следующем запуске пароль не спрашивается; данные вкладок лежат в `localStorage` открытым текстом.
- Пропали функции `s-lists-sync`: смена пароля, шифрованный экспорт/импорт, табличный учёт с выдачей/архивом (код есть, но не подключён).
- Нет README по делу (шаблон Lovable), TODO нет. Сборку не проверял.

## Связанные репозитории
- **`s-lists-sync`** — предшественник (общая история до 16.06.2025). Логика выдачи/архива и шифрованного экспорта — там.
- Название «NOTTE» совпадает с более поздней линейкой Calendar Notte у того же автора; связь в коде не проверялась.

## Подводные камни
- Путь SW зашит в `Index.tsx` и `index.html` (`./sw.js`) — две регистрации.
- В `index.html` внутри `#root` статическая разметка-заглушка (загрузка/пароль/вкладки), React её заменяет — не путать с рабочим UI.
