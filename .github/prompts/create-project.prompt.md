---
description: Створити Java/Maven scaffold для проєкту hello
agent: build-engineer
---

# Передумови

- Поточний каталог має бути Git-репозиторієм.
- Перед змінами перевірити стан репозиторію та наявність файлів.
- Використати інструкції skill:
  `.github/skills/project-scaffold/SKILL.md`.

# Вхідні дані

```text
language=Java
project_name=hello
```

# Дії

1. Завантажити і виконати інструкції
   `.github/skills/project-scaffold/SKILL.md`.
2. Створити структуру Maven для пакету `com.example.hello`.
3. Створити `Main.java`, який друкує `Hello, World!` і використовує
   `Calculator.add`.
4. Створити `Calculator.java` як `public final class Calculator` з методом
   `public static int add(int a, int b)`.
5. Підтримати каталог `src/test/java` для майбутніх тестів за конвенцією Maven.
6. Не створювати окремий каталог `tests/`.
7. Створити порожній каталог `docs/`, якщо він відсутній.
8. Не змінювати наявний `README.md` без окремої необхідності.

# Очікувані файли

- `src/main/java/com/example/hello/Main.java`
- `src/main/java/com/example/hello/Calculator.java`
- Каталог `src/test/java/`
- Порожній каталог `docs/`
- Наявний або перевірений `README.md`

# Команди перевірки

Перевірити наявність головного Java-файлу:

```shell
test -f src/main/java/com/example/hello/Main.java
```

На Windows у PowerShell перевірити так:

```powershell
Test-Path src/main/java/com/example/hello/Main.java
```

Також перевірити наявність `Calculator.java` і каталогу тестів:

```shell
test -f src/main/java/com/example/hello/Calculator.java
test -d src/test/java
```

# Повідомлення про помилку

- Якщо поточний каталог не є Git-репозиторієм, зупинити виконання.
- Якщо потрібний файл уже існує з іншим вмістом, не перезаписувати його.
- Показати точний шлях і причину конфлікту.
- Не оголошувати scaffold успішно створеним, якщо перевірка наявності
  обов'язкових файлів не пройшла.

# Ідемпотентність

- Повторне виконання не має дублювати каталогів, команд або вміст файлів.
- Наявні файли перевіряти перед створенням або зміною.
- Якщо очікуваний вміст уже присутній, залишати файл без змін.
- Якщо файл існує з іншим вмістом, показати конфлікт і не перезаписувати.
