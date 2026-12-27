---
description: Перевірити готовність агентних інструкцій та Java/Maven проєкту
agent: build-engineer
---

# Режим

ТІЛЬКИ ЧИТАННЯ.

Не створювати і не змінювати файли проєкту під час перевірки.
Тимчасові каталоги `target/` дозволені, якщо вони вже створюються локальною
збіркою і належать `.gitignore`.

# Передумови

- Поточний каталог має бути коренем репозиторію.
- Для перевірки збірки мають бути доступні JDK 17 і Maven.
- Перевірка не має видаляти, перезаписувати або ініціалізувати файли проєкту.

# Перевірки

Виконати кожну перевірку нижче та вивести таблицю результатів у форматі
`PASS/FAIL`:

| № | Перевірка | Результат |
|---|---|---|

1. Існують agent manifest і три skill-файли:
   - `.github/agents/build-engineer.agent.md`
   - `.github/skills/project-scaffold/SKILL.md`
   - `.github/skills/build-and-test/SKILL.md`
   - `.github/skills/github-actions/SKILL.md`

2. У кожному `SKILL.md` присутні розділи `Вхід`, `Вихід` і `Перевірки`.

3. Існують очікувані файли проєкту:
   - `src/main/java/com/example/hello/Main.java`
   - `src/main/java/com/example/hello/Calculator.java`
   - `src/test/java/com/example/hello/BasicTest.java`
   - `pom.xml`
   - `ci.sh`
   - `ci.bat`

4. Виконати перевірку збірки:

   ```shell
   mvn -B -ntp verify
   ```

5. У виводі Maven має бути:

   ```text
   Tests run: 1, Failures: 0, Errors: 0
   ```

   Тест `basicAddition` має пройти успішно.

6. Перевірити артефакт Maven:

   ```shell
   test -f target/hello.jar
   java -jar target/hello.jar
   ```

   Очікуваний вивід: `Hello, World!`.

7. Перевірити `.github/workflows/ci.yml`:
   - YAML валідний.
   - Присутні `ubuntu-latest`, `windows-latest`, `macos-latest`.
   - Кроки `run` викликають лише `ci.sh` або `ci.bat`.
   - У кроках `run` немає прямих команд `mvn` або `java`.

8. Перевірити, що відстежувані Git-файли не містять службові артефакти:

   ```shell
   git ls-files
   ```

   Рядки не повинні містити `target/`, `build/`, `dist/`, `.env`, `*.key`
   або `*.pem`.

9. Перевірити `.gitignore`:

   ```shell
   grep -Fx "target/" .gitignore
   grep -Fx "build/" .gitignore
   grep -Fx "dist/" .gitignore
   ```

# Повідомлення про помилку

- Якщо перевірка не може бути виконана через відсутню програму, файл або каталог,
  позначити відповідний пункт як `FAIL` і вказати точну причину.
- Не видаляти або змінювати файли для усунення помилки під час режиму
  тільки читання.
- Якщо хоча б один пункт має статус `FAIL`, завершити перевірку зі статусом
  `FAILED` і перелічити всі невиконані пунктами.
- Якщо всі пункти мають статус `PASS`, завершити перевірку зі статусом
  `PASSED`.

# Формат завершення

```text
Таблиця PASS/FAIL
Статус: PASSED або FAILED
При FAILED: список невиконаних пунктів і причини
```
