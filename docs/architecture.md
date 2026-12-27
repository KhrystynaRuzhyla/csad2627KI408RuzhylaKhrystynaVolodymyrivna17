# Архітектура агента build-engineer

## 1. Проблеми, які вирішує агент

Агент автоматизує створення і перевірку кросплатформного Java/Maven проєкту
Hello World для лабораторної роботи варіанта 17.

Він вирішує такі задачі:

- Підготовка консистентної структури Maven-проєкту.
- Створення класів Java та JUnit-тесту без дублювання конфігурації.
- Збірка виконуваного JAR та запуск програми.
- Підготовка однакових build-скриптів для Windows і Unix-подібних систем.
- Налаштування GitHub Actions для Ubuntu, Windows і macOS.
- Ідемпотентна перевірка наявних файлів та стану Git.

## 2. Skills

Агент використовує такі skills:

| Skill | Відповідальність |
|---|---|
| `project-scaffold` | Створення структури Maven, класів `Main` і `Calculator`, а також каталогів для вихідного коду і тестів |
| `build-and-test` | Створення `pom.xml`, JUnit-тесту, `ci.sh`, `ci.bat` і перевірка збірки |
| `github-actions` | Створення `.github/workflows/ci.yml` з matrix для трьох ОС та завантаженням артефактів |

Шляхи до skills:

- `.github/skills/project-scaffold/SKILL.md`
- `.github/skills/build-and-test/SKILL.md`
- `.github/skills/github-actions/SKILL.md`

## 3. Доступні commands

| Command | Призначення |
|---|---|
| `/git-init` | Перевірка або ініціалізація Git-репозиторію та доповнення `.gitignore` |
| `/create-project` | Створення Java/Maven scaffold для проєкту `hello` |
| `/create-build` | Налаштування Maven, JUnit і кросплатформних build-скриптів |
| `/create-actions` | Створення workflow GitHub Actions |
| `/check` | Перевірка репозиторію та збірки у режимі тільки читання |
| `/init` | Оркестрація повної послідовності створення та перевірки |

## 4. Передача даних між етапами

Основний потік даних між етапами:

```text
project_name=hello
  -> src/main/java/com/example/hello/Main.java
  -> src/main/java/com/example/hello/Calculator.java
  -> pom.xml
  -> ci.sh / ci.bat
  -> .github/workflows/ci.yml
  -> dist/hello.jar або target/hello.jar під час перевірки
```

- Вхідний параметр `project_name=hello` визначає назву Maven artifact і JAR.
- Java-клас `Main` використовує `Calculator.add`.
- `pom.xml` перетворює вихідний код і тест на Maven артефакти.
- `ci.sh` і `ci.bat` виконують `mvn verify` та копіюють JAR до `dist/`.
- `ci.yml` вибирає відповідний скрипт для операційної системи й завантажує
  артефакт із `dist/`.

Тести JUnit розташовуються в `src/test/java/com/example/hello/`, а не в окремому
каталозі `tests/`.

## 5. Обробка помилок оркестратором init

Команда `/init` виконує prompt-файли строго по порядку:

1. `git-init`
2. `create-project`
3. `create-build`
4. `create-actions`
5. `check`

Після кожного кроку оркестратор перевіряє очікуваний результат. При помилці він
зупиняється, не запускає наступні кроки і повідомляє:

- номер або назву кроку;
- точну причину помилки;
- конкретні дії для виправлення.

Фінальний успіх оголошується лише після отримання `PASSED` від prompt `/check`.
Повторний запуск має бути ідемпотентним і не повинен перезаписувати або
дублювати наявні файли.

## 6. Відповідність файлів ролям

| Роль у системі | Каталог або файл |
|---|---|
| Custom agent | `.github/agents/build-engineer.agent.md` |
| Agent skills | `.github/skills/` |
| Клонування та `.gitignore` | `.github/prompts/git-init.prompt.md` |
| Створення проєкту | `.github/prompts/create-project.prompt.md` |
| Створення збірки | `.github/prompts/create-build.prompt.md` |
| Створення CI | `.github/prompts/create-actions.prompt.md` |
| Перевірка | `.github/prompts/check.prompt.md` |
| Оркестрація | `.github/prompts/init.prompt.md` |

## 7. Формат VS Code Copilot

Для налаштування використано формат VS Code Copilot:

- custom agents у `.github/agents/`;
- prompt files у `.github/prompts/`;
- agent skills у `.github/skills/`;
- стандартні інструкції manifest, skill і prompt для інструментів Copilot.
