# Лабораторная работа №11. JDBC: подключение к БД и CRUD

## Условие

**Вариант 8. Счета (Account).**

Цель работы — освоить подключение к реляционной базе данных PostgreSQL через JDBC, выполнение CRUD-операций, пакетную вставку и применение паттерна DAO.

Создать таблицу `accounts` со следующими полями:

- id — идентификатор счёта;
- account_number — номер счёта;
- owner_name — имя владельца;
- balance — баланс;
- currency — валюта;
- opened_date — дата открытия счёта.

Реализовать DAO-интерфейс со следующими методами:

- save — сохранение счёта;
- findById — поиск счёта по идентификатору;
- findAll — получение всех счетов;
- findByOwner — поиск счетов по владельцу;
- updateBalance — обновление баланса;
- deleteById — удаление счёта по идентификатору;
- batchInsert — пакетная вставка счетов.

Использовать PreparedStatement для защиты от SQL-инъекций и try-with-resources для автоматического закрытия ресурсов.

В методе main() создать 10 счетов, сохранить их в базе данных, выполнить поиск по ID и владельцу, обновить баланс, удалить один счёт, вывести оставшиеся записи и выполнить пакетную вставку 1000 счетов.

Среда разработки: IntelliJ IDEA, Java 17, Maven, PostgreSQL, pgAdmin 4.

## Коды файлов

### pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
 <modelVersion>4.0.0</modelVersion><groupId>ru.lab</groupId><artifactId>lab11-account</artifactId><version>1.0</version>
 <properties><maven.compiler.release>17</maven.compiler.release><project.build.sourceEncoding>UTF-8</project.build.sourceEncoding></properties>
 <dependencies><dependency><groupId>org.postgresql</groupId><artifactId>postgresql</artifactId><version>42.7.1</version></dependency></dependencies>
 <build><plugins><plugin><groupId>org.apache.maven.plugins</groupId><artifactId>maven-compiler-plugin</artifactId><version>3.11.0</version></plugin></plugins></build>
</project>
```

### src/main/resources/application.properties

```properties
db.url=jdbc:postgresql://localhost:5432/lab11
db.user=postgres
db.password=pass
db.driver=org.postgresql.Driver
```

### src/main/java/config/DatabaseConfig.java

```java
package config;
import java.io.*;
import java.sql.*;
import java.util.Properties;

public final class DatabaseConfig {
    private static final Properties properties = new Properties();
    static {
        try (InputStream input = DatabaseConfig.class.getClassLoader()
                .getResourceAsStream("application.properties")) {
            if (input == null) throw new IOException("application.properties не найден");
            properties.load(input);
        } catch (IOException e) {
            throw new IllegalStateException("Ошибка загрузки конфигурации", e);
        }
    }
    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(properties.getProperty("db.url"),
                properties.getProperty("db.user"), properties.getProperty("db.password"));
    }
}
```

### src/main/java/model/Account.java

```java
package model;
import java.math.BigDecimal;
import java.time.LocalDate;

public class Account {
    private long id;
    private final String accountNumber;
    private final String ownerName;
    private final BigDecimal balance;
    private final String currency;
    private final LocalDate openedDate;

    public Account(String accountNumber, String ownerName, BigDecimal balance,
                   String currency, LocalDate openedDate) {
        this.accountNumber = accountNumber;
        this.ownerName = ownerName;
        this.balance = balance;
        this.currency = currency;
        this.openedDate = openedDate;
    }
    public long getId() { return id; }
    public void setId(long id) { this.id = id; }
    public String getAccountNumber() { return accountNumber; }
    public String getOwnerName() { return ownerName; }
    public BigDecimal getBalance() { return balance; }
    public String getCurrency() { return currency; }
    public LocalDate getOpenedDate() { return openedDate; }
    @Override public String toString() {
        return String.format("Account{id=%d, number='%s', owner='%s', balance=%s %s, opened=%s}",
                id, accountNumber, ownerName, balance.toPlainString(), currency, openedDate);
    }
}
```

### src/main/java/dao/AccountDao.java

```java
package dao;
import model.Account;
import java.math.BigDecimal;
import java.sql.SQLException;
import java.util.*;

public interface AccountDao {
    Account save(Account account) throws SQLException;
    Optional<Account> findById(long id) throws SQLException;
    List<Account> findAll() throws SQLException;
    List<Account> findByOwner(String owner) throws SQLException;
    boolean updateBalance(long id, BigDecimal balance) throws SQLException;
    boolean deleteById(long id) throws SQLException;
    int batchInsert(List<Account> accounts) throws SQLException;
}
```

### src/main/java/dao/AccountDaoImpl.java

```java
package dao;
import config.DatabaseConfig;
import model.Account;
import java.math.BigDecimal;
import java.sql.*;
import java.util.*;

public class AccountDaoImpl implements AccountDao {
    private static final String INSERT = "INSERT INTO accounts " +
            "(account_number, owner_name, balance, currency, opened_date) VALUES (?, ?, ?, ?, ?)";

    private void bind(PreparedStatement ps, Account a) throws SQLException {
        ps.setString(1, a.getAccountNumber());
        ps.setString(2, a.getOwnerName());
        ps.setBigDecimal(3, a.getBalance());
        ps.setString(4, a.getCurrency());
        ps.setObject(5, a.getOpenedDate());
    }
    private Account map(ResultSet rs) throws SQLException {
        Account a = new Account(rs.getString("account_number"), rs.getString("owner_name"),
                rs.getBigDecimal("balance"), rs.getString("currency"),
                rs.getDate("opened_date").toLocalDate());
        a.setId(rs.getLong("id"));
        return a;
    }
    @Override public Account save(Account a) throws SQLException {
        try (Connection c = DatabaseConfig.getConnection();
             PreparedStatement ps = c.prepareStatement(INSERT, Statement.RETURN_GENERATED_KEYS)) {
            bind(ps, a);
            if (ps.executeUpdate() != 1) throw new SQLException("Счет не сохранен");
            try (ResultSet rs = ps.getGeneratedKeys()) {
                if (!rs.next()) throw new SQLException("ID не получен");
                a.setId(rs.getLong("id"));
            }
            return a;
        }
    }
    @Override public Optional<Account> findById(long id) throws SQLException {
        try (Connection c = DatabaseConfig.getConnection();
             PreparedStatement ps = c.prepareStatement("SELECT * FROM accounts WHERE id = ?")) {
            ps.setLong(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? Optional.of(map(rs)) : Optional.empty();
            }
        }
    }
    @Override public List<Account> findAll() throws SQLException {
        List<Account> result = new ArrayList<>();
        try (Connection c = DatabaseConfig.getConnection();
             Statement st = c.createStatement();
             ResultSet rs = st.executeQuery("SELECT * FROM accounts ORDER BY id")) {
            while (rs.next()) result.add(map(rs));
        }
        return result;
    }
    @Override public List<Account> findByOwner(String owner) throws SQLException {
        List<Account> result = new ArrayList<>();
        try (Connection c = DatabaseConfig.getConnection();
             PreparedStatement ps = c.prepareStatement("SELECT * FROM accounts WHERE owner_name ILIKE ? ORDER BY id")) {
            ps.setString(1, "%" + owner + "%");
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) result.add(map(rs));
            }
        }
        return result;
    }
    @Override public boolean updateBalance(long id, BigDecimal balance) throws SQLException {
        try (Connection c = DatabaseConfig.getConnection();
             PreparedStatement ps = c.prepareStatement("UPDATE accounts SET balance = ? WHERE id = ?")) {
            ps.setBigDecimal(1, balance);
            ps.setLong(2, id);
            return ps.executeUpdate() > 0;
        }
    }
    @Override public boolean deleteById(long id) throws SQLException {
        try (Connection c = DatabaseConfig.getConnection();
             PreparedStatement ps = c.prepareStatement("DELETE FROM accounts WHERE id = ?")) {
            ps.setLong(1, id);
            return ps.executeUpdate() > 0;
        }
    }
    @Override public int batchInsert(List<Account> accounts) throws SQLException {
        try (Connection c = DatabaseConfig.getConnection()) {
            c.setAutoCommit(false);
            try (PreparedStatement ps = c.prepareStatement(INSERT)) {
                for (Account a : accounts) {
                    bind(ps, a);
                    ps.addBatch();
                }
                int count = 0;
                for (int result : ps.executeBatch()) {
                    if (result == Statement.EXECUTE_FAILED) throw new SQLException("Ошибка batch insert");
                    count += result == Statement.SUCCESS_NO_INFO ? 1 : result;
                }
                c.commit();
                return count;
            } catch (SQLException e) {
                try { c.rollback(); } catch (SQLException rollbackError) { e.addSuppressed(rollbackError); }
                throw e;
            }
        }
    }
}
```

### src/main/java/init/DatabaseInitializer.java

```java
package init;
import config.DatabaseConfig;
import java.sql.*;

public final class DatabaseInitializer {
    public static void createTable() throws SQLException {
        String sql = """
            CREATE TABLE IF NOT EXISTS accounts (
                id BIGSERIAL PRIMARY KEY,
                account_number VARCHAR(40) UNIQUE NOT NULL,
                owner_name VARCHAR(255) NOT NULL,
                balance NUMERIC(18,2) NOT NULL,
                currency VARCHAR(3) NOT NULL,
                opened_date DATE NOT NULL
            )
            """;
        try (Connection conn = DatabaseConfig.getConnection();
             Statement stmt = conn.createStatement()) {
            stmt.execute(sql);
        }
    }
}
```

### src/main/java/Main.java

```java
import dao.*;
import init.DatabaseInitializer;
import model.Account;
import java.math.BigDecimal;
import java.sql.SQLException;
import java.time.LocalDate;
import java.util.*;

public class Main {
    public static void main(String[] args) {
        AccountDao dao = new AccountDaoImpl();
        // Уникальный префикс позволяет запускать программу повторно без удаления данных.
        String run = UUID.randomUUID().toString().substring(0, 12);
        try {
            System.out.println("=== Создание таблицы ===");
            DatabaseInitializer.createTable();
            System.out.println("Таблица accounts готова");
            int before = dao.findAll().size();
            System.out.println("\n=== Вставка 10 счетов ===");
            List<Account> accounts = new ArrayList<>();
            String[] owners = {"Иванов Иван", "Петров Петр", "Иванов Иван", "Сидорова Анна", "Смирнова Ольга",
                    "Кузнецов Алексей", "Попова Мария", "Волков Дмитрий", "Соколова Елена", "Лебедев Максим"};
            for (int i = 0; i < 10; i++) {
                Account a = new Account(run + "-" + (i + 1), owners[i],
                        BigDecimal.valueOf((i + 1) * 1000L), "RUB", LocalDate.of(2026, 1, i + 1));
                accounts.add(dao.save(a));
                System.out.println(a);
            }
            long id = accounts.get(0).getId();
            System.out.println("\n=== Поиск по ID ===");
            Account found = dao.findById(id).orElseThrow();
            System.out.println(found);
            System.out.println("\n=== Поиск по владельцу ===");
            List<Account> matches = dao.findByOwner("Иванов");
            System.out.println("Найдено: " + matches.size());
            matches.forEach(System.out::println);
            System.out.println("\n=== Обновление баланса ===");
            BigDecimal newBalance = new BigDecimal("15000.00");
            System.out.println("Обновлено: " + dao.updateBalance(id, newBalance));
            System.out.println(dao.findById(id).orElseThrow());
            System.out.println("\n=== Удаление по ID ===");
            long deletedId = accounts.get(1).getId();
            System.out.println("Удалено: " + dao.deleteById(deletedId));
            System.out.println("Счет отсутствует: " + dao.findById(deletedId).isEmpty());
            System.out.println("\n=== Все счета до пакетной вставки ===");
            List<Account> all = dao.findAll();
            System.out.println("Всего: " + all.size());
            all.forEach(System.out::println);
            System.out.println("\n=== Пакетная вставка 1000 счетов ===");
            List<Account> batch = new ArrayList<>();
            for (int i = 1; i <= 1000; i++) {
                batch.add(new Account(run + "-B-" + i, "Владелец " + i,
                        BigDecimal.valueOf(i * 100L), "RUB", LocalDate.of(2026, 2, 1)));
            }
            long start = System.nanoTime();
            int inserted = dao.batchInsert(batch);
            System.out.println("Вставлено: " + inserted);
            System.out.printf("Время: %.2f мс%n", (System.nanoTime() - start) / 1_000_000.0);
            int total = dao.findAll().size();
            System.out.println("Всего счетов: " + total);
            if (inserted != 1000 || total != before + 1009) throw new IllegalStateException("Неверное количество записей");
            System.out.println("Лабораторная работа завершена успешно");
        } catch (SQLException e) {
            System.err.println("Ошибка БД: " + e.getMessage());
            e.printStackTrace();
            System.exit(1);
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
=== Создание таблицы ===
Таблица accounts готова

=== Вставка 10 счетов ===
Account{id=1, number='245e4c42-c2b-1', owner='Иванов Иван', balance=1000 RUB, opened=2026-01-01}
Account{id=2, number='245e4c42-c2b-2', owner='Петров Петр', balance=2000 RUB, opened=2026-01-02}
Account{id=3, number='245e4c42-c2b-3', owner='Иванов Иван', balance=3000 RUB, opened=2026-01-03}
Account{id=4, number='245e4c42-c2b-4', owner='Сидорова Анна', balance=4000 RUB, opened=2026-01-04}
Account{id=5, number='245e4c42-c2b-5', owner='Смирнова Ольга', balance=5000 RUB, opened=2026-01-05}
Account{id=6, number='245e4c42-c2b-6', owner='Кузнецов Алексей', balance=6000 RUB, opened=2026-01-06}
Account{id=7, number='245e4c42-c2b-7', owner='Попова Мария', balance=7000 RUB, opened=2026-01-07}
Account{id=8, number='245e4c42-c2b-8', owner='Волков Дмитрий', balance=8000 RUB, opened=2026-01-08}
Account{id=9, number='245e4c42-c2b-9', owner='Соколова Елена', balance=9000 RUB, opened=2026-01-09}
Account{id=10, number='245e4c42-c2b-10', owner='Лебедев Максим', balance=10000 RUB, opened=2026-01-10}

=== Поиск по ID ===
Account{id=1, number='245e4c42-c2b-1', owner='Иванов Иван', balance=1000.00 RUB, opened=2026-01-01}

=== Поиск по владельцу ===
Найдено: 2
Account{id=1, number='245e4c42-c2b-1', owner='Иванов Иван', balance=1000.00 RUB, opened=2026-01-01}
Account{id=3, number='245e4c42-c2b-3', owner='Иванов Иван', balance=3000.00 RUB, opened=2026-01-03}

=== Обновление баланса ===
Обновлено: true
Account{id=1, number='245e4c42-c2b-1', owner='Иванов Иван', balance=15000.00 RUB, opened=2026-01-01}

=== Удаление по ID ===
Удалено: true
Счет отсутствует: true

=== Все счета до пакетной вставки ===
Всего: 9
Account{id=1, number='245e4c42-c2b-1', owner='Иванов Иван', balance=15000.00 RUB, opened=2026-01-01}
Account{id=3, number='245e4c42-c2b-3', owner='Иванов Иван', balance=3000.00 RUB, opened=2026-01-03}
Account{id=4, number='245e4c42-c2b-4', owner='Сидорова Анна', balance=4000.00 RUB, opened=2026-01-04}
Account{id=5, number='245e4c42-c2b-5', owner='Смирнова Ольга', balance=5000.00 RUB, opened=2026-01-05}
Account{id=6, number='245e4c42-c2b-6', owner='Кузнецов Алексей', balance=6000.00 RUB, opened=2026-01-06}
Account{id=7, number='245e4c42-c2b-7', owner='Попова Мария', balance=7000.00 RUB, opened=2026-01-07}
Account{id=8, number='245e4c42-c2b-8', owner='Волков Дмитрий', balance=8000.00 RUB, opened=2026-01-08}
Account{id=9, number='245e4c42-c2b-9', owner='Соколова Елена', balance=9000.00 RUB, opened=2026-01-09}
Account{id=10, number='245e4c42-c2b-10', owner='Лебедев Максим', balance=10000.00 RUB, opened=2026-01-10}

=== Пакетная вставка 1000 счетов ===
Вставлено: 1000
Время: 84,66 мс
Всего счетов: 1009
Лабораторная работа завершена успешно
```

## Ответы на контрольные вопросы

**1. Что такое JDBC и для чего он используется?**

JDBC — стандартный Java API для подключения к базам данных и выполнения SQL-запросов.

**2. Опишите архитектуру JDBC.**

Java-приложение обращается к JDBC API, DriverManager выбирает драйвер, а драйвер взаимодействует с базой данных.

**3. Какие основные компоненты JDBC вы знаете?**

DriverManager, Connection, Statement, PreparedStatement, CallableStatement, ResultSet и SQLException.

**4. Как подключиться к базе данных в Java?**

Использовать метод DriverManager.getConnection(), передав адрес базы данных, имя пользователя и пароль.

**5. В чём отличие Statement от PreparedStatement?**

Statement выполняет готовые SQL-запросы, а PreparedStatement позволяет передавать параметры отдельно от текста запроса.

**6. Почему PreparedStatement безопаснее Statement?**

Передаваемые параметры воспринимаются как данные, а не как исполняемый SQL-код.

**7. Что такое SQL-инъекция и как её предотвратить?**

SQL-инъекция — внедрение постороннего SQL-кода через входные данные. Для защиты используются параметризованные запросы.

**8. Как получить сгенерированный ключ при вставке?**

Передать Statement.RETURN_GENERATED_KEYS при создании PreparedStatement и вызвать метод getGeneratedKeys() после вставки.

**9. Что такое ResultSet и как его использовать?**

ResultSet содержит результаты SQL-запроса. Метод next() позволяет переходить между строками, а методы getString(), getLong() и другие — получать значения столбцов.

**10. Как обрабатывать исключения в JDBC?**

Использовать конструкцию try-catch для обработки SQLException или передавать исключение вызывающему методу.

**11. Что такое паттерн DAO и для чего он нужен?**

DAO — паттерн проектирования, который отделяет логику работы с базой данных от основной логики приложения.

**12. Как выполнить пакетную вставку (batch insert)?**

Добавить запросы в пакет с помощью addBatch(), а затем выполнить их методом executeBatch().

**13. Почему важно закрывать ресурсы в try-with-resources?**

Эта конструкция автоматически закрывает ресурсы даже при возникновении исключений и предотвращает их утечки.

**14. Какие типы ResultSet существуют?**

TYPE_FORWARD_ONLY — перемещение только вперёд, TYPE_SCROLL_INSENSITIVE — перемещение в обе стороны без отражения изменений данных, TYPE_SCROLL_SENSITIVE — перемещение в обе стороны с возможностью отражения изменений данных при поддержке драйвером.

**15. Как выполнить транзакцию в JDBC?**

Отключить автоматическое подтверждение изменений через setAutoCommit(false), выполнить запросы и вызвать commit() при успехе или rollback() при ошибке.

**16. Что такое Connection Pool и зачем он нужен?**

Connection Pool — пул повторно используемых соединений с базой данных, позволяющий сократить затраты времени на подключение.

**17. Как обрабатывать большие объёмы данных из ResultSet?**

Читать данные последовательно, использовать setFetchSize() и не загружать все записи в память одновременно. В PostgreSQL для курсорного чтения также необходимо отключить autocommit.



<img width="1010" height="759" alt="image" src="https://github.com/user-attachments/assets/5f2b4536-9961-4545-94ca-9054382ae15c" />
