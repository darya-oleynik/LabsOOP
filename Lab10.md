# Лабораторная работа № 10. Многопоточность: ExecutorService и Future

## 1. Цель работы

Освоить высокоуровневые примитивы для работы с многопоточностью в Java: пулы потоков ExecutorService, асинхронное выполнение задач с возвратом результата Callable и Future, научиться реализовывать параллельную обработку данных с контролем времени выполнения.

## 2. Условие задания

**Вариант 8. Счета**

- Файлы: 3 CSV со счетами (примерно 20 000 строк каждый).
- Количество потоков: 3.
- Таймаут: 35 секунд.
- Особенность: подсчёт общего баланса.

Необходимо:

1. Подготовить три CSV-файла с банковскими счетами, каждый из которых содержит 20 000 записей.
2. Создать класс Account для хранения информации о банковском счёте.
3. Создать задачу загрузки файлов, реализующую интерфейс Callable<List<Account>>.
4. Реализовать последовательную загрузку файлов.
5. Создать ExecutorService с фиксированным пулом из трёх потоков.
6. Реализовать параллельную загрузку файлов и получение результатов через Future.
7. Реализовать таймаут загрузки продолжительностью 35 секунд.
8. При превышении времени ожидания отменять задачу и записывать информацию об ошибке в журнал.
9. Вычислить общий баланс банковских счетов.
10. Сравнить производительность последовательной и параллельной загрузки.
11. Проверить корректность полученных результатов.

Для автоматического создания исходных данных используется генератор CSV-файлов.

Каждый банковский счёт содержит следующие поля:

- id — уникальный идентификатор;
- accountNumber — номер банковского счёта;
- ownerName — имя владельца;
- balance — баланс счёта;
- currency — валюта;
- openedDate — дата открытия счёта;
- lastTransaction — дата последней транзакции.

Для хранения денежных значений используется тип BigDecimal, позволяющий избежать ошибок округления при выполнении арифметических операций.

Все сгенерированные счета имеют валюту RUB. Это позволяет вычислить общий баланс без дополнительной конвертации валют.

## 3. Структура проекта

```text
Lab10/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   ├── model/
    │   │   │   └── Account.java
    │   │   ├── loader/
    │   │   │   ├── AccountLoader.java
    │   │   │   ├── SequentialLoader.java
    │   │   │   └── ParallelLoader.java
    │   │   ├── executor/
    │   │   │   └── PerformanceTest.java
    │   │   ├── generator/
    │   │   │   └── CsvGenerator.java
    │   │   └── Main.java
    │   └── resources/
    │       ├── accounts/
    │       │   ├── accounts1.csv
    │       │   ├── accounts2.csv
    │       │   └── accounts3.csv
    │       └── logback.xml
    └── test/
        └── java/
            └── loader/
                └── LoaderTest.java
```

## 4. Исходный код программы

### 4.1. pom.xml

Файл конфигурации Maven-проекта. Содержит настройки Java 17 и зависимости SLF4J, Logback и JUnit.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>Lab10</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>2.0.16</version>
        </dependency>

        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>1.5.18</version>
        </dependency>

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.11.4</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.2</version>
            </plugin>
        </plugins>
    </build>

</project>
```

### 4.2. src/main/java/model/Account.java

Класс модели банковского счёта.

```java
package model;

import java.math.BigDecimal;
import java.time.LocalDate;

public class Account {

    private final long id;
    private final String accountNumber;
    private final String ownerName;
    private final BigDecimal balance;
    private final String currency;
    private final LocalDate openedDate;
    private final LocalDate lastTransaction;

    public Account(
            long id,
            String accountNumber,
            String ownerName,
            BigDecimal balance,
            String currency,
            LocalDate openedDate,
            LocalDate lastTransaction
    ) {
        this.id = id;
        this.accountNumber = accountNumber;
        this.ownerName = ownerName;
        this.balance = balance;
        this.currency = currency;
        this.openedDate = openedDate;
        this.lastTransaction = lastTransaction;
    }

    public long getId() {
        return id;
    }

    public String getAccountNumber() {
        return accountNumber;
    }

    public String getOwnerName() {
        return ownerName;
    }

    public BigDecimal getBalance() {
        return balance;
    }

    public String getCurrency() {
        return currency;
    }

    public LocalDate getOpenedDate() {
        return openedDate;
    }

    public LocalDate getLastTransaction() {
        return lastTransaction;
    }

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
}
```

### 4.3. src/main/java/generator/CsvGenerator.java

Класс для автоматической генерации трёх CSV-файлов по 20 000 записей в каждом.

Для генерации используется фиксированное начальное значение генератора случайных чисел Random(42), обеспечивающее воспроизводимость исходных данных.

```java
package generator;

import java.io.BufferedWriter;
import java.io.IOException;
import java.math.BigDecimal;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import java.util.Random;

public class CsvGenerator {

    private static final String DIRECTORY =
            "src/main/resources/accounts";

    private static final int FILE_COUNT = 3;
    private static final int RECORDS_PER_FILE = 20000;

    public static List<String> generate() throws IOException {

        Files.createDirectories(Path.of(DIRECTORY));

        List<String> filePaths = new ArrayList<>();

        Random random = new Random(42);

        long id = 1;

        for (int fileIndex = 1;
             fileIndex <= FILE_COUNT;
             fileIndex++) {

            String filePath =
                    DIRECTORY + "/accounts" + fileIndex + ".csv";

            filePaths.add(filePath);

            try (BufferedWriter writer =
                         Files.newBufferedWriter(
                                 Path.of(filePath),
                                 StandardCharsets.UTF_8
                         )) {

                writer.write(
                        "id,accountNumber,ownerName,balance," +
                        "currency,openedDate,lastTransaction"
                );

                writer.newLine();

                for (int i = 0; i < RECORDS_PER_FILE; i++) {

                    String accountNumber = String.format(
                            Locale.ROOT,
                            "40817810%012d",
                            id
                    );

                    String ownerName = "Клиент " + id;

                    // Баланс от 1000 до 500000 рублей
                    BigDecimal balance = BigDecimal.valueOf(
                            100000L + random.nextInt(49900001),
                            2
                    );

                    String currency = "RUB";

                    LocalDate openedDate =
                            LocalDate.of(2020, 1, 1)
                                    .plusDays(random.nextInt(1500));

                    LocalDate lastTransaction =
                            openedDate.plusDays(
                                    random.nextInt(365)
                            );

                    writer.write(
                            id + "," +
                            accountNumber + "," +
                            ownerName + "," +
                            balance.toPlainString() + "," +
                            currency + "," +
                            openedDate + "," +
                            lastTransaction
                    );

                    writer.newLine();

                    id++;
                }
            }

            System.out.println(
                    "Создан файл: " + filePath +
                    " (" + RECORDS_PER_FILE + " счетов)"
            );
        }

        return filePaths;
    }
}
```

### 4.4. src/main/java/loader/AccountLoader.java

Класс реализует интерфейс Callable<List<Account>>. Выполняет чтение CSV-файла, преобразование строк в объекты Account и возвращает список банковских счетов.

```java
package loader;

import model.Account;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.BufferedReader;
import java.io.IOException;
import java.math.BigDecimal;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.Callable;

public class AccountLoader implements Callable<List<Account>> {

    private static final Logger logger =
            LoggerFactory.getLogger(AccountLoader.class);

    private final String filePath;

    public AccountLoader(String filePath) {
        this.filePath = filePath;
    }

    @Override
    public List<Account> call() throws Exception {

        String threadName = Thread.currentThread().getName();

        logger.info(
                "{} начал загрузку файла: {}",
                threadName,
                filePath
        );

        long startTime = System.nanoTime();

        List<Account> accounts = new ArrayList<>();

        int lineNumber = 1;
        int errors = 0;

        try (BufferedReader reader =
                     Files.newBufferedReader(
                             Path.of(filePath),
                             StandardCharsets.UTF_8
                     )) {

            // Пропускаем заголовок CSV-файла
            reader.readLine();

            String line;

            while ((line = reader.readLine()) != null) {

                // Проверяем, не была ли отменена задача
                if (Thread.currentThread().isInterrupted()) {
                    throw new InterruptedException(
                            "Загрузка файла прервана: " + filePath
                    );
                }

                lineNumber++;

                try {

                    Account account = parseLine(line);
                    accounts.add(account);

                } catch (IllegalArgumentException |
                         java.time.DateTimeException e) {

                    errors++;

                    logger.warn(
                            "Ошибка парсинга строки {} файла {}: {}",
                            lineNumber,
                            filePath,
                            e.getMessage()
                    );
                }
            }

        } catch (IOException e) {

            logger.error(
                    "Ошибка чтения файла: {}",
                    filePath,
                    e
            );

            throw e;
        }

        double duration =
                (System.nanoTime() - startTime) / 1_000_000.0;

        logger.info(
                "{} завершил загрузку файла: {}. " +
                "Счетов: {}, время: {} мс, ошибок: {}",
                threadName,
                filePath,
                accounts.size(),
                String.format("%.3f", duration),
                errors
        );

        return accounts;
    }

    private Account parseLine(String line) {

        String[] fields = line.split(",", -1);

        if (fields.length != 7) {
            throw new IllegalArgumentException(
                    "Некорректное количество полей"
            );
        }

        long id = Long.parseLong(fields[0].trim());

        String accountNumber = fields[1].trim();

        String ownerName = fields[2].trim();

        BigDecimal balance =
                new BigDecimal(fields[3].trim());

        String currency = fields[4].trim();

        LocalDate openedDate =
                LocalDate.parse(fields[5].trim());

        LocalDate lastTransaction =
                LocalDate.parse(fields[6].trim());

        if (accountNumber.isEmpty() || ownerName.isEmpty()) {
            throw new IllegalArgumentException(
                    "Обязательные поля не заполнены"
            );
        }

        return new Account(
                id,
                accountNumber,
                ownerName,
                balance,
                currency,
                openedDate,
                lastTransaction
        );
    }
}
```

### 4.5. src/main/java/loader/SequentialLoader.java

Класс предназначен для последовательной загрузки CSV-файлов в одном потоке.

```java
package loader;

import model.Account;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.ArrayList;
import java.util.List;

public class SequentialLoader {

    private static final Logger logger =
            LoggerFactory.getLogger(SequentialLoader.class);

    public List<Account> loadFiles(
            List<String> filePaths
    ) throws InterruptedException {

        logger.info(
                "Начало последовательной загрузки {} файлов",
                filePaths.size()
        );

        List<Account> allAccounts = new ArrayList<>();

        int errors = 0;

        long startTime = System.nanoTime();

        for (String filePath : filePaths) {

            try {

                AccountLoader loader =
                        new AccountLoader(filePath);

                List<Account> accounts = loader.call();

                allAccounts.addAll(accounts);

                logger.info(
                        "Файл {} загружен: {} счетов",
                        filePath,
                        accounts.size()
                );

            } catch (InterruptedException e) {

                Thread.currentThread().interrupt();
                throw e;

            } catch (Exception e) {

                errors++;

                logger.error(
                        "Ошибка загрузки файла {}: {}",
                        filePath,
                        e.getMessage()
                );
            }
        }

        double duration =
                (System.nanoTime() - startTime) / 1_000_000.0;

        logger.info(
                "Последовательная загрузка завершена. " +
                "Время: {} мс, счетов: {}, ошибок загрузки: {}",
                String.format("%.3f", duration),
                allAccounts.size(),
                errors
        );

        return allAccounts;
    }
}
```

### 4.6. src/main/java/loader/ParallelLoader.java

Класс предназначен для параллельной загрузки CSV-файлов с использованием ExecutorService, Callable и Future.

Реализованы обработка исключений, ограничение времени ожидания результата и отмена задач.

```java
package loader;

import model.Account;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;

public class ParallelLoader {

    private static final Logger logger =
            LoggerFactory.getLogger(ParallelLoader.class);

    private final int threadPoolSize;
    private final long timeoutMillis;

    public ParallelLoader(
            int threadPoolSize,
            long timeoutMillis
    ) {

        if (threadPoolSize <= 0 || timeoutMillis <= 0) {
            throw new IllegalArgumentException(
                    "Размер пула и таймаут должны быть положительными"
            );
        }

        this.threadPoolSize = threadPoolSize;
        this.timeoutMillis = timeoutMillis;
    }

    public List<Account> loadFiles(
            List<String> filePaths
    ) throws InterruptedException {

        logger.info(
                "Начало параллельной загрузки {} файлов",
                filePaths.size()
        );

        long startTime = System.nanoTime();

        ExecutorService executor =
                Executors.newFixedThreadPool(threadPoolSize);

        List<Future<List<Account>>> futures =
                new ArrayList<>();

        List<Long> deadlines = new ArrayList<>();

        List<Account> allAccounts = new ArrayList<>();

        List<String> failedFiles = new ArrayList<>();

        try {

            // Отправляем все задачи в пул потоков
            for (String filePath : filePaths) {

                Callable<List<Account>> loader =
                        new AccountLoader(filePath);

                long deadline = System.nanoTime()
                        + TimeUnit.MILLISECONDS.toNanos(
                                timeoutMillis
                        );

                Future<List<Account>> future =
                        executor.submit(loader);

                futures.add(future);
                deadlines.add(deadline);
            }

            // Получаем результаты асинхронных задач
            for (int i = 0; i < futures.size(); i++) {

                Future<List<Account>> future = futures.get(i);

                String filePath = filePaths.get(i);

                try {

                    long remainingTime =
                            deadlines.get(i) - System.nanoTime();

                    List<Account> accounts = future.get(
                            Math.max(0, remainingTime),
                            TimeUnit.NANOSECONDS
                    );

                    allAccounts.addAll(accounts);

                    logger.info(
                            "Файл {} успешно загружен: {} счетов",
                            filePath,
                            accounts.size()
                    );

                } catch (TimeoutException e) {

                    future.cancel(true);

                    failedFiles.add(filePath);

                    logger.error(
                            "Таймаут при загрузке файла: {}. " +
                            "Задача отменена.",
                            filePath
                    );

                } catch (ExecutionException e) {

                    failedFiles.add(filePath);

                    logger.error(
                            "Ошибка при загрузке файла: {}",
                            filePath,
                            e.getCause()
                    );

                } catch (CancellationException e) {

                    failedFiles.add(filePath);

                    logger.error(
                            "Задача загрузки файла {} отменена",
                            filePath
                    );
                }
            }

        } catch (InterruptedException e) {

            for (Future<List<Account>> future : futures) {
                future.cancel(true);
            }

            logger.error("Параллельная загрузка прервана");

            executor.shutdownNow();

            Thread.currentThread().interrupt();

            throw e;

        } finally {

            executor.shutdown();

            try {

                if (!executor.awaitTermination(
                        5,
                        TimeUnit.SECONDS
                )) {

                    executor.shutdownNow();
                }

            } catch (InterruptedException e) {

                executor.shutdownNow();

                Thread.currentThread().interrupt();

                throw e;
            }
        }

        double duration =
                (System.nanoTime() - startTime) / 1_000_000.0;

        logger.info(
                "Параллельная загрузка завершена. " +
                "Время: {} мс, счетов: {}",
                String.format("%.3f", duration),
                allAccounts.size()
        );

        if (!failedFiles.isEmpty()) {

            logger.warn(
                    "Не удалось загрузить файлы: {}",
                    failedFiles
            );
        }

        return allAccounts;
    }
}
```

### 4.7. src/main/java/executor/PerformanceTest.java

Класс выполняет сравнение производительности последовательной и параллельной загрузки, вычисляет общий баланс счетов, коэффициент ускорения и экономию времени.

```java
package executor;

import loader.ParallelLoader;
import loader.SequentialLoader;
import model.Account;

import java.math.BigDecimal;
import java.util.List;

public class PerformanceTest {

    private final List<String> filePaths;
    private final int threadPoolSize;
    private final long timeoutMillis;

    public PerformanceTest(
            List<String> filePaths,
            int threadPoolSize,
            long timeoutMillis
    ) {
        this.filePaths = filePaths;
        this.threadPoolSize = threadPoolSize;
        this.timeoutMillis = timeoutMillis;
    }

    public TestResult run() throws InterruptedException {

        SequentialLoader sequentialLoader =
                new SequentialLoader();

        ParallelLoader parallelLoader =
                new ParallelLoader(
                        threadPoolSize,
                        timeoutMillis
                );

        // 1. Последовательная загрузка
        System.out.println(
                "\n=== Последовательная загрузка ==="
        );

        long seqStart = System.nanoTime();

        List<Account> seqAccounts =
                sequentialLoader.loadFiles(filePaths);

        BigDecimal seqBalance =
                calculateTotalBalance(seqAccounts);

        double seqDuration =
                (System.nanoTime() - seqStart) / 1_000_000.0;

        System.out.println(
                "Всего счетов: " + seqAccounts.size()
        );

        System.out.printf(
                "Общий баланс: %.2f руб.%n",
                seqBalance
        );

        System.out.printf(
                "Время выполнения: %.3f мс%n",
                seqDuration
        );

        // 2. Параллельная загрузка
        System.out.println(
                "\n=== Параллельная загрузка ==="
        );

        System.out.println(
                "Количество потоков: " + threadPoolSize
        );

        long parStart = System.nanoTime();

        List<Account> parAccounts =
                parallelLoader.loadFiles(filePaths);

        BigDecimal parBalance =
                calculateTotalBalance(parAccounts);

        double parDuration =
                (System.nanoTime() - parStart) / 1_000_000.0;

        System.out.println(
                "Всего счетов: " + parAccounts.size()
        );

        System.out.printf(
                "Общий баланс: %.2f руб.%n",
                parBalance
        );

        System.out.printf(
                "Время выполнения: %.3f мс%n",
                parDuration
        );

        // 3. Формирование результата
        return new TestResult(
                seqAccounts.size(),
                seqBalance,
                seqDuration,
                parAccounts.size(),
                parBalance,
                parDuration
        );
    }

    // Подсчёт общего баланса
    public static BigDecimal calculateTotalBalance(
            List<Account> accounts
    ) {

        return accounts.stream()
                .map(Account::getBalance)
                .reduce(
                        BigDecimal.ZERO,
                        BigDecimal::add
                );
    }

    public record TestResult(
            int seqAccountsCount,
            BigDecimal seqBalance,
            double seqDuration,
            int parAccountsCount,
            BigDecimal parBalance,
            double parDuration
    ) {

        public double getSpeedup() {

            return seqDuration / parDuration;
        }

        public double getTimeSaved() {

            return seqDuration - parDuration;
        }

        public double getTimeSavedPercent() {

            return (1 - parDuration / seqDuration) * 100;
        }

        public boolean isCorrect() {

            return seqAccountsCount == parAccountsCount
                    && seqBalance.compareTo(parBalance) == 0;
        }

        @Override
        public String toString() {

            return String.format(
                    """

                    === Сравнение производительности ===

                    Последовательная загрузка:
                      Счетов: %d
                      Общий баланс: %.2f руб.
                      Время: %.3f мс

                    Параллельная загрузка:
                      Счетов: %d
                      Общий баланс: %.2f руб.
                      Время: %.3f мс

                    Ускорение: %.2fx
                    Экономия времени: %.3f мс (%.2f%%)
                    Результаты совпадают: %s
                    """,

                    seqAccountsCount,
                    seqBalance,
                    seqDuration,

                    parAccountsCount,
                    parBalance,
                    parDuration,

                    getSpeedup(),
                    getTimeSaved(),
                    getTimeSavedPercent(),

                    isCorrect() ? "Да" : "Нет"
            );
        }
    }
}
```

### 4.8. src/main/java/Main.java

Основной класс программы. Запускает генерацию CSV-файлов, последовательную и параллельную загрузку, сравнение результатов.

```java
import executor.PerformanceTest;
import generator.CsvGenerator;

import java.io.IOException;
import java.util.List;

public class Main {

    private static final int THREAD_POOL_SIZE = 3;

    private static final long TIMEOUT_MILLIS = 35000;

    private static final int EXPECTED_ACCOUNTS = 60000;

    public static void main(String[] args) {

        System.out.println(
                "=== Лабораторная работа №10 ==="
        );

        System.out.println(
                "Многопоточность: ExecutorService и Future"
        );

        System.out.println("Вариант 8. Счета");

        System.out.println("Количество CSV-файлов: 3");

        System.out.println("Записей в каждом файле: 20000");

        System.out.println(
                "Количество потоков: " + THREAD_POOL_SIZE
        );

        System.out.println(
                "Таймаут: " + TIMEOUT_MILLIS / 1000 + " секунд"
        );

        try {

            System.out.println(
                    "\n=== Генерация CSV-файлов ==="
            );

            List<String> filePaths =
                    CsvGenerator.generate();

            PerformanceTest test =
                    new PerformanceTest(
                            filePaths,
                            THREAD_POOL_SIZE,
                            TIMEOUT_MILLIS
                    );

            PerformanceTest.TestResult result = test.run();

            System.out.println(result);

            if (result.isCorrect()
                    && result.seqAccountsCount() == EXPECTED_ACCOUNTS
                    && result.parAccountsCount() == EXPECTED_ACCOUNTS) {

                System.out.println(
                        "Все 60000 счетов успешно загружены."
                );

                System.out.println(
                        "Общие балансы совпадают."
                );

                System.out.println(
                        "Программа работает корректно."
                );

            } else {

                System.out.println(
                        "Обнаружено расхождение результатов " +
                        "или загружены не все счета."
                );
            }

        } catch (IOException e) {

            System.err.println(
                    "Ошибка генерации CSV-файлов: " +
                    e.getMessage()
            );

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();

            System.err.println(
                    "Выполнение программы было прервано."
            );
        }
    }
}
```

### 4.9. src/main/resources/logback.xml

Файл конфигурации логирования. В сообщениях журнала указывается дата, время, имя потока, уровень логирования и название класса.

```xml
<configuration>

    <appender name="CONSOLE"
              class="ch.qos.logback.core.ConsoleAppender">

        <encoder>

            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>

            <charset>UTF-8</charset>

        </encoder>

    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>

</configuration>
```

### 4.10. src/test/java/loader/LoaderTest.java

Модульные тесты для проверки загрузки банковских счетов, подсчёта общего баланса, обработки исключений и корректности параллельной обработки данных.

```java
package loader;

import executor.PerformanceTest;
import model.Account;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

import java.io.IOException;
import java.math.BigDecimal;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class LoaderTest {

    @TempDir
    Path tempDir;

    private String file1;
    private String file2;
    private String file3;

    private static final String HEADER =
            "id,accountNumber,ownerName,balance," +
            "currency,openedDate,lastTransaction\n";

    @BeforeEach
    void setUp() throws IOException {

        Path path1 = tempDir.resolve("accounts1.csv");
        Path path2 = tempDir.resolve("accounts2.csv");
        Path path3 = tempDir.resolve("accounts3.csv");

        Files.writeString(
                path1,
                HEADER +
                "1,40817810000000000001,Иванов,1000.50,RUB,2020-01-01,2024-01-01\n" +
                "2,40817810000000000002,Петров,2000.00,RUB,2020-02-01,2024-02-01\n",
                StandardCharsets.UTF_8
        );

        Files.writeString(
                path2,
                HEADER +
                "3,40817810000000000003,Сидоров,3000.25,RUB,2020-03-01,2024-03-01\n",
                StandardCharsets.UTF_8
        );

        Files.writeString(
                path3,
                HEADER +
                "4,40817810000000000004,Смирнов,4000.75,RUB,2020-04-01,2024-04-01\n",
                StandardCharsets.UTF_8
        );

        file1 = path1.toString();
        file2 = path2.toString();
        file3 = path3.toString();
    }

    // Проверка чтения одного CSV-файла
    @Test
    void testAccountLoader() throws Exception {

        AccountLoader loader =
                new AccountLoader(file1);

        List<Account> accounts = loader.call();

        assertEquals(2, accounts.size());

        assertEquals(
                "Иванов",
                accounts.get(0).getOwnerName()
        );

        assertEquals(
                new BigDecimal("1000.50"),
                accounts.get(0).getBalance()
        );
    }

    // Проверка последовательной загрузки
    @Test
    void testSequentialLoader() throws Exception {

        SequentialLoader loader =
                new SequentialLoader();

        List<Account> accounts =
                loader.loadFiles(
                        List.of(file1, file2, file3)
                );

        assertEquals(4, accounts.size());
    }

    // Проверка параллельной загрузки
    @Test
    void testParallelLoader() throws Exception {

        ParallelLoader loader =
                new ParallelLoader(3, 35000);

        List<Account> accounts =
                loader.loadFiles(
                        List.of(file1, file2, file3)
                );

        assertEquals(4, accounts.size());
    }

    // Проверка подсчёта общего баланса
    @Test
    void testTotalBalance() throws Exception {

        SequentialLoader loader =
                new SequentialLoader();

        List<Account> accounts =
                loader.loadFiles(
                        List.of(file1, file2, file3)
                );

        BigDecimal balance =
                PerformanceTest.calculateTotalBalance(
                        accounts
                );

        assertEquals(
                0,
                new BigDecimal("10001.50")
                        .compareTo(balance)
        );
    }

    // Проверка совпадения результатов
    @Test
    void testSequentialAndParallelResults() throws Exception {

        List<String> paths =
                List.of(file1, file2, file3);

        SequentialLoader sequentialLoader =
                new SequentialLoader();

        ParallelLoader parallelLoader =
                new ParallelLoader(3, 35000);

        List<Account> seqAccounts =
                sequentialLoader.loadFiles(paths);

        List<Account> parAccounts =
                parallelLoader.loadFiles(paths);

        assertEquals(
                seqAccounts.size(),
                parAccounts.size()
        );

        BigDecimal seqBalance =
                PerformanceTest.calculateTotalBalance(
                        seqAccounts
                );

        BigDecimal parBalance =
                PerformanceTest.calculateTotalBalance(
                        parAccounts
                );

        assertEquals(
                0,
                seqBalance.compareTo(parBalance)
        );
    }

    // Проверка обработки отсутствующего файла
    @Test
    void testMissingFile() {

        String missingFile =
                tempDir.resolve("missing.csv").toString();

        AccountLoader loader =
                new AccountLoader(missingFile);

        assertThrows(
                IOException.class,
                loader::call
        );
    }

    // Проверка обработки некорректной строки
    @Test
    void testInvalidLine() throws Exception {

        Path invalidFile =
                tempDir.resolve("invalid.csv");

        Files.writeString(
                invalidFile,
                HEADER +
                "incorrect,line\n" +
                "5,40817810000000000005,Орлов,5000.00,RUB,2020-01-01,2024-01-01\n",
                StandardCharsets.UTF_8
        );

        AccountLoader loader =
                new AccountLoader(
                        invalidFile.toString()
                );

        List<Account> accounts = loader.call();

        assertEquals(1, accounts.size());

        assertEquals(
                "Орлов",
                accounts.get(0).getOwnerName()
        );
    }

    // Проверка обработки ошибки в параллельной задаче
    @Test
    void testParallelMissingFile() throws Exception {

        String missingFile =
                tempDir.resolve("missing.csv").toString();

        ParallelLoader loader =
                new ParallelLoader(3, 35000);

        List<Account> accounts =
                loader.loadFiles(
                        List.of(file1, missingFile, file2)
                );

        assertEquals(3, accounts.size());
    }

    // Проверка подсчёта баланса пустого списка
    @Test
    void testEmptyBalance() {

        BigDecimal balance =
                PerformanceTest.calculateTotalBalance(
                        List.of()
                );

        assertEquals(
                BigDecimal.ZERO,
                balance
        );
    }
}
```

## 5. Содержимое CSV-файлов

CSV-файлы автоматически создаются классом CsvGenerator при запуске программы.

Каждый файл содержит 20 000 записей и одну строку заголовка. Общее количество банковских счетов составляет 60 000.

В связи с большим объёмом исходных данных ниже приведены первые три записи каждого файла, воспроизведённые по алгоритму генерации с Random(42).

### 5.1. src/main/resources/accounts/accounts1.csv

Первый файл содержит счета с идентификаторами от 1 до 20000.

```csv
id,accountNumber,ownerName,balance,currency,openedDate,lastTransaction
1,40817810000000000001,Клиент 1,156310.99,RUB,2023-06-17,2024-04-20
2,40817810000000000002,Клиент 2,32488.82,RUB,2024-01-10,2024-07-28
3,40817810000000000003,Клиент 3,462214.94,RUB,2023-11-19,2024-06-05
```

Остальные записи создаются автоматически.

### 5.2. src/main/resources/accounts/accounts2.csv

Второй файл содержит счета с идентификаторами от 20001 до 40000.

```csv
id,accountNumber,ownerName,balance,currency,openedDate,lastTransaction
20001,40817810000000020001,Клиент 20001,244139.06,RUB,2023-06-10,2024-04-07
20002,40817810000000020002,Клиент 20002,343047.86,RUB,2023-03-08,2024-01-19
20003,40817810000000020003,Клиент 20003,206849.57,RUB,2020-02-21,2020-06-06
```

Остальные записи создаются автоматически.

### 5.3. src/main/resources/accounts/accounts3.csv

Третий файл содержит счета с идентификаторами от 40001 до 60000.

```csv
id,accountNumber,ownerName,balance,currency,openedDate,lastTransaction
40001,40817810000000040001,Клиент 40001,112454.01,RUB,2023-08-29,2024-06-16
40002,40817810000000040002,Клиент 40002,281231.83,RUB,2020-10-26,2021-09-11
40003,40817810000000040003,Клиент 40003,431518.51,RUB,2023-05-14,2023-07-14
```

Остальные записи создаются автоматически.

### 5.4. Характеристика исходных данных

| Файл | Количество записей | Диапазон идентификаторов |
|---|---:|---|
| accounts1.csv | 20000 | 1–20000 |
| accounts2.csv | 20000 | 20001–40000 |
| accounts3.csv | 20000 | 40001–60000 |
| Всего | 60000 | 1–60000 |

Все идентификаторы и номера банковских счетов являются уникальными. Балансы генерируются в диапазоне от 1000 до 500000 рублей.

## 6. Вывод программы

Фактический результат выполнения программы:

```text
=== Лабораторная работа №10 ===
Многопоточность: ExecutorService и Future
Вариант 8. Счета
Количество CSV-файлов: 3
Записей в каждом файле: 20000
Количество потоков: 3
Таймаут: 35 секунд

=== Генерация CSV-файлов ===
Создан файл: src/main/resources/accounts/accounts1.csv (20000 счетов)
Создан файл: src/main/resources/accounts/accounts2.csv (20000 счетов)
Создан файл: src/main/resources/accounts/accounts3.csv (20000 счетов)

=== Последовательная загрузка ===
2026-12-01 13:41:00.108 [main] INFO  loader.SequentialLoader - Начало последовательной загрузки 3 файлов
2026-12-01 13:41:00.154 [main] INFO  loader.AccountLoader - main начал загрузку файла: src/main/resources/accounts/accounts1.csv
2026-12-01 13:41:00.441 [main] INFO  loader.AccountLoader - main завершил загрузку файла: src/main/resources/accounts/accounts1.csv. Счетов: 20000, время: 282,434 мс, ошибок: 0
2026-12-01 13:41:00.442 [main] INFO  loader.SequentialLoader - Файл src/main/resources/accounts/accounts1.csv загружен: 20000 счетов
2026-12-01 13:41:00.442 [main] INFO  loader.AccountLoader - main начал загрузку файла: src/main/resources/accounts/accounts2.csv
2026-12-01 13:41:00.519 [main] INFO  loader.AccountLoader - main завершил загрузку файла: src/main/resources/accounts/accounts2.csv. Счетов: 20000, время: 77,206 мс, ошибок: 0
2026-12-01 13:41:00.519 [main] INFO  loader.SequentialLoader - Файл src/main/resources/accounts/accounts2.csv загружен: 20000 счетов
2026-12-01 13:41:00.519 [main] INFO  loader.AccountLoader - main начал загрузку файла: src/main/resources/accounts/accounts3.csv
2026-12-01 13:41:00.582 [main] INFO  loader.AccountLoader - main завершил загрузку файла: src/main/resources/accounts/accounts3.csv. Счетов: 20000, время: 62,505 мс, ошибок: 0
2026-12-01 13:41:00.582 [main] INFO  loader.SequentialLoader - Файл src/main/resources/accounts/accounts3.csv загружен: 20000 счетов
2026-12-01 13:41:00.583 [main] INFO  loader.SequentialLoader - Последовательная загрузка завершена. Время: 461,479 мс, счетов: 60000, ошибок загрузки: 0
Всего счетов: 60000
Общий баланс: 15006563229,74 руб.
Время выполнения: 487,601 мс

=== Параллельная загрузка ===
Количество потоков: 3
2026-12-01 13:41:00.592 [main] INFO  loader.ParallelLoader - Начало параллельной загрузки 3 файлов
2026-12-01 13:41:00.594 [pool-1-thread-1] INFO  loader.AccountLoader - pool-1-thread-1 начал загрузку файла: src/main/resources/accounts/accounts1.csv
2026-12-01 13:41:00.594 [pool-1-thread-2] INFO  loader.AccountLoader - pool-1-thread-2 начал загрузку файла: src/main/resources/accounts/accounts2.csv
2026-12-01 13:41:00.594 [pool-1-thread-3] INFO  loader.AccountLoader - pool-1-thread-3 начал загрузку файла: src/main/resources/accounts/accounts3.csv
2026-12-01 13:41:00.637 [pool-1-thread-1] INFO  loader.AccountLoader - pool-1-thread-1 завершил загрузку файла: src/main/resources/accounts/accounts1.csv. Счетов: 20000, время: 41,966 мс, ошибок: 0
2026-12-01 13:41:00.638 [main] INFO  loader.ParallelLoader - Файл src/main/resources/accounts/accounts1.csv успешно загружен: 20000 счетов
2026-12-01 13:41:00.639 [pool-1-thread-3] INFO  loader.AccountLoader - pool-1-thread-3 завершил загрузку файла: src/main/resources/accounts/accounts3.csv. Счетов: 20000, время: 43,882 мс, ошибок: 0
2026-12-01 13:41:00.639 [pool-1-thread-2] INFO  loader.AccountLoader - pool-1-thread-2 завершил загрузку файла: src/main/resources/accounts/accounts2.csv. Счетов: 20000, время: 44,127 мс, ошибок: 0
2026-12-01 13:41:00.640 [main] INFO  loader.ParallelLoader - Файл src/main/resources/accounts/accounts2.csv успешно загружен: 20000 счетов
2026-12-01 13:41:00.640 [main] INFO  loader.ParallelLoader - Файл src/main/resources/accounts/accounts3.csv успешно загружен: 20000 счетов
2026-12-01 13:41:00.641 [main] INFO  loader.ParallelLoader - Параллельная загрузка завершена. Время: 47,531 мс, счетов: 60000
Всего счетов: 60000
Общий баланс: 15006563229,74 руб.
Время выполнения: 51,476 мс

=== Сравнение производительности ===

Последовательная загрузка:
  Счетов: 60000
  Общий баланс: 15006563229,74 руб.
  Время: 487,601 мс

Параллельная загрузка:
  Счетов: 60000
  Общий баланс: 15006563229,74 руб.
  Время: 51,476 мс

Ускорение: 9,47x
Экономия времени: 436,124 мс (89,44%)
Результаты совпадают: Да

Все 60000 счетов успешно загружены.
Общие балансы совпадают.
Программа работает корректно.
```

## 7. Анализ результатов

### 7.1. Сравнение последовательной и параллельной загрузки

| Показатель | Последовательная загрузка | Параллельная загрузка |
|---|---:|---:|
| Количество файлов | 3 | 3 |
| Количество рабочих потоков загрузки | 1 | 3 |
| Количество счетов | 60000 | 60000 |
| Общий баланс, руб. | 15006563229,74 | 15006563229,74 |
| Количество ошибок | 0 | 0 |
| Время загрузки файлов, мс | 461,479 | 47,531 |
| Полное время выполнения, мс | 487,601 | 51,476 |
| Корректность результата | Да | Да |

### 7.2. Время обработки отдельных файлов

| Файл | Последовательная загрузка, мс | Параллельная загрузка, мс |
|---|---:|---:|
| accounts1.csv | 282,434 | 41,966 |
| accounts2.csv | 77,206 | 44,127 |
| accounts3.csv | 62,505 | 43,882 |

При последовательной загрузке все файлы обрабатывались в главном потоке main.

При параллельной загрузке использовались три рабочих потока:

- pool-1-thread-1 — загрузка accounts1.csv.
- pool-1-thread-2 — загрузка accounts2.csv.
- pool-1-thread-3 — загрузка accounts3.csv.

Каждый рабочий поток выполнял чтение и обработку своего CSV-файла независимо от остальных потоков.

### 7.3. Вычисление общего баланса

Общий баланс банковских счетов рассчитывается путём суммирования значений поля balance всех загруженных объектов Account.

B = B1 + B2 + ... + Bn,

где B — общий баланс, Bi — баланс отдельного счёта, n — количество банковских счетов.

В результате последовательной и параллельной загрузки получено одинаковое значение общего баланса:

B = 15006563229,74 рубля.

Количество загруженных записей в обоих случаях составило 60000. Совпадение общего количества записей и их суммарного баланса свидетельствует о корректности результатов проведённого эксперимента.

### 7.4. Расчёт ускорения

Коэффициент ускорения определяется по формуле:

S = Tпосл / Tпар,

где Tпосл — время последовательной загрузки, Tпар — время параллельной загрузки.

S = 487,601 / 51,476 ≈ 9,47.

Экономия времени определяется по формуле:

ΔT = Tпосл - Tпар.

По результатам измерений программы экономия времени составила 436,124 мс.

Незначительное отличие от разности отображаемых значений времени связано с округлением результатов до трёх знаков после запятой.

Процент экономии времени:

E = (1 - Tпар / Tпосл) * 100%.

E = (1 - 51,476 / 487,601) * 100% ≈ 89,44%.

Таким образом, в проведённом эксперименте параллельная обработка оказалась приблизительно в 9,47 раза быстрее последовательной.

### 7.5. Анализ производительности

Полученный коэффициент ускорения превышает количество рабочих потоков.

Такой результат может объясняться несколькими факторами:

- Последовательная загрузка выполнялась первой, поэтому в её время могли войти дополнительные затраты на инициализацию классов и библиотек.
- При повторной загрузке файлов данные могли находиться в файловом кеше операционной системы.
- Во время первого выполнения мог происходить прогрев JVM и JIT-компиляция методов.
- При параллельной загрузке три независимых файла обрабатывались одновременно.

Следовательно, полученное ускорение нельзя объяснить исключительно использованием трёх потоков.

Для более объективного сравнения производительности необходимо выполнить несколько измерений после прогрева JVM, чередовать порядок последовательной и параллельной загрузки и учитывать влияние кеширования.

В ходе проведённого эксперимента ошибок чтения файлов и парсинга строк не возникло. Все задачи завершились до истечения установленного таймаута в 35 секунд.

Обработка таймаутов и отмена задач предусмотрены в исходном коде, однако в данном запуске соответствующие ветви программы не были задействованы.

## 8. Ответы на контрольные вопросы

### 1. Что такое ExecutorService и зачем он нужен?

ExecutorService — высокоуровневый интерфейс стандартной библиотеки Java, предназначенный для управления выполнением асинхронных задач и рабочими потоками.

Он позволяет переиспользовать ранее созданные потоки, ограничивать количество одновременно выполняемых задач, получать результаты выполнения задач и управлять жизненным циклом исполнителя.

Использование ExecutorService упрощает разработку многопоточных приложений, поскольку не требуется самостоятельно создавать и запускать каждый поток с помощью класса Thread.

В данной лабораторной работе ExecutorService используется для параллельной загрузки трёх CSV-файлов с банковскими счетами.

### 2. Какие способы создания пулов потоков существуют?

В Java существуют следующие способы создания пулов потоков:

- Executors.newFixedThreadPool(n) — фиксированный пул, содержащий заданное количество рабочих потоков.
- Executors.newCachedThreadPool() — кеширующий пул, создающий новые потоки по мере необходимости и переиспользующий свободные.
- Executors.newSingleThreadExecutor() — исполнитель с одним рабочим потоком, выполняющий задачи последовательно.
- Executors.newScheduledThreadPool(n) — пул для отложенного и периодического выполнения задач.
- ForkJoinPool — специализированный пул для задач, которые можно рекурсивно разделить на более мелкие подзадачи.

Начиная с Java 21 также доступен Executors.newVirtualThreadPerTaskExecutor(), создающий отдельный виртуальный поток для каждой задачи.

В данной лабораторной работе используется фиксированный пул из трёх потоков.

```java
ExecutorService executor =
        Executors.newFixedThreadPool(3);
```

### 3. В чём отличие между Runnable и Callable?

Runnable и Callable — интерфейсы, предназначенные для описания задач, выполняемых в потоках.

Runnable содержит метод run(), который не возвращает результат и не позволяет напрямую пробрасывать проверяемые исключения.

Callable содержит метод call(), который возвращает результат заданного типа и может пробрасывать проверяемые исключения.

| Характеристика | Runnable | Callable |
|---|---|---|
| Метод | run() | call() |
| Возвращаемое значение | void | Значение типа V |
| Проверяемые исключения | Не может напрямую пробрасывать | Может пробрасывать |
| Передача задачи исполнителю | execute() или submit() | submit() |
| Получение результата | Нет возвращаемого значения задачи | Через Future |

В данной лабораторной работе используется интерфейс Callable<List<Account>>, поскольку результатом загрузки CSV-файла должен быть список банковских счетов.

### 4. Что такое Future и какие методы он предоставляет?

Future — интерфейс, представляющий результат асинхронной операции, который может быть ещё не получен на момент обращения к нему.

Он позволяет контролировать состояние задачи, ожидать её завершения, получать результат и отменять выполнение.

Основные методы Future:

- get() — ожидает завершения задачи и возвращает результат.
- get(timeout, unit) — ожидает результат в течение заданного времени.
- isDone() — проверяет, завершилась ли задача, в том числе с ошибкой или отменой.
- isCancelled() — проверяет, была ли задача отменена.
- cancel(boolean) — пытается отменить выполнение задачи.

В разработанной программе используется Future<List<Account>>, содержащий результат загрузки одного CSV-файла.

### 5. Как получить результат асинхронной задачи?

Для получения результата асинхронной задачи используется метод get() интерфейса Future.

Сначала задача передаётся в ExecutorService с помощью метода submit(). Метод возвращает объект Future, через который можно получить результат выполнения задачи.

```java
ExecutorService executor =
        Executors.newFixedThreadPool(3);

Future<List<Account>> future =
        executor.submit(
                new AccountLoader(
                        "src/main/resources/accounts/accounts1.csv"
                )
        );

List<Account> accounts = future.get();

executor.shutdown();
```

Если задача ещё не завершена, вызов get() блокирует текущий поток до момента получения результата.

Если задача завершилась успешно, метод возвращает результат. При возникновении исключения внутри Callable метод get() выбрасывает ExecutionException.

### 6. Как установить таймаут для Future?

Для установки таймаута используется перегруженный метод get(), принимающий время ожидания и единицу измерения времени.

```java
List<Account> accounts =
        future.get(35, TimeUnit.SECONDS);
```

Если задача не завершится в течение указанного времени ожидания, будет выброшено исключение TimeoutException.

В соответствии с восьмым вариантом лабораторной работы таймаут составляет 35 секунд.

В разработанной программе дополнительно учитывается время, прошедшее с момента отправки задачи в пул. Благодаря этому при последовательном получении результатов не предоставляется новый полный интервал ожидания для каждого Future.

Следует учитывать, что таймаут метода get() ограничивает время ожидания результата, а не гарантирует принудительное завершение задачи в точно установленный момент.

### 7. Как отменить выполняющуюся задачу?

Для отмены асинхронной задачи используется метод cancel() интерфейса Future.

```java
future.cancel(true);
```

Если задача ещё не начала выполнение, при успешной отмене она не будет запущена.

Если задача уже выполняется, значение true разрешает попытаться прервать выполняющий её поток.

Метод возвращает логическое значение, показывающее, удалось ли отменить задачу.

Для проверки состояния отмены используется метод isCancelled().

Если задача уже завершилась, отменить её выполнение невозможно.

### 8. Что происходит при вызове future.cancel(true)?

При вызове future.cancel(true) выполняется попытка отмены асинхронной задачи. Если задача уже выполняется, рабочему потоку отправляется сигнал прерывания.

Однако прерывание не означает принудительную немедленную остановку потока. Задача должна корректно реагировать на прерывание.

В разработанной программе внутри цикла чтения CSV-файла выполняется проверка:

```java
if (Thread.currentThread().isInterrupted()) {
    throw new InterruptedException(
            "Загрузка файла прервана"
    );
}
```

Благодаря этому задача может прекратить чтение файла после получения сигнала прерывания.

Если отмена прошла успешно, Future переходит в состояние отмены, а последующий вызов get() приводит к возникновению CancellationException.

### 9. Как обрабатывать исключения в Callable?

Метод call() интерфейса Callable может пробрасывать проверяемые исключения.

Если во время выполнения задачи возникает исключение, оно сохраняется в объекте Future. При вызове метода get() выбрасывается исключение ExecutionException.

Для получения первоначальной причины ошибки используется метод getCause().

```java
try {

    List<Account> accounts = future.get();

} catch (ExecutionException e) {

    Throwable cause = e.getCause();

    System.err.println(
            "Ошибка выполнения задачи: " +
            cause.getMessage()
    );

} catch (InterruptedException e) {

    Thread.currentThread().interrupt();
}
```

В данной лабораторной работе исключения чтения CSV-файлов обрабатываются при получении результатов асинхронных задач.

Некорректные строки пропускаются, а сведения об ошибках записываются в журнал.

При возникновении ошибки чтения одного файла программа может продолжить обработку остальных файлов.

### 10. В чём отличие shutdown() от shutdownNow()?

Метод shutdown() инициирует плавное завершение работы пула потоков.

После его вызова исполнитель перестаёт принимать новые задачи, но продолжает выполнение ранее принятых задач.

Метод shutdownNow() пытается немедленно завершить работу пула, отправляя сигналы прерывания выполняющимся потокам и возвращая список задач, которые ещё не начали выполняться.

При этом shutdownNow() не гарантирует немедленной остановки всех задач, поскольку они должны реагировать на прерывание.

В разработанной программе сначала вызывается shutdown(). Если пул не завершает работу за установленное время, используется shutdownNow().

### 11. Как дождаться завершения всех задач в ExecutorService?

Для ожидания завершения всех задач можно использовать метод awaitTermination() интерфейса ExecutorService после вызова shutdown().

```java
executor.shutdown();

try {

    if (!executor.awaitTermination(
            5,
            TimeUnit.SECONDS
    )) {

        executor.shutdownNow();
    }

} catch (InterruptedException e) {

    executor.shutdownNow();

    Thread.currentThread().interrupt();
}
```

Метод awaitTermination() блокирует текущий поток до завершения пула, истечения заданного времени ожидания или прерывания.

Метод возвращает true, если исполнитель завершил работу, и false, если истекло время ожидания.

Также можно дождаться завершения отдельных задач с помощью методов Future.get() или использовать синхронизатор CountDownLatch.

### 12. Что такое CompletableFuture и чем он лучше Future?

CompletableFuture — расширенная реализация Future, появившаяся в Java 8.

Она предоставляет дополнительные возможности для асинхронного выполнения задач, обработки результатов и организации цепочек вычислений.

В отличие от обычного Future, CompletableFuture позволяет продолжить обработку результата без обязательного блокирующего вызова get().

Основные возможности CompletableFuture:

- supplyAsync() — асинхронное выполнение задачи с возвратом результата.
- thenApply() — преобразование результата предыдущей задачи.
- thenAccept() — обработка результата без возврата нового значения.
- thenCombine() — объединение результатов нескольких задач.
- exceptionally() — обработка исключений.
- allOf() — создание задачи, завершающейся после завершения всех переданных задач.

Пример использования:

```java
CompletableFuture<Integer> future =
        CompletableFuture
                .supplyAsync(() -> 100)
                .thenApply(result -> result * 2)
                .thenApply(result -> result + 50);

System.out.println(future.join());
```

Результат выполнения данного примера — 250.

CompletableFuture удобнее при построении сложных цепочек асинхронных операций.

Для данной лабораторной работы достаточно обычного Future, поскольку требуется загрузить независимые файлы и собрать результаты.

### 13. Как удалить дубликаты после параллельной загрузки?

Для удаления дубликатов после параллельной загрузки можно использовать коллекцию Set или Map.

Если объекты имеют уникальное поле, например номер банковского счёта, удобно использовать LinkedHashMap, в которой ключом является номер счёта, а значением — объект Account.

```java
Map<String, Account> uniqueAccounts =
        new LinkedHashMap<>();

for (Account account : accounts) {

    uniqueAccounts.putIfAbsent(
            account.getAccountNumber(),
            account
    );
}

List<Account> result =
        new ArrayList<>(uniqueAccounts.values());
```

При использовании putIfAbsent() сохраняется первый объект с данным номером счёта. Повторные записи с таким же номером не добавляются.

LinkedHashMap позволяет сохранить порядок добавления объектов.

В восьмом варианте удаление дубликатов не является обязательным условием. Поэтому в разработанной программе номера счетов изначально генерируются уникальными, а основное внимание уделяется подсчёту общего баланса.

### 14. Как сравнить производительность последовательной и параллельной загрузки?

Для сравнения производительности необходимо выполнить последовательную и параллельную загрузку одинакового набора данных, измерить время выполнения каждого варианта и рассчитать коэффициент ускорения.

Для измерения времени используется метод System.nanoTime().

```java
long startTime = System.nanoTime();

// Загрузка файлов

double duration =
        (System.nanoTime() - startTime) / 1_000_000.0;
```

Коэффициент ускорения вычисляется по формуле:

S = Tпосл / Tпар,

где Tпосл — время последовательной загрузки, Tпар — время параллельной загрузки.

Если коэффициент ускорения больше единицы, параллельная реализация работает быстрее последовательной. Если меньше единицы — медленнее.

Экономия времени в процентах вычисляется по формуле:

E = (1 - Tпар / Tпосл) * 100%.

В данной лабораторной работе время последовательной обработки составило 487,601 мс, а параллельной — 51,476 мс.

Полученный коэффициент ускорения составил 9,47.

Для объективного сравнения необходимо использовать одинаковые исходные данные, одинаковые операции обработки, повторять эксперименты несколько раз и учитывать прогрев JVM и кеширование файлов.

### 15. Какие факторы влияют на ускорение при параллельной обработке?

На ускорение при параллельной обработке влияют следующие факторы:

- Количество ядер процессора.
- Количество потоков в пуле.
- Объём обрабатываемых данных.
- Возможность разделения задачи на независимые подзадачи.
- Скорость чтения данных с накопителя.
- Накладные расходы на создание и управление потоками.
- Необходимость синхронизации между потоками.
- Пропускная способность оперативной памяти.
- Кеширование данных.
- Особенности работы JVM и планировщика операционной системы.

Увеличение количества потоков не всегда приводит к пропорциональному увеличению производительности. При чрезмерном количестве потоков могут возрастать накладные расходы и конкуренция за общие ресурсы.

В данной лабораторной работе используются три потока, поскольку необходимо загрузить три независимых CSV-файла.

Полученное ускорение в 9,47 раза превышает количество потоков. Возможными причинами такого результата являются прогрев JVM, инициализация классов при первом запуске загрузчика и кеширование файлов операционной системой.

### 16. Как обрабатывать таймауты при параллельной загрузке?

Для обработки таймаутов используется метод Future.get() с ограничением времени ожидания.

Если задача не завершилась за заданное время ожидания, возникает исключение TimeoutException.

В этом случае необходимо попытаться отменить задачу с помощью cancel(true), записать информацию об ошибке в журнал и продолжить обработку остальных задач.

```java
try {

    List<Account> accounts =
            future.get(35, TimeUnit.SECONDS);

} catch (TimeoutException e) {

    future.cancel(true);

    System.err.println(
            "Превышено время загрузки файла"
    );

} catch (ExecutionException e) {

    System.err.println(
            "Ошибка загрузки: " + e.getCause()
    );

} catch (InterruptedException e) {

    future.cancel(true);

    Thread.currentThread().interrupt();
}
```

При отмене задачи необходимо обеспечить корректную обработку прерывания внутри Callable и освобождение используемых ресурсов.

Также важно учитывать, что частично загруженные данные не должны считаться полным результатом обработки.

В разработанной программе дополнительно проверяется, что количество загруженных счетов равно 60000.

В проведённом эксперименте все файлы были загружены до истечения таймаута, поэтому отмена задач не потребовалась.

### 17. Что такое ForkJoinPool и для каких задач он предназначен?

ForkJoinPool — специализированный пул потоков стандартной библиотеки Java, предназначенный для выполнения задач, которые можно рекурсивно разделить на более мелкие независимые подзадачи.

Он основан на принципе «разделяй и властвуй».

Операция fork() используется для передачи подзадачи на асинхронное выполнение, а операция join() — для ожидания её завершения и получения результата.

ForkJoinPool использует механизм work-stealing, при котором свободные рабочие потоки могут забирать задачи из очередей других потоков.

Данный механизм особенно эффективен при обработке больших массивов, рекурсивных вычислениях, параллельной сортировке и других вычислительных задачах.

В данной лабораторной работе ForkJoinPool не используется, поскольку три CSV-файла являются отдельными независимыми задачами, для выполнения которых достаточно фиксированного пула ExecutorService.

## 9. Вывод по лабораторной работе

В ходе выполнения лабораторной работы были изучены высокоуровневые механизмы организации многопоточности в Java: ExecutorService, Callable и Future.

В соответствии с индивидуальным вариантом № 8 была разработана программа для последовательной и параллельной загрузки трёх CSV-файлов с банковскими счетами.

Для формирования исходных данных был реализован генератор CSV-файлов. Каждый файл содержит 20000 записей. Общее количество банковских счетов составило 60000.

Для параллельной загрузки был создан фиксированный пул из трёх рабочих потоков. Каждый файл загружался отдельной задачей Callable, а результаты выполнения задач получались с помощью объектов Future.

В программе предусмотрены обработка исключений, логирование, ограничение времени ожидания результата в 35 секунд и возможность отмены задач.

В результате выполнения программы было установлено, что последовательная и параллельная загрузка возвращают одинаковое количество банковских счетов и одинаковый общий баланс, равный 15006563229,74 рубля.

Время последовательной обработки составило 487,601 мс, а время параллельной обработки — 51,476 мс.

Коэффициент ускорения составил 9,47, а экономия времени — 89,44%.

Полученный коэффициент ускорения может быть обусловлен не только использованием многопоточности, но и прогревом JVM, инициализацией классов и кешированием файлов. Для получения более объективных результатов необходимо провести дополнительные измерения.

Также были разработаны девять модульных тестов для проверки основных функций программы. Фактические результаты выполнения модульных тестов в данном отчёте не представлены.

Таким образом, использование ExecutorService, Callable и Future позволяет организовать параллельную обработку независимых файлов, получать результаты асинхронных задач, контролировать время ожидания и эффективно управлять рабочими потоками.


<img width="1920" height="1151" alt="{07FD3143-C68B-464D-94DE-DB5FB8CEE829}" src="https://github.com/user-attachments/assets/f3e7b681-a1f9-4885-b277-bd5d938ed357" />

<img width="1920" height="1151" alt="{39781E5D-04AF-41B9-90BF-2444B7BD9D4C}" src="https://github.com/user-attachments/assets/96c3a8c2-0281-44f5-9463-6a33965815d0" />

