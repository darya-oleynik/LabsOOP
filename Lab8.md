# Лабораторная работа №8. Файловый ввод-вывод: JSON и XML

**Вариант 8. Счета (Account)**

## 1. Условие задания (Вариант 8)

**Поля:** `id`, `accountNumber`, `ownerName`, `balance`, `currency`, `openedDate`, `lastTransaction`

**Аннотации:**
- `@JsonProperty` для всех полей
- `@JsonFormat` для дат (yyyy-MM-dd)
- `@JsonIgnore` для `pinCode`

**Дополнительно:** Реализовать конвертер CSV → JSON, чтение/запись XML через Jackson XmlMapper.

---

## 2. Код программы и файлы проекта

### 2.1. `pom.xml` (Maven-зависимости)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>Lab8</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <jackson.version>2.16.1</jackson.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>${jackson.version}</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.dataformat</groupId>
            <artifactId>jackson-dataformat-xml</artifactId>
            <version>${jackson.version}</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.datatype</groupId>
            <artifactId>jackson-datatype-jsr310</artifactId>
            <version>${jackson.version}</version>
        </dependency>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>2.0.12</version>
        </dependency>
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>1.4.14</version>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.1</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

### 2.2. POJO-класс `model/Account.java`
```java
package model;

import com.fasterxml.jackson.annotation.*;
import com.fasterxml.jackson.databind.annotation.JsonDeserialize;
import com.fasterxml.jackson.databind.annotation.JsonSerialize;
import com.fasterxml.jackson.datatype.jsr310.deser.LocalDateDeserializer;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalDateSerializer;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Objects;

@JsonIgnoreProperties(ignoreUnknown = true)
@JsonInclude(JsonInclude.Include.NON_NULL)
public class Account {

    @JsonProperty("id")
    private long id;

    @JsonProperty("accountNumber")
    private String accountNumber;

    @JsonProperty("ownerName")
    private String ownerName;

    @JsonProperty("balance")
    private BigDecimal balance;

    @JsonProperty("currency")
    private String currency;

    @JsonProperty("openedDate")
    @JsonFormat(pattern = "yyyy-MM-dd")
    @JsonSerialize(using = LocalDateSerializer.class)
    @JsonDeserialize(using = LocalDateDeserializer.class)
    private LocalDate openedDate;

    @JsonProperty("lastTransaction")
    @JsonFormat(pattern = "yyyy-MM-dd")
    @JsonSerialize(using = LocalDateSerializer.class)
    @JsonDeserialize(using = LocalDateDeserializer.class)
    private LocalDate lastTransaction;

    @JsonIgnore
    private String pinCode;

    public Account() {
        this.openedDate = LocalDate.now();
    }

    @JsonCreator
    public Account(
            @JsonProperty("id") long id,
            @JsonProperty("accountNumber") String accountNumber,
            @JsonProperty("ownerName") String ownerName,
            @JsonProperty("balance") BigDecimal balance,
            @JsonProperty("currency") String currency,
            @JsonProperty("openedDate") LocalDate openedDate,
            @JsonProperty("lastTransaction") LocalDate lastTransaction) {
        this.id = id;
        this.accountNumber = accountNumber;
        this.ownerName = ownerName;
        this.balance = balance;
        this.currency = currency;
        this.openedDate = openedDate != null ? openedDate : LocalDate.now();
        this.lastTransaction = lastTransaction;
    }

    // Геттеры и сеттеры
    public long getId() { return id; }
    public void setId(long id) { this.id = id; }
    public String getAccountNumber() { return accountNumber; }
    public void setAccountNumber(String accountNumber) { this.accountNumber = accountNumber; }
    public String getOwnerName() { return ownerName; }
    public void setOwnerName(String ownerName) { this.ownerName = ownerName; }
    public BigDecimal getBalance() { return balance; }
    public void setBalance(BigDecimal balance) { this.balance = balance; }
    public String getCurrency() { return currency; }
    public void setCurrency(String currency) { this.currency = currency; }
    public LocalDate getOpenedDate() { return openedDate; }
    public void setOpenedDate(LocalDate openedDate) { this.openedDate = openedDate; }
    public LocalDate getLastTransaction() { return lastTransaction; }
    public void setLastTransaction(LocalDate lastTransaction) { this.lastTransaction = lastTransaction; }
    public String getPinCode() { return pinCode; }
    public void setPinCode(String pinCode) { this.pinCode = pinCode; }

    @Override
    public String toString() {
        return "Account{" +
                "id=" + id +
                ", accountNumber='" + accountNumber + '\'' +
                ", ownerName='" + ownerName + '\'' +
                ", balance=" + balance +
                ", currency='" + currency + '\'' +
                ", openedDate=" + openedDate +
                ", lastTransaction=" + lastTransaction +
                '}';
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Account)) return false;
        Account that = (Account) o;
        return id == that.id && Objects.equals(accountNumber, that.accountNumber) &&
               Objects.equals(ownerName, that.ownerName) && Objects.equals(balance, that.balance) &&
               Objects.equals(currency, that.currency) && Objects.equals(openedDate, that.openedDate) &&
               Objects.equals(lastTransaction, that.lastTransaction);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, accountNumber, ownerName, balance, currency, openedDate, lastTransaction);
    }
}
```

### 2.3. Исключение `exceptions/FileProcessingException.java`
```java
package exceptions;

public class FileProcessingException extends Exception {
    public FileProcessingException(String message) {
        super(message);
    }
    public FileProcessingException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### 2.4. Парсер CSV `parser/CsvParser.java`
```java
package parser;

import exceptions.FileProcessingException;
import model.Account;

import java.io.IOException;
import java.math.BigDecimal;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;

public final class CsvParser {
    private static final String DELIMITER = ";";
    private static final DateTimeFormatter DATE_FMT = DateTimeFormatter.ofPattern("yyyy-MM-dd");

    private CsvParser() {}

    public static List<Account> parseFile(String filePath) throws FileProcessingException {
        Path path = Path.of(filePath);
        if (!Files.exists(path)) {
            throw new FileProcessingException("CSV-файл не найден: " + filePath);
        }

        List<Account> accounts = new ArrayList<>();
        int errors = 0;

        try {
            List<String> lines = Files.readAllLines(path, StandardCharsets.UTF_8);
            if (lines.isEmpty()) return accounts;

            for (int i = 1; i < lines.size(); i++) {
                String line = lines.get(i).strip();
                if (line.isEmpty()) continue;
                try {
                    accounts.add(parseLine(line));
                } catch (RuntimeException ex) {
                    errors++;
                }
            }
        } catch (IOException e) {
            throw new FileProcessingException("Ошибка чтения CSV: " + filePath, e);
        }

        System.out.println("=== Статистика обработки CSV ===");
        System.out.println("Успешно прочитано: " + accounts.size());
        System.out.println("Пропущено с ошибками: " + errors);

        return accounts;
    }

    private static Account parseLine(String line) {
        String[] parts = line.split(DELIMITER, -1);
        if (parts.length < 8) throw new IllegalArgumentException("Недостаточно колонок");

        Account a = new Account();
        a.setId(Long.parseLong(parts[0].trim()));
        a.setAccountNumber(parts[1].trim());
        a.setOwnerName(parts[2].trim());
        a.setBalance(new BigDecimal(parts[3].trim()));
        a.setCurrency(parts[4].trim());
        a.setOpenedDate(LocalDate.parse(parts[5].trim(), DATE_FMT));
        String lastTx = parts[6].trim();
        a.setLastTransaction(lastTx.isEmpty() ? null : LocalDate.parse(lastTx, DATE_FMT));
        a.setPinCode(parts[7].trim());
        return a;
    }
}
```

### 2.5. Парсер JSON `parser/JsonParser.java`
```java
package parser;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import exceptions.FileProcessingException;
import model.Account;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

public final class JsonParser {
    private static final Logger logger = LoggerFactory.getLogger(JsonParser.class);
    private static final ObjectMapper MAPPER = createObjectMapper();

    private JsonParser() {}

    private static ObjectMapper createObjectMapper() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.registerModule(new JavaTimeModule());
        mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
        mapper.enable(SerializationFeature.INDENT_OUTPUT);
        return mapper;
    }

    public static List<Account> readAccountsFromJson(String filePath) throws FileProcessingException {
        logger.info("Чтение JSON-файла: {}", filePath);
        File file = new File(filePath);
        if (!file.exists()) throw new FileProcessingException("JSON-файл не найден: " + filePath);
        try {
            List<Account> accounts = MAPPER.readValue(file, new TypeReference<List<Account>>() {});
            logger.info("Прочитано {} счетов из JSON", accounts.size());
            return accounts;
        } catch (IOException e) {
            throw new FileProcessingException("Ошибка чтения JSON: " + filePath, e);
        }
    }

    public static void writeAccountsToJson(List<Account> accounts, String filePath) throws FileProcessingException {
        logger.info("Запись JSON-файла: {}", filePath);
        try {
            Path parent = Path.of(filePath).toAbsolutePath().getParent();
            if (parent != null) Files.createDirectories(parent);
            MAPPER.writeValue(new File(filePath), accounts);
            logger.info("Записано {} счетов в JSON", accounts.size());
        } catch (IOException e) {
            throw new FileProcessingException("Ошибка записи JSON: " + filePath, e);
        }
    }
}
```

### 2.6. Парсер XML `parser/XmlParser.java`
```java
package parser;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;
import com.fasterxml.jackson.databind.SerializationFeature;
import com.fasterxml.jackson.dataformat.xml.XmlMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import exceptions.FileProcessingException;
import model.Account;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.File;
import java.io.IOException;
import java.util.List;

public final class XmlParser {
    private static final Logger logger = LoggerFactory.getLogger(XmlParser.class);
    private static final XmlMapper XML_MAPPER = createXmlMapper();

    private XmlParser() {}

    private static XmlMapper createXmlMapper() {
        XmlMapper xmlMapper = new XmlMapper();
        xmlMapper.registerModule(new JavaTimeModule());
        xmlMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
        xmlMapper.enable(SerializationFeature.INDENT_OUTPUT);
        return xmlMapper;
    }

    public static List<Account> readAccountsFromXml(String filePath) throws FileProcessingException {
        logger.info("Чтение XML-файла: {}", filePath);
        File file = new File(filePath);
        if (!file.exists()) throw new FileProcessingException("XML-файл не найден: " + filePath);
        try {
            AccountsWrapper wrapper = XML_MAPPER.readValue(file, AccountsWrapper.class);
            logger.info("Прочитано {} счетов из XML", wrapper.getAccounts().size());
            return wrapper.getAccounts();
        } catch (IOException e) {
            throw new FileProcessingException("Ошибка чтения XML: " + filePath, e);
        }
    }

    public static void writeAccountsToXml(List<Account> accounts, String filePath) throws FileProcessingException {
        logger.info("Запись XML-файла: {}", filePath);
        try {
            XML_MAPPER.writeValue(new File(filePath), new AccountsWrapper(accounts));
            logger.info("Записано {} счетов в XML", accounts.size());
        } catch (IOException e) {
            throw new FileProcessingException("Ошибка записи XML: " + filePath, e);
        }
    }

    @JsonIgnoreProperties(ignoreUnknown = true)
    public static class AccountsWrapper {
        private List<Account> accounts;
        public AccountsWrapper() {}
        public AccountsWrapper(List<Account> accounts) { this.accounts = accounts; }
        @JsonProperty("account")
        public List<Account> getAccounts() { return accounts; }
        public void setAccounts(List<Account> accounts) { this.accounts = accounts; }
    }
}
```

### 2.7. Конвертер CSV→JSON `converter/CsvToJsonConverter.java`
```java
package converter;

import exceptions.FileProcessingException;
import model.Account;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import parser.CsvParser;
import parser.JsonParser;

import java.time.LocalDate;
import java.util.List;

public final class CsvToJsonConverter {
    private static final Logger logger = LoggerFactory.getLogger(CsvToJsonConverter.class);

    private CsvToJsonConverter() {}

    public static void convert(String csvFilePath, String jsonFilePath) throws FileProcessingException {
        logger.info("Начало конвертации CSV → JSON");
        logger.info("Входной файл:  {}", csvFilePath);
        logger.info("Выходной файл: {}", jsonFilePath);

        long start = System.currentTimeMillis();
        List<Account> accounts = CsvParser.parseFile(csvFilePath);

        LocalDate today = LocalDate.now();
        accounts.forEach(a -> {
            if (a.getLastTransaction() == null) a.setLastTransaction(today);
        });

        JsonParser.writeAccountsToJson(accounts, jsonFilePath);

        long duration = System.currentTimeMillis() - start;
        logger.info("Конвертация завершена за {} мс", duration);
        logger.info("Обработано {} счетов", accounts.size());
    }
}
```

### 2.8. Главный класс `org/example/Main.java`
```java
package org.example;

import converter.CsvToJsonConverter;
import exceptions.FileProcessingException;
import model.Account;
import parser.JsonParser;
import parser.XmlParser;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class Main {
    private static final String CSV_FILE  = "src/main/resources/accounts.csv";
    private static final String JSON_FILE = "src/main/resources/accounts.json";
    private static final String XML_FILE  = "src/main/resources/accounts.xml";

    public static void main(String[] args) {
        System.out.println("=== Работа с JSON и XML (Вариант 8: Account) ===\n");

        try {
            System.out.println("1. Конвертация CSV → JSON:");
            CsvToJsonConverter.convert(CSV_FILE, JSON_FILE);
            System.out.println("✓ Конвертация завершена\n");

            System.out.println("2. Чтение из JSON:");
            List<Account> fromJson = JsonParser.readAccountsFromJson(JSON_FILE);
            System.out.println("Прочитано счетов: " + fromJson.size());
            fromJson.stream().limit(3).forEach(System.out::println);
            printStats(fromJson);
            System.out.println();

            System.out.println("3. Запись в XML:");
            XmlParser.writeAccountsToXml(fromJson, XML_FILE);
            System.out.println("Записано счетов: " + fromJson.size() + "\n");

            System.out.println("4. Чтение из XML:");
            List<Account> fromXml = XmlParser.readAccountsFromXml(XML_FILE);
            System.out.println("Прочитано счетов: " + fromXml.size());
            fromXml.stream().limit(3).forEach(System.out::println);

        } catch (FileProcessingException e) {
            System.err.println("Ошибка: " + e.getMessage());
        }
    }

    private static void printStats(List<Account> accounts) {
        if (accounts.isEmpty()) return;
        long total = accounts.size();
        BigDecimal totalBalance = accounts.stream().map(Account::getBalance).reduce(BigDecimal.ZERO, BigDecimal::add);
        BigDecimal avgBalance = totalBalance.divide(BigDecimal.valueOf(total), 2, RoundingMode.HALF_UP);
        long distinctCurrencies = accounts.stream().map(Account::getCurrency).distinct().count();

        System.out.println("--- Статистика ---");
        System.out.println("Всего счетов:        " + total);
        System.out.println("Суммарный баланс:    " + totalBalance);
        System.out.println("Средний баланс:      " + avgBalance);
        System.out.println("Разных валют:        " + distinctCurrencies);
    }
}
```

### 2.9. Файл данных `resources/accounts.csv`
```csv
id;accountNumber;ownerName;balance;currency;openedDate;lastTransaction;pinCode
1;40817810099910004312;Иванов И.И.;125000.50;RUB;2020-05-12;2026-01-10;1234
2;40817810099910004313;Петров П.П.;840.00;USD;2019-11-03;2025-12-28;5678
3;40817810099910004314;Сидорова А.В.;250000.00;RUB;2021-02-17;;9012
4;40817810099910004315;Смирнов С.С.;1500.75;EUR;2022-07-01;2026-01-05;3456
5;40817810099910004316;Козлов К.К.;32000.00;RUB;2018-09-23;2025-11-19;7890
```

### 2.10. Конфигурация логов `resources/logback.xml`
```xml
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{20} - %msg%n</pattern>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="STDOUT"/>
    </root>
</configuration>
```

---

## 3. Вывод консоли (Результат работы)

```text
=== Работа с JSON и XML (Вариант 8: Account) ===

1. Конвертация CSV → JSON:
2026-11-25 02:14:28 [main] INFO  c.CsvToJsonConverter - Начало конвертации CSV → JSON
2026-11-25 02:14:28 [main] INFO  c.CsvToJsonConverter - Входной файл:  src/main/resources/accounts.csv
2026-11-25 02:14:28 [main] INFO  c.CsvToJsonConverter - Выходной файл: src/main/resources/accounts.json
=== Статистика обработки CSV ===
Успешно прочитано: 5
Пропущено с ошибками: 0
2026-11-25 02:14:28 [main] INFO  parser.JsonParser - Запись JSON-файла: src/main/resources/accounts.json
2026-11-25 02:14:28 [main] INFO  parser.JsonParser - Записано 5 счетов в JSON
2026-11-25 02:14:28 [main] INFO  c.CsvToJsonConverter - Конвертация завершена за 368 мс
2026-11-25 02:14:28 [main] INFO  c.CsvToJsonConverter - Обработано 5 счетов
✓ Конвертация завершена

2. Чтение из JSON:
2026-11-25 02:14:28 [main] INFO  parser.JsonParser - Чтение JSON-файла: src/main/resources/accounts.json
2026-11-25 02:14:28 [main] INFO  parser.JsonParser - Прочитано 5 счетов из JSON
Прочитано счетов: 5
Account{id=1, accountNumber='40817810099910004312', ownerName='Иванов И.И.', balance=125000.50, currency='RUB', openedDate=2020-05-12, lastTransaction=2026-01-10}
Account{id=2, accountNumber='40817810099910004313', ownerName='Петров П.П.', balance=840.00, currency='USD', openedDate=2019-11-03, lastTransaction=2025-12-28}
Account{id=3, accountNumber='40817810099910004314', ownerName='Сидорова А.В.', balance=250000.00, currency='RUB', openedDate=2021-02-17, lastTransaction=2026-11-25}
--- Статистика ---
Всего счетов:        5
Суммарный баланс:    409341.25
Средний баланс:      81868.25
Разных валют:        3

3. Запись в XML:
2026-11-25 02:14:28 [main] INFO  parser.XmlParser - Запись XML-файла: src/main/resources/accounts.xml
2026-11-25 02:14:28 [main] INFO  parser.XmlParser - Записано 5 счетов в XML
Записано счетов: 5

4. Чтение из XML:
2026-11-25 02:14:28 [main] INFO  parser.XmlParser - Чтение XML-файла: src/main/resources/accounts.xml
2026-11-25 02:14:28 [main] INFO  parser.XmlParser - Прочитано 5 счетов из XML
Прочитано счетов: 5
Account{id=1, accountNumber='40817810099910004312', ownerName='Иванов И.И.', balance=125000.50, currency='RUB', openedDate=2020-05-12, lastTransaction=2026-01-10}
Account{id=2, accountNumber='40817810099910004313', ownerName='Петров П.П.', balance=840.00, currency='USD', openedDate=2019-11-03, lastTransaction=2025-12-28}
Account{id=3, accountNumber='40817810099910004314', ownerName='Сидорова А.В.', balance=250000.00, currency='RUB', openedDate=2021-02-17, lastTransaction=2026-11-25}
```

---

## 4. Ответы на контрольные вопросы (кратко)

1. **Что такое JSON?** Текстовый формат обмена данными, основанный на синтаксисе JavaScript. Состоит из объектов (ключ-значение) и массивов.
2. **Что такое XML?** Расширяемый язык разметки. Представляет данные в виде древовидной структуры с помощью тегов.
3. **Преимущества JSON перед XML:** Более компактный, быстрее парсится, проще читается человеком, нативно поддерживается в JS.
4. **Преимущества XML перед JSON:** Поддержка схем (XSD) для строгой валидации, пространства имен, поддержка XSLT-трансформаций, возможность оставлять комментарии.
5. **Для чего используется Jackson?** Это библиотека для сериализации (Java-объект → JSON/XML) и десериализации (JSON/XML → Java-объект).
6. **Аннотация `@JsonProperty`** — задает имя поля при сериализации/десериализации (если оно отличается от имени переменной в Java).
7. **Аннотация `@JsonIgnore`** — указывает Jackson игнорировать поле (не сохранять в файл и не читать из файла).
8. **Аннотация `@JsonFormat`** — задает конкретный формат (например, паттерн даты "yyyy-MM-dd").
9. **Как обрабатываются даты?** Подключается модуль `JavaTimeModule`, отключается запись дат в виде таймстампов (`.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)`), при необходимости используется `@JsonFormat`.
10. **Красивое форматирование JSON:** `mapper.enable(SerializationFeature.INDENT_OUTPUT);`
11. **Как прочитать массив объектов?** Использовать `TypeReference`: `mapper.readValue(file, new TypeReference<List<Book>>() {});`
12. **Как использовать Jackson для XML?** Использовать класс `XmlMapper` вместо `ObjectMapper` (работает аналогично).
13. **Отличие `ObjectMapper` от `XmlMapper`?** `XmlMapper` наследуется от `ObjectMapper` и настроен на чтение/запись XML вместо JSON.
14. **Сериализация и десериализация:** Сериализация — превращение объекта в поток байтов/текст. Десериализация — обратный процесс (из текста в объект).
15. **Как обрабатывать неизвестные поля?** Добавить над классом аннотацию `@JsonIgnoreProperties(ignoreUnknown = true)`.
16. **Как реализовать конвертер CSV → JSON?** Прочитать CSV-файл (например, через `Files.readAllLines`), распарсить строки в список объектов, затем сохранить этот список через `ObjectMapper` в JSON.
17. **Как добавить поддержку Java 8 Time API?** Зарегистрировать модуль: `mapper.registerModule(new JavaTimeModule());`.


<img width="1280" height="767" alt="image" src="https://github.com/user-attachments/assets/16b040f3-7ed3-4412-9ff0-1f5c15c8c7ca" />

