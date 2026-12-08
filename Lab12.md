
# Лабораторная работа №12. JDBC: транзакции и пакетная обработка

## Условие

**Вариант 8. Счета (Account).**

Цель работы — освоить управление транзакциями в JDBC, пакетную обработку данных, использование пула соединений HikariCP и выполнение UPSERT-операций.

Таблица accounts содержит следующие поля:

- id — идентификатор счёта;
- account_number — номер счёта;
- owner_name — имя владельца;
- balance — баланс;
- currency — валюта;
- opened_date — дата открытия счёта.

Дополнительно добавлено поле owner_id для идентификации владельца при переназначении счетов.

Необходимо реализовать:

1. Метод transferAccounts(long fromOwnerId, long toOwnerId) для переназначения счетов от одного владельца другому в рамках одной транзакции. При конфликте номеров счетов необходимо выполнить откат транзакции.
2. Метод batchInsert(List<Account> accounts) для пакетной вставки 6000 записей.
3. Построчную вставку 6000 записей и сравнение её производительности с пакетной вставкой.
4. Метод saveOrUpdate(Account account) для вставки или обновления счёта по его номеру с использованием INSERT ... ON CONFLICT DO UPDATE.
5. Пул соединений HikariCP.
6. Сравнение времени выполнения 100 последовательных запросов с пулом соединений и без него.
7. Проверку всех реализованных операций в методе main().

Для демонстрации конфликтов при переназначении счетов используется составное ограничение уникальности UNIQUE (owner_id, account_number). При выполнении UPSERT поиск производится по номеру счёта, а неоднозначные номера отклоняются.

Среда разработки: IntelliJ IDEA, Java 17, Maven, PostgreSQL, pgAdmin 4.

## Коды файлов

### pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>ru.lab</groupId>
    <artifactId>lab12-account</artifactId>
    <version>1.0</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>

        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <version>42.7.1</version>
        </dependency>

        <dependency>
            <groupId>com.zaxxer</groupId>
            <artifactId>HikariCP</artifactId>
            <version>5.0.1</version>
        </dependency>

        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>2.0.9</version>
        </dependency>

        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-simple</artifactId>
            <version>2.0.9</version>
        </dependency>

    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.11.0</version>
            </plugin>
        </plugins>
    </build>

</project>
```

### src/main/resources/application.properties

```properties
db.url=jdbc:postgresql://localhost:5432/lab12
db.user=postgres
db.password=pass
```

### src/main/java/config/DatabaseConfig.java

```java
package config;
import java.io.*;
import java.sql.*;
import java.util.Properties;

public final class DatabaseConfig {
    private static final Properties P = new Properties();

    static {
        try (InputStream in = DatabaseConfig.class
                .getResourceAsStream("/application.properties")) {
            if (in == null)
                throw new IOException("Нет файла конфигурации");
            P.load(in);
        } catch (IOException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    public static String url() {
        return P.getProperty("db.url");
    }

    public static String user() {
        return P.getProperty("db.user");
    }

    public static String password() {
        return System.getenv().getOrDefault(
                "DB_PASSWORD", P.getProperty("db.password"));
    }

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(url(), user(), password());
    }
}
```

### src/main/java/config/DataSourceProvider.java

```java
package config;
import com.zaxxer.hikari.*;
import java.sql.*;

public final class DataSourceProvider {
    private static HikariDataSource pool;

    public static synchronized HikariDataSource getDataSource() {
        if (pool == null) {
            HikariConfig c = new HikariConfig();

            c.setJdbcUrl(DatabaseConfig.url());
            c.setUsername(DatabaseConfig.user());
            c.setPassword(DatabaseConfig.password());

            c.setMaximumPoolSize(10);
            c.setMinimumIdle(2);
            c.setConnectionTimeout(30000);
            c.setIdleTimeout(600000);
            c.setMaxLifetime(1800000);

            pool = new HikariDataSource(c);
        }
        return pool;
    }

    public static Connection getConnection() throws SQLException {
        return getDataSource().getConnection();
    }

    public static synchronized void close() {
        if (pool != null) {
            pool.close();
            pool = null;
        }
    }
}
```

### src/main/java/model/Account.java

```java
package model;
import java.math.BigDecimal;
import java.time.LocalDate;

public record Account(
        String accountNumber,
        long ownerId,
        String ownerName,
        BigDecimal balance,
        String currency,
        LocalDate openedDate
) { }
```

### src/main/java/init/DatabaseInitializer.java

```java
package init;
import config.DataSourceProvider;
import java.sql.*;

public final class DatabaseInitializer {
    public static void createTable() throws SQLException {
        try (Connection c = DataSourceProvider.getConnection();
             Statement s = c.createStatement()) {

            s.execute("""
                CREATE TABLE IF NOT EXISTS accounts (
                    id BIGSERIAL PRIMARY KEY,
                    account_number VARCHAR(80) NOT NULL,
                    owner_id BIGINT NOT NULL,
                    owner_name VARCHAR(255) NOT NULL,
                    balance NUMERIC(18,2) NOT NULL,
                    currency VARCHAR(3) NOT NULL,
                    opened_date DATE NOT NULL,
                    UNIQUE (owner_id, account_number)
                )
                """);
        }
    }
}
```

### src/main/java/dao/AccountDao.java

```java
package dao;
import model.Account;
import java.sql.SQLException;
import java.util.List;

public interface AccountDao {
    int batchInsert(List<Account> accounts) throws SQLException;

    int insertRowByRow(List<Account> accounts) throws SQLException;

    long saveOrUpdate(Account account) throws SQLException;
}
```

### src/main/java/dao/AccountDaoImpl.java

```java
package dao;
import config.DataSourceProvider;
import model.Account;
import java.sql.*;
import java.util.List;

public class AccountDaoImpl implements AccountDao {

    private static final String INSERT =
            "INSERT INTO accounts " +
            "(account_number, owner_id, owner_name, balance, " +
            "currency, opened_date) VALUES (?, ?, ?, ?, ?, ?)";

    private void bind(PreparedStatement p, Account a)
            throws SQLException {

        p.setString(1, a.accountNumber());
        p.setLong(2, a.ownerId());
        p.setString(3, a.ownerName());
        p.setBigDecimal(4, a.balance());
        p.setString(5, a.currency());
        p.setObject(6, a.openedDate());
    }

    @Override
    public int batchInsert(List<Account> accounts)
            throws SQLException {
        return insert(accounts, true);
    }

    @Override
    public int insertRowByRow(List<Account> accounts)
            throws SQLException {
        return insert(accounts, false);
    }

    private int insert(List<Account> accounts, boolean batch)
            throws SQLException {

        try (Connection c = DataSourceProvider.getConnection()) {
            c.setAutoCommit(false);

            try (PreparedStatement p = c.prepareStatement(INSERT)) {
                int count = 0;

                for (Account a : accounts) {
                    bind(p, a);

                    if (batch)
                        p.addBatch();
                    else
                        count += p.executeUpdate();
                }

                if (batch) {
                    for (int n : p.executeBatch()) {
                        if (n == Statement.EXECUTE_FAILED)
                            throw new SQLException(
                                    "Ошибка пакетной вставки");

                        count += n == Statement.SUCCESS_NO_INFO ? 1 : n;
                    }
                }

                c.commit();
                return count;

            } catch (SQLException | RuntimeException e) {
                try {
                    c.rollback();
                } catch (SQLException x) {
                    e.addSuppressed(x);
                }
                throw e;
            }
        }
    }

    // Поиск по номеру во всей таблице;
    // неоднозначный номер отклоняется.
    @Override
    public long saveOrUpdate(Account a) throws SQLException {
        try (Connection c = DataSourceProvider.getConnection()) {
            c.setAutoCommit(false);

            try {
                try (Statement s = c.createStatement()) {
                    s.execute("""
                        LOCK TABLE accounts
                        IN SHARE ROW EXCLUSIVE MODE
                        """);
                }

                long keyOwner = a.ownerId();

                try (PreparedStatement p = c.prepareStatement(
                        "SELECT owner_id FROM accounts " +
                        "WHERE account_number = ?")) {

                    p.setString(1, a.accountNumber());

                    try (ResultSet r = p.executeQuery()) {
                        if (r.next()) {
                            keyOwner = r.getLong(1);

                            if (r.next())
                                throw new SQLException(
                                        "Неоднозначный номер счета");
                        }
                    }
                }

                String sql = INSERT + """
                     ON CONFLICT (owner_id, account_number)
                     DO UPDATE SET
                     owner_id = ?,
                     owner_name = EXCLUDED.owner_name,
                     balance = EXCLUDED.balance,
                     currency = EXCLUDED.currency,
                     opened_date = EXCLUDED.opened_date
                     RETURNING id
                    """;

                long id;

                try (PreparedStatement p = c.prepareStatement(sql)) {
                    bind(p, a);
                    p.setLong(2, keyOwner);
                    p.setLong(7, a.ownerId());

                    try (ResultSet r = p.executeQuery()) {
                        if (!r.next())
                            throw new SQLException("Нет ID");

                        id = r.getLong(1);
                    }
                }

                c.commit();
                return id;

            } catch (SQLException | RuntimeException e) {
                try {
                    c.rollback();
                } catch (SQLException x) {
                    e.addSuppressed(x);
                }
                throw e;
            }
        }
    }
}
```

### src/main/java/service/AccountService.java

```java
package service;
import config.DataSourceProvider;
import java.sql.*;

public class AccountService {

    public int transferAccounts(long fromOwnerId, long toOwnerId)
            throws SQLException {

        if (fromOwnerId == toOwnerId)
            throw new SQLException("Владельцы должны различаться");

        try (Connection c = DataSourceProvider.getConnection()) {
            c.setAutoCommit(false);

            try {
                try (Statement s = c.createStatement()) {
                    s.execute(
                            "LOCK TABLE accounts " +
                            "IN SHARE ROW EXCLUSIVE MODE");
                }

                String name;

                try (PreparedStatement p = c.prepareStatement(
                        "SELECT DISTINCT owner_name FROM accounts " +
                        "WHERE owner_id = ?")) {

                    p.setLong(1, toOwnerId);

                    try (ResultSet r = p.executeQuery()) {
                        if (!r.next())
                            throw new SQLException(
                                    "Целевой владелец не найден");

                        name = r.getString(1);

                        if (r.next())
                            throw new SQLException(
                                    "Неоднозначное имя владельца");
                    }
                }

                try (PreparedStatement p = c.prepareStatement(
                        "SELECT a.account_number FROM accounts a " +
                        "JOIN accounts b " +
                        "ON a.account_number=b.account_number " +
                        "WHERE a.owner_id=? AND b.owner_id=?")) {

                    p.setLong(1, fromOwnerId);
                    p.setLong(2, toOwnerId);

                    try (ResultSet r = p.executeQuery()) {
                        if (r.next())
                            throw new SQLException(
                                    "Конфликт номера: " +
                                    r.getString(1), "23505");
                    }
                }

                int count;

                try (PreparedStatement p = c.prepareStatement(
                        "UPDATE accounts SET owner_id=?, " +
                        "owner_name=? WHERE owner_id=?")) {

                    p.setLong(1, toOwnerId);
                    p.setString(2, name);
                    p.setLong(3, fromOwnerId);

                    count = p.executeUpdate();
                }

                c.commit();
                return count;

            } catch (SQLException | RuntimeException e) {
                try {
                    c.rollback();
                } catch (SQLException x) {
                    e.addSuppressed(x);
                }
                throw e;
            }
        }
    }

    public long count(long ownerId) throws SQLException {
        try (Connection c = DataSourceProvider.getConnection();
             PreparedStatement p = c.prepareStatement(
                     "SELECT COUNT(*) FROM accounts WHERE owner_id=?")) {

            p.setLong(1, ownerId);

            try (ResultSet r = p.executeQuery()) {
                r.next();
                return r.getLong(1);
            }
        }
    }
}
```

### src/main/java/util/PerformanceUtil.java

```java
package util;
import config.*;
import java.sql.*;

public final class PerformanceUtil {

    private static void query(boolean pooled) throws SQLException {
        try (Connection c = pooled
                     ? DataSourceProvider.getConnection()
                     : DatabaseConfig.getConnection();

             PreparedStatement p = c.prepareStatement("SELECT 1");
             ResultSet r = p.executeQuery()) {

            if (!r.next() || r.getInt(1) != 1)
                throw new SQLException("Ошибка проверки");
        }
    }

    public static double measure(int n, boolean pooled)
            throws SQLException {

        for (int i = 0; i < 5; i++)
            query(pooled);

        long start = System.nanoTime();

        for (int i = 0; i < n; i++)
            query(pooled);

        return (System.nanoTime() - start) / 1_000_000.0;
    }
}
```

### src/main/java/Main.java

```java
import config.*;
import dao.*;
import init.DatabaseInitializer;
import model.Account;
import service.AccountService;
import util.PerformanceUtil;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.sql.*;
import java.util.*;

public class Main {

    private static Account account(
            String number, long owner, String name, long balance) {

        return new Account(
                number,
                owner,
                name,
                BigDecimal.valueOf(balance),
                "RUB",
                LocalDate.of(2026, 1, 1)
        );
    }

    private static List<Account> generate(
            String prefix, long owner, int n) {

        List<Account> list = new ArrayList<>();

        for (int i = 1; i <= n; i++) {
            list.add(account(
                    prefix + i,
                    owner,
                    "Тестовый владелец",
                    i * 100L));
        }

        return list;
    }

    public static void main(String[] args) {

        AccountDao dao = new AccountDaoImpl();
        AccountService service = new AccountService();

        String run = UUID.randomUUID().toString() + "-";

        long base = System.currentTimeMillis() * 10;
        long a = base + 1;
        long b = base + 2;
        long x = base + 3;
        long y = base + 4;

        try {
            DatabaseInitializer.createTable();

            System.out.println("=== Переназначение счетов ===");

            dao.batchInsert(List.of(
                    account(run + "A", a, "Иванов Иван", 1000),
                    account(run + "B", a, "Иванов Иван", 2000),
                    account(run + "C", b, "Петров Петр", 3000)
            ));

            System.out.println("До: " +
                    service.count(a) + " / " + service.count(b));

            System.out.println("Переназначено счетов: " +
                    service.transferAccounts(a, b));

            System.out.println("После: " +
                    service.count(a) + " / " + service.count(b));

            System.out.println(
                    "\n=== Проверка rollback при конфликте ===");

            dao.batchInsert(List.of(
                    account(run + "D", x, "Сидорова Анна", 100),
                    account(run + "E", x, "Сидорова Анна", 200),
                    account(run + "D", y, "Смирнова Ольга", 300)
            ));

            try {
                service.transferAccounts(x, y);
                throw new IllegalStateException(
                        "Конфликт не обнаружен");

            } catch (SQLException e) {
                if (!"23505".equals(e.getSQLState()))
                    throw e;

                System.out.println(
                        "Транзакция отменена: " + e.getMessage());
            }

            if (service.count(x) != 2 || service.count(y) != 1)
                throw new IllegalStateException(
                        "Откат не подтвержден");

            System.out.println("После отката: " +
                    service.count(x) + " / " + service.count(y));

            System.out.println(
                    "\n=== Сравнение вставки 6000 счетов ===");

            List<Account> rows = generate(
                    run + "ROW-", base + 5, 6000);

            List<Account> batch = generate(
                    run + "BATCH-", base + 6, 6000);

            long start = System.nanoTime();

            int nr = dao.insertRowByRow(rows);

            double tr = (System.nanoTime() - start) / 1e6;

            start = System.nanoTime();

            int nb = dao.batchInsert(batch);

            double tb = (System.nanoTime() - start) / 1e6;

            if (nr != 6000 || nb != 6000)
                throw new IllegalStateException(
                        "Неверное количество записей");

            System.out.printf(
                    "Построчная вставка: %d записей за %.2f мс%n" +
                    "Пакетная вставка: %d записей за %.2f мс%n" +
                    "Ускорение: %.2fx%n",
                    nr, tr, nb, tb, tr / tb);

            System.out.println("\n=== UPSERT ===");

            String number = run + "UPSERT";

            long first = dao.saveOrUpdate(
                    account(number, a, "Иванов Иван", 500));

            long second = dao.saveOrUpdate(
                    account(number, b, "Петров Петр", 1500));

            if (first != second)
                throw new IllegalStateException("ID изменился");

            try (Connection c = DataSourceProvider.getConnection();
                 PreparedStatement p = c.prepareStatement(
                         "SELECT owner_id, balance FROM accounts " +
                         "WHERE id=?")) {

                p.setLong(1, first);

                try (ResultSet r = p.executeQuery()) {
                    if (!r.next()
                            || r.getLong(1) != b
                            || r.getBigDecimal(2).compareTo(
                                    BigDecimal.valueOf(1500)) != 0)

                        throw new IllegalStateException(
                                "UPSERT не подтвержден");
                }
            }

            System.out.println(
                    "Вставлен счет: id=" + first + ", баланс=500");

            System.out.println(
                    "Обновлен счет: id=" + second +
                    ", баланс=1500, новый владелец");

            System.out.println(
                    "\n=== Сравнение производительности " +
                    "(100 запросов) ===");

            double direct = PerformanceUtil.measure(100, false);
            double pooled = PerformanceUtil.measure(100, true);

            System.out.printf(
                    "Без пула: %.2f мс%n" +
                    "С пулом (HikariCP): %.2f мс%n" +
                    "Ускорение: %.2fx%n",
                    direct, pooled, direct / pooled);

            System.out.println(
                    "Лабораторная работа завершена успешно");

        } catch (SQLException e) {
            throw new IllegalStateException("Ошибка БД", e);

        } finally {
            DataSourceProvider.close();
        }
    }
}
```

### .gitignore

```text
target/
.idea/
*.iml
```

## Вывод программы

```text
[main] INFO com.zaxxer.hikari.HikariDataSource - HikariPool-1 - Starting...
[main] INFO com.zaxxer.hikari.pool.HikariPool - HikariPool-1 - Added connection org.postgresql.jdbc.PgConnection@5bcea91b
[main] INFO com.zaxxer.hikari.HikariDataSource - HikariPool-1 - Start completed.
=== Переназначение счетов ===
До: 2 / 1
Переназначено счетов: 2
После: 0 / 3

=== Проверка rollback при конфликте ===
Транзакция отменена: Конфликт номера: 00342fb4-dfc5-4deb-90f0-bac8e07a5f9f-D
После отката: 2 / 1

=== Сравнение вставки 6000 счетов ===
Построчная вставка: 6000 записей за 832,47 мс
Пакетная вставка: 6000 записей за 152,73 мс
Ускорение: 5,45x

=== UPSERT ===
Вставлен счет: id=24015, баланс=500
Обновлен счет: id=24015, баланс=1500, новый владелец

=== Сравнение производительности (100 запросов) ===
Без пула: 8253,65 мс
С пулом (HikariCP): 13,32 мс
Ускорение: 619,56x
Лабораторная работа завершена успешно
[main] INFO com.zaxxer.hikari.HikariDataSource - HikariPool-1 - Shutdown initiated...
[main] INFO com.zaxxer.hikari.HikariDataSource - HikariPool-1 - Shutdown completed.
```

## Анализ результатов

### Сравнение способов вставки

| Способ вставки | Количество записей | Время, мс |
|---|---:|---:|
| Построчная вставка | 6000 | 832,47 |
| Пакетная вставка | 6000 | 152,73 |

Ускорение пакетной вставки составило 5,45 раза. Это объясняется сокращением количества сетевых обращений к базе данных при использовании addBatch() и executeBatch().

Оба способа вставки выполнялись в рамках одной транзакции каждый.

### Сравнение производительности пула соединений

| Способ подключения | Количество запросов | Время, мс |
|---|---:|---:|
| Без пула | 100 | 8253,65 |
| С пулом HikariCP | 100 | 13,32 |

В проведённом эксперименте использование пула соединений обеспечило ускорение в 619,56 раза. Это связано с повторным использованием существующих соединений вместо создания нового физического соединения для каждого запроса.

Полученные значения характеризуют конкретный эксперимент и зависят от конфигурации компьютера, базы данных и характера выполняемых запросов.

### Проверка транзакций

При успешном переназначении два счёта первого владельца были переданы второму владельцу. Количество счетов изменилось с 2 и 1 до 0 и 3 соответственно.

При возникновении конфликта номеров счетов был выполнен rollback. Количество счетов каждого владельца осталось неизменным, что подтверждает корректность обработки конфликтов.

### Проверка UPSERT

Первоначально был создан счёт с идентификатором 24015 и балансом 500 рублей. При повторном сохранении баланс изменился до 1500 рублей, а владелец был переназначен. Идентификатор записи остался прежним.

## Ответы на контрольные вопросы

**1. Что такое транзакция и какие свойства ACID она обеспечивает?**

Транзакция — группа операций, выполняемых как единое целое. ACID включает атомарность, согласованность, изоляцию и долговечность.

**2. Как управлять транзакциями в JDBC?**

Отключить автоматическое подтверждение изменений методом setAutoCommit(false), использовать commit() для сохранения и rollback() для отмены изменений.

**3. Что произойдёт, если не вызвать commit или rollback?**

Транзакция останется незавершённой и может удерживать блокировки. При разрыве соединения PostgreSQL отменит незафиксированные изменения.

**4. Что такое точки сохранения (Savepoint) и когда они применяются?**

Точки сохранения позволяют выполнить частичный откат транзакции, не отменяя все предыдущие операции.

**5. В чём преимущество пакетной вставки перед построчной?**

Пакетная вставка сокращает количество сетевых обращений к базе данных и обычно повышает скорость обработки большого количества записей.

**6. Как работают методы addBatch() и executeBatch()?**

Метод addBatch() добавляет запрос с текущими параметрами в пакет, а executeBatch() выполняет накопленный пакет запросов.

**7. Что такое UPSERT и для чего он нужен?**

UPSERT — операция, которая вставляет новую запись или обновляет существующую при конфликте ключей.

**8. В чём отличие INSERT ... ON CONFLICT от отдельного SELECT + INSERT/UPDATE?**

ON CONFLICT выполняет вставку или обновление в рамках одного SQL-запроса, уменьшая вероятность конфликтов при конкурентном доступе.

**9. Что такое пул соединений и зачем он нужен?**

Пул соединений — набор повторно используемых подключений к базе данных, позволяющий уменьшить затраты времени на создание соединений.

**10. Как HikariCP повышает производительность?**

HikariCP предоставляет готовые соединения из пула вместо создания нового соединения для каждого запроса.

**11. Какие настройки пула соединений важны для производительности?**

MaximumPoolSize, MinimumIdle, ConnectionTimeout, IdleTimeout и MaxLifetime.

**12. В чём отличие соединения с пулом и без пула?**

Без пула создаётся новое физическое соединение, а при использовании пула приложение получает существующее соединение и возвращает его после использования.

**13. Как обрабатывать конфликты при переназначении данных?**

Необходимо проверять наличие конфликтующих записей внутри транзакции, обеспечивать защиту от конкурентных изменений и выполнять rollback при возникновении конфликта.

**14. Что такое уровень изоляции транзакций?**

Уровень изоляции определяет степень видимости изменений, выполняемых другими параллельными транзакциями.

**15. Какие проблемы могут возникнуть при параллельных транзакциях?**

Грязное чтение, неповторяемое чтение, фантомное чтение, потерянные обновления и взаимные блокировки.

**16. Как выполнить откат транзакции при ошибке?**

Необходимо перехватить исключение и вызвать метод connection.rollback().

**17. Как измерить производительность различных подходов к работе с БД?**

Измерить время выполнения одинакового объёма операций с помощью System.nanoTime() и сравнить полученные результаты.

## Вывод

В ходе лабораторной работы были изучены транзакции JDBC, пакетная обработка данных, UPSERT-операции и пул соединений HikariCP.

Реализовано переназначение счетов между владельцами с проверкой конфликтов и откатом транзакции при ошибке. Выполнена построчная и пакетная вставка 6000 записей, проведено сравнение их производительности.

Пакетная вставка оказалась быстрее построчной в 5,45 раза. Использование пула соединений HikariCP в проведённом эксперименте обеспечило ускорение выполнения запросов в 619,56 раза.

Все реализованные операции были успешно проверены в IntelliJ IDEA с использованием базы данных PostgreSQL.



<img width="1385" height="908" alt="{EFB24AD1-FF5C-4532-BDDB-120F8B8280EA}" src="https://github.com/user-attachments/assets/04ec1a00-bea8-42dd-bb84-796de30b02f2" />


