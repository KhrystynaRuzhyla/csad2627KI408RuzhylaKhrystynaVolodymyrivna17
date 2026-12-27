---
name: project-scaffold
description: Use this skill when creating or validating the Java/Maven Hello World project structure for the hello project.
---

# Project Scaffold

## Вхідні дані

- `language=Java`
- `project_name=hello`

## Очікувана структура Maven

Створити таку структуру проєкту:

```text
src/
  main/
    java/
      com/
        example/
          hello/
            Main.java
            Calculator.java
  test/
    java/
docs/
pom.xml
README.md
dist/
```

`src/test/java` є обов'язковим каталогом для тестів за конвенцією Maven.
Окремий каталог `tests/` не створювати.

## Очікуваний вміст

### Main.java

Клас `Main` повинен знаходитися в пакеті `com.example.hello`. Метод `main`
повинен друкувати `Hello, World!` і використовувати `Calculator.add`.

Очікувана сигнатура:

```java
package com.example.hello;

public class Main {
    public static void main(String[] args) {
        Calculator.add(2, 3);
        System.out.println("Hello, World!");
    }
}
```

### Calculator.java

Клас має бути `public final class Calculator` і надавати статичний метод
`public static int add(int a, int b)`.

Очікувана структура:

```java
package com.example.hello;

public final class Calculator {
    public static int add(int a, int b) {
        return a + b;
    }
}
```

## Правила роботи з файлами

- Не перезаписувати наявні файли.
- Перед зміною перевірити вміст існуючого файла.
- Якщо файл уже існує і його вміст відрізняється від очікуваного,
  зупинити зміни для цього файла і повідомити користувача.
- Не створювати окремий каталог `tests/`.
- Якщо `README.md` вже існує, не змінювати його без окремої необхідності.
- Порожній каталог `docs/` повинен залишатися частиною структури після
  створення scaffold.

## Приклад входу

```text
language=Java
project_name=hello
```

## Очікуваний результат

- Створено або перевірено структуру Maven для проєкту `hello`.
- Існує `src/main/java/com/example/hello/Main.java`.
- Існує `src/main/java/com/example/hello/Calculator.java`.
- Існує каталог `src/test/java`.
- Існує порожній каталог `docs/`.
- Якщо збірка вже виконана, застосована команда запуску:

  ```shell
  java -jar dist/hello.jar
  ```

## Перевірки

- Перевірити, що `src/main/java/com/example/hello/Main.java` існує.
- Перевірити, що `Main.main` друкує `Hello, World!`.
- Перевірити, що `Main` використовує `Calculator.add`.
- Перевірити, що `Calculator` оголошено як `public final class`.
- Перевірити, що метод `add` має сигнатуру `public static int add(int a, int b)`.
- Після збірки перевірити очікувану команду запуску:

  ```shell
  java -jar dist/hello.jar
  ```

Очікуваний вивід цієї команди:

```text
Hello, World!
```

## Типова помилка

Якщо файл уже існує з іншим вмістом, не перезаписувати його. Повідомити:

```text
Файл уже існує з іншим вмістом: <шлях>
```
