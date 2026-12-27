---
description: Налаштувати Maven-збірку, JUnit-тест і кросплатформні скрипти
agent: build-engineer
---

# Передумови

- Наявний файл `src/main/java/com/example/hello/Main.java`.
- Наявний файл `src/main/java/com/example/hello/Calculator.java`.
- Поточний каталог має бути Git-репозиторієм.
- Перед змінами перевірити наявність і вміст очікуваних файлів.
- Виконати інструкції skill:
  `.github/skills/build-and-test/SKILL.md`.

# Дії

1. Завантажити та виконати `.github/skills/build-and-test/SKILL.md`.
2. Створити або перевірити `pom.xml` з Java 17, JUnit 5.10.2 і зазначеними
   Maven-плагінами.
3. Створити `src/test/java/com/example/hello/BasicTest.java` з тестом
   `basicAddition`.
4. Створити `ci.sh` із `set -euo pipefail` та виконати Maven збірку і копіювання
   JAR до `dist/hello.jar`.
5. Створити `ci.bat` із викликом Maven через `call` і перевіркою
   `%errorlevel%`.
6. Встановити виконуваний біт для `ci.sh`.
7. Запустити перевірку збірки та тестів.

# Очікувані файли

- `pom.xml`
- `src/test/java/com/example/hello/BasicTest.java`
- `ci.sh`
- `ci.bat`
- Після збірки: `dist/hello.jar`

# Команди перевірки

```shell
java -version
mvn -v
mvn -B -ntp verify
test -f dist/hello.jar
java -jar dist/hello.jar
git update-index --chmod=+x ci.sh
git ls-files --stage ci.sh
```

Очікуваний Maven-підсумок тесту:

```text
Tests run: 1, Failures: 0, Errors: 0
```

Очікуваний вивід JAR:

```text
Hello, World!
```

# Повідомлення про помилку

- Якщо JDK 17 або Maven не знайдено, зупинити виконання та показати результат
  відповідної перевірки `java -version` або `mvn -v`.
- Якщо наявний `pom.xml`, тест або скрипт відрізняється від очікуваного вмісту,
  не перезаписувати його автоматично та повідомити конфлікт.
- Якщо `mvn verify` завершився помилкою, показати точну причину та не вважати
  збірку успішною.
- Якщо JAR не створено або програма друкує неправильний текст, зупинити роботу.

# Ідемпотентність

- Не дублювати залежності та плагіни в `pom.xml`.
- Не додавати тест і скрипти повторно, якщо їх очікуваний вміст уже присутній.
- Повторне виконання скрипта може оновити артефакт, але не має дублювати конфігурацію.
- Наявні файли перевіряти перед зміною та не перезаписувати без необхідності.
