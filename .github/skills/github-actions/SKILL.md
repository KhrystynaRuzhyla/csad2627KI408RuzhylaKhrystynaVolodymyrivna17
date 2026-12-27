---
name: github-actions
description: Use this skill when creating or validating the GitHub Actions workflow for the Java/Maven project.
---

# GitHub Actions

## Вхідні дані

- Наявні скрипти `ci.sh` і `ci.bat`.
- Наявна збірка Maven для артефакта `dist/`.
- Без доступу до секретів, токенів або облікових даних.

## Очікуваний результат

Створити `.github/workflows/ci.yml` з таким вмістом:

```yaml
name: CI

on:
  push:
    branches:
      - develop
      - master
  pull_request:
    branches:
      - develop
      - master

jobs:
  build:
    name: Build on ${{ matrix.os }}
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Run Unix build
        if: runner.os != 'Windows'
        shell: bash
        run: ./ci.sh

      - name: Run Windows build
        if: runner.os == 'Windows'
        shell: cmd
        run: ci.bat

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: hello-${{ matrix.os }}
          path: dist/
          if-no-files-found: error
```

## Обов'язкові вимоги

- Тригери: `push` і `pull_request` лише на гілки `develop` і `master`.
- Одна job з matrix:
  `ubuntu-latest`, `windows-latest`, `macos-latest`.
- `fail-fast: false`.
- Крок checkout використовує `actions/checkout@v4`.
- Крок Java використовує `actions/setup-java@v4`, distribution `temurin`,
  java-version `"17"`.
- На Unix-подібних системах виконується `./ci.sh` через `bash`.
- На Windows виконується `ci.bat` через `cmd`.
- У кроках `run` не має бути прямих команд `mvn` або `java`.
- Upload використовує `actions/upload-artifact@v4`.
- Ім'я артефакта: `hello-${{ matrix.os }}`.
- Upload-виконання має завершуватися помилкою, якщо `dist/` порожній або
  відсутній: `if-no-files-found: error`.
- Workflow не містить секретів, токенів або паролів.

## Приклад входу

```text
ci.sh
ci.bat
dist/
```

## Очікуваний результат

- Створено або перевірено валідний `.github/workflows/ci.yml`.
- Workflow запускається на push і pull request для `develop` і `master`.
- Workflow перевіряє збірку Java 17 на Ubuntu, Windows і macOS.
- Кожна ОС запускає лише відповідний скрипт збірки.
- Результат збірки завантажується як унікальний артефакт.

## Перевірки

1. Перевірити YAML синтаксис через Python:

   ```shell
   python -c "import yaml; yaml.safe_load(open('.github/workflows/ci.yml', encoding='utf-8'))"
   ```

2. Якщо `actionlint` встановлено, перевірити workflow:

   ```shell
   actionlint .github/workflows/ci.yml
   ```

3. Переконатися, що у файлі присутні всі три ОС:

   - `ubuntu-latest`
   - `windows-latest`
   - `macos-latest`

4. Переконатися, що у workflow немає слів `token`, `password` і `secret`.

5. Переконатися, що кроки `run` містять лише `./ci.sh` або `ci.bat`,
   а не прямі команди `mvn` чи `java`.

## Типова помилка

Якщо `ci.sh` не має права на виконання, встановити виконуваний біт:

```shell
git update-index --chmod=+x ci.sh
```
