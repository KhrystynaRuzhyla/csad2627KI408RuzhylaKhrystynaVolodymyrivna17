---
name: build-and-test
description: Use this skill to configure Maven, JUnit tests, cross-platform build scripts, and verify the Java Hello World project.
---

# Build and Test

## Вхідні дані

- Наявний файл `src/main/java/com/example/hello/Main.java`.
- Наявний файл `src/main/java/com/example/hello/Calculator.java`.
- Обидва файли мають належати пакету `com.example.hello`.

## Очікуваний результат

### pom.xml

Створити або перевірити Maven-конфігурацію з такими параметрами:

- `groupId`: `com.example`
- `artifactId`: `hello`
- `version`: `1.0.0`
- `packaging`: `jar`
- `maven.compiler.release`: `17`
- `project.build.sourceEncoding`: `UTF-8`
- Залежність `org.junit.jupiter:junit-jupiter:5.10.2` зі scope `test`
- `maven-surefire-plugin:3.2.5`
- `maven-jar-plugin:3.4.1` з `mainClass` рівним `com.example.hello.Main`
- Maven build з `finalName: hello`

Не дублювати залежності та плагіни в наявному `pom.xml`.
Якщо конфігурація існує з іншим вмістом, повідомити про відмінність і не
перезаписувати файл автоматично.

### Юніт-тест

Створити файл
`src/test/java/com/example/hello/BasicTest.java`:

```java
package com.example.hello;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

class BasicTest {
    @Test
    void basicAddition() {
        assertEquals(5, Calculator.add(2, 3));
    }
}
```

Не створювати каталог `tests/`.

### ci.sh

Створити bash-скрипт у корені репозиторію:

```bash
#!/usr/bin/env bash
set -euo pipefail

mvn -B -ntp verify
mkdir -p dist
cp target/hello.jar dist/hello.jar
```

Після створення встановити виконуваний біт:

```shell
git update-index --chmod=+x ci.sh
```

### ci.bat

Створити Windows-скрипт у корені репозиторію:

```bat
@echo off
call mvn -B -ntp verify
if not "%errorlevel%"=="0" exit /b %errorlevel%

if not exist dist mkdir dist
copy /Y target\hello.jar dist\hello.jar
if errorlevel 1 exit /b %errorlevel%
```

Скрипт має викликати Maven через `call`, перевіряти `%errorlevel%` після
команди та завершуватися ненульовим кодом при помилці.

## Приклад входу

```text
src/main/java/com/example/hello/Main.java
src/main/java/com/example/hello/Calculator.java
```

## Очікуваний результат після виконання

- Створено або перевірено `pom.xml` з JUnit і правильними плагінами.
- Створено тест `BasicTest.basicAddition`.
- Створено `ci.sh` і `ci.bat`.
- Після збірки існує `dist/hello.jar`.
- Команда `mvn verify` завершується успішно.
- Команда `java -jar dist/hello.jar` друкує `Hello, World!`.

## Перевірки

1. Перевірити встановлення JDK 17:

   ```shell
   java -version
   ```

2. Перевірити встановлення Maven:

   ```shell
   mvn -v
   ```

3. Запустити збірку та тести:

   ```shell
   mvn -B -ntp verify
   ```

4. У виводі Maven переконатися в такому підсумку тестів:

   ```text
   Tests run: 1, Failures: 0, Errors: 0
   ```

5. Перевірити артефакт:

   ```shell
   test -f dist/hello.jar
   java -jar dist/hello.jar
   ```

Очікуваний вивід `java -jar dist/hello.jar`:

```text
Hello, World!
```

## Типові помилки

- JDK 17 не знайдено або доступна інша версія: перевірити `java -version`;
  збірка не вважається успішною, доки не налаштовано сумісний JDK.
- Maven не знайдено: перевірити `mvn -v`; додати Maven до `PATH` або запустити
  доступний Maven wrapper.
- У `ci.bat` Maven викликається без `call`: скрипт може перерватися до перевірки
  Maven і копіювання артефакта. Завжди використовувати `call mvn`.
- Плагін або залежність дублюється в `pom.xml`: видаляти дублікат не слід до
  перевірки існуючої конфігурації; повторний запуск має бути ідемпотентним.
