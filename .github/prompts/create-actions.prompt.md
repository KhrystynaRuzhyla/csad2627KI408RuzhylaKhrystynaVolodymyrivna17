---
description: Створити GitHub Actions workflow для кросплатформної Java-збірки
agent: build-engineer
---

# Передумови

- Наявний виконуваний скрипт `ci.sh`.
- Наявний скрипт `ci.bat`.
- Наявна конфігурація Maven і код проєкту Hello World.
- Виконати інструкції skill:
  `.github/skills/github-actions/SKILL.md`.

# Дії

1. Завантажити та виконати `.github/skills/github-actions/SKILL.md`.
2. Створити або перевірити `.github/workflows/ci.yml`.
3. Налаштувати тригери `push` і `pull_request` для гілок `develop` і `master`.
4. Створити одну job із matrix для `ubuntu-latest`, `windows-latest` і
   `macos-latest`.
5. Додати checkout, setup Java 17 Temurin і кросплатформні кроки запуску.
6. Виконувати на Unix-подібних системах `./ci.sh`, а на Windows — `ci.bat`.
7. Додати завантаження `dist/` через `actions/upload-artifact@v4`.
8. Не використовувати прямі команди `mvn` або `java` у workflow.
9. Не використовувати секрети, токени або паролі.

# Очікувані файли

- `.github/workflows/ci.yml`

# Команди перевірки

Перевірити валідність YAML:

```shell
python -c "import yaml; yaml.safe_load(open('.github/workflows/ci.yml', encoding='utf-8'))"
```

Якщо доступний `actionlint`:

```shell
actionlint .github/workflows/ci.yml
```

Перевірити наявність усіх трьох ОС та відсутність прямих Maven/JDK-команд:

```shell
grep -E "ubuntu-latest|windows-latest|macos-latest" .github/workflows/ci.yml
grep -E "mvn|java -" .github/workflows/ci.yml
```

Очікуваний стан: три ОС присутні, у файлі немає прямих рядків `mvn` або
`java -`, а виконуються лише `./ci.sh` і `ci.bat`.

Перевірити заборонені слова:

```shell
grep -Ei "token|password|secret" .github/workflows/ci.yml
```

Команда має не знаходити відповідностей.

# Повідомлення про помилку

- Якщо `ci.sh` або `ci.bat` відсутні, зупинити створення workflow.
- Якщо YAML не валідний або workflow містить непідтримувану конфігурацію,
  показати точну помилку.
- Якщо відсутня одна з трьох ОС або прямий крок викликає `mvn` чи `java`,
  не оголошувати workflow успішним.
- Якщо в файлі є `token`, `password` або `secret`, видалити або замінити
  таку конфігурацію без публікації даних.

# Ідемпотентність

- Повторне виконання не має дублювати кроки або matrix-записи.
- Наявний `.github/workflows/ci.yml` перевіряти перед зміною.
- Якщо очікуваний вміст уже присутній, залишити файл без змін.
- Якщо наявний workflow відрізняється від очікуваного вмісту, показати diff
  і не перезаписувати без окремої перевірки зміни.
