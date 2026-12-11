# Как применить новый README к репозиторию

Все команды — из корня клона `dobryi-dom`. Файлы нового README лежат в папке `dobryi-dom/` этого пакета.

## 1. Скопировать файлы

```bash
# из папки, где лежит этот пакет
cp -r dobryi-dom/README.md              ./README.md
cp -r dobryi-dom/docs/ARCHITECTURE.md   ./docs/ARCHITECTURE.md
cp -r dobryi-dom/docs/AI-PROCESS.md     ./docs/AI-PROCESS.md
cp -r dobryi-dom/docs/PRODUCT.md        ./docs/PRODUCT.md
mkdir -p docs/screenshots
```

PowerShell, если без Git Bash:

```powershell
Copy-Item dobryi-dom\README.md .\README.md -Force
Copy-Item dobryi-dom\docs\ARCHITECTURE.md .\docs\ARCHITECTURE.md -Force
Copy-Item dobryi-dom\docs\AI-PROCESS.md  .\docs\AI-PROCESS.md -Force
Copy-Item dobryi-dom\docs\PRODUCT.md     .\docs\PRODUCT.md -Force
New-Item -ItemType Directory -Force .\docs\screenshots | Out-Null
```

## 2. Перенести журнал промптов из корня

README ссылается на `docs/ai/PROMPTS.txt` — пути должны совпасть.

```bash
mkdir -p docs/ai
git mv PROMPT.md  docs/ai/PROMPT.md
git mv PROMPTS.txt docs/ai/PROMPTS.txt
```

Если `git mv` ругается, что файл не отслеживается — сначала `git add`, потом `git mv`.

## 3. Добавить скриншоты

Нужны три файла ровно с такими именами (иначе README покажет битые картинки):

```
docs/screenshots/catalog.png    каталог с фильтрами
docs/screenshots/dashboard.png  /admin — воронка и KPI
docs/screenshots/apply.png      шаг заявки с валидацией
```

Делай на проде (это и есть доказательство, что сайт живой), сжимай до ширины ~1400 px, чтобы репозиторий не раздувался.

## 4. Заполнить поля репозитория

```bash
# через gh CLI
gh repo edit VitalyKruk/dobryi-dom \
  --homepage "https://dobryi-dom-s-hvostikamy.ru" \
  --add-topic react --add-topic typescript --add-topic express \
  --add-topic postgresql --add-topic docker --add-topic fullstack \
  --add-topic shadcn-ui --add-topic pet-project
```

Без `gh`: веб-интерфейс репозитория → шестерёнка рядом с «About» → вписать URL и темы.

Затем **закрепить** репозитории: профиль → `Customize your pins` → выбрать `dobryi-dom` и один лендинг. Три лендинга рядом с продуктом размывают картину — лишние лучше заархивировать (`Settings` → `Archive this repository`).

## 5. Автоподъём контейнеров (чтобы ссылка не отдавала 502)

В `deploy/compose.prod.yaml` у сервисов `web`, `api`, `db`, `caddy`:

```yaml
    restart: unless-stopped
```

Проверка после выкатки:

```bash
curl -I https://dobryi-dom-s-hvostikamy.ru
curl -sS https://dobryi-dom-s-hvostikamy.ru/api/health
```

## 6. Коммит

```bash
git add README.md docs/ deploy/compose.prod.yaml
git commit -m "docs: README переписан под продукт, техника вынесена в docs/

- README: прод-ссылка, скриншоты, возможности по ролям, технические решения
- docs/ARCHITECTURE.md: API, права, данные, безопасность, CI, деплой
- docs/AI-PROCESS.md: как велась работа с ИИ и где он ошибался
- docs/PRODUCT.md: цель, метрики, роли, открытые вопросы
- журнал промптов перенесён в docs/ai/
- deploy: restart policy, чтобы сайт поднимался сам"
git push
```

## 7. Чек-лист «глазами рекрутера»

Открой репозиторий в режиме инкогнито и проверь за 30 секунд:

- [ ] В первом экране видно, что это за продукт, и есть ссылка на прод
- [ ] Видны три скриншота
- [ ] В «About» стоит ссылка на сайт и темы
- [ ] Нет упоминаний «Lovable» в начале README
- [ ] Ссылки `docs/PRODUCT.md`, `docs/ARCHITECTURE.md`, `docs/AI-PROCESS.md`, `docs/ai/PROMPTS.txt`, `deploy/README.md` открываются
- [ ] Прод отдаёт 200, `/api/health` возвращает JSON
- [ ] В профиле закреплено два репозитория, а не три
