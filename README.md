# devops-docs

Учебный репозиторий к практической работе № 9: проверка изменений в CI и публикация документации через GitHub Actions и GitHub Pages.

Автор: Севостьянова Е. К.

## Состав

- `docs/` — исходные страницы документации в Markdown;
- `src/status.py` — небольшой Python-модуль, который проверяет Pylint;
- `mkdocs.yml` — конфигурация сайта MkDocs;
- `requirements-dev.txt` — зафиксированные версии MkDocs и Pylint;
- `.github/workflows/quality.yml` — CI: статический анализ в Pull Request и в `main`;
- `.github/workflows/pages.yml` — CD: сборка сайта и публикация в GitHub Pages.

Каталог `site/` создаётся при сборке и в Git не хранится.

Сайт: https://evhnudd.github.io/devops-docs/
