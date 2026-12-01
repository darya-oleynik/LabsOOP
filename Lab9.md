# Лабораторная работа № 9. Многопоточность: Runnable, Thread, synchronized

## 1. Цель работы

Освоить создание и управление потоками в Java, изучить проблему гонки данных и способы её устранения с помощью synchronized и ReentrantLock, сравнить производительность реализаций.

## 2. Условие задания

**Вариант 8. Биржа**

- Класс: `StockExchange` (`price`, `volume`).
- Операция: покупка и продажа акций.
- Потоки: 8.
- Операций: 1000 каждый.
- Особенность: цена зависит от объёма.

Необходимо:

1. Создать класс StockExchange, содержащий общие данные о цене и объёме акций.
2. Создать класс TraderThread, реализующий интерфейс Runnable.
3. Реализовать работу биржи без синхронизации.
4. Запустить восемь потоков, выполняющих по 1000 операций.
5. Продемонстрировать возникновение гонки данных.
6. Реализовать синхронизацию с помощью synchronized.
7. Реализовать альтернативную синхронизацию с помощью ReentrantLock.
8. Сравнить корректность и производительность реализаций.

В качестве модели выбраны следующие параметры:

- Начальная цена акции — 100 рублей.
- Начальный объём — 100000 акций.
- Размер одной операции — от 1 до 10 акций.
- Коэффициент изменения цены — 0,001.

Данные параметры выбраны самостоятельно, поскольку они не определены в условии индивидуального задания.

При покупке объём акций уменьшается, а цена увеличивается. При продаже объём акций увеличивается, а цена уменьшается.

Формула изменения цены:

P = P0 + 0.001 * (V0 - V),

где P0 — начальная цена, V0 — начальный объём, V — текущий объём.

## 3. Структура проекта

```text
Lab9/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   ├── model/
    │   │   │   ├── StockExchange.java
    │   │   │   ├── SynchronizedStockExchange.java
    │   │   │   └── LockStockExchange.java
    │   │   ├── thread/
    │   │   │   └── TraderThread.java
    │   │   ├── executor/
    │   │   │   └── ExchangeSimulator.java
    │   │   └── Main.java
    │   └── resources/
    │       └── logback.xml
    └── test/
        └── java/
            └── model/
                └── StockExchangeTest.java
```

## 4. Исходный код программы

### 4.1. pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>org.example</groupId>
    <artifactId>Lab9</artifactId>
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

### 4.2. src/main/java/model/StockExchange.java

Реализация биржи без синхронизации.

```java
package model;

public class StockExchange {
    private double price;
    private int volume;
    private final double initialPrice;
    private final int initialVolume;
    private static final double PRICE_FACTOR = 0.001;

    public StockExchange(double initialPrice, int initialVolume) {
        this.initialPrice = initialPrice;
        this.initialVolume = initialVolume;
        this.price = initialPrice;
        this.volume = initialVolume;
    }

    public boolean buy(int amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Количество акций должно быть положительным");
        }
        if (volume >= amount) {
            volume -= amount;
            updatePrice();
            return true;
        }
        return false;
    }

    public boolean sell(int amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Количество акций должно быть положительным");
        }
        volume += amount;
        updatePrice();
        return true;
    }

    private void updatePrice() {
        price = initialPrice + PRICE_FACTOR * (initialVolume - volume);
    }

    public double getPrice() { return price; }
    public int getVolume() { return volume; }

    @Override
    public String toString() {
        return String.format("Цена акции: %.3f руб., объём: %d", getPrice(), getVolume());
    }
}
```

### 4.3. src/main/java/model/SynchronizedStockExchange.java

Реализация биржи с использованием synchronized.

```java
package model;

public class SynchronizedStockExchange extends StockExchange {
    public SynchronizedStockExchange(double initialPrice, int initialVolume) {
        super(initialPrice, initialVolume);
    }

    @Override
    public synchronized boolean buy(int amount) { return super.buy(amount); }
    @Override
    public synchronized boolean sell(int amount) { return super.sell(amount); }
    @Override
    public synchronized double getPrice() { return super.getPrice(); }
    @Override
    public synchronized int getVolume() { return super.getVolume(); }
    @Override
    public synchronized String toString() { return super.toString(); }
}
```

### 4.4. src/main/java/model/LockStockExchange.java

Реализация биржи с использованием ReentrantLock.

```java
package model;

import java.util.concurrent.locks.ReentrantLock;

public class LockStockExchange extends StockExchange {
    private final ReentrantLock lock = new ReentrantLock();

    public LockStockExchange(double initialPrice, int initialVolume) {
        super(initialPrice, initialVolume);
    }

    @Override
    public boolean buy(int amount) {
        lock.lock();
        try { return super.buy(amount); }
        finally { lock.unlock(); }
    }

    @Override
    public boolean sell(int amount) {
        lock.lock();
        try { return super.sell(amount); }
        finally { lock.unlock(); }
    }

    @Override
    public double getPrice() {
        lock.lock();
        try { return super.getPrice(); }
        finally { lock.unlock(); }
    }

    @Override
    public int getVolume() {
        lock.lock();
        try { return super.getVolume(); }
        finally { lock.unlock(); }
    }

    @Override
    public String toString() {
        lock.lock();
        try { return super.toString(); }
        finally { lock.unlock(); }
    }
}
```

### 4.5. src/main/java/thread/TraderThread.java

Класс трейдера, реализующий интерфейс Runnable.

```java
package thread;

import model.StockExchange;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import java.util.Random;

public class TraderThread implements Runnable {
    private static final Logger logger = LoggerFactory.getLogger(TraderThread.class);
    private final StockExchange exchange;
    private final int operationsCount;
    private final Random random;
    private int successfulOperations = 0;
    private int failedOperations = 0;
    private int boughtShares = 0;
    private int soldShares = 0;

    public TraderThread(StockExchange exchange, int operationsCount, long seed) {
        this.exchange = exchange;
        this.operationsCount = operationsCount;
        this.random = new Random(seed);
    }

    @Override
    public void run() {
        String threadName = Thread.currentThread().getName();
        logger.debug("{} начал работу", threadName);
        long startTime = System.nanoTime();
        for (int i = 0; i < operationsCount; i++) {
            int amount = random.nextInt(10) + 1;
            boolean isBuy = random.nextBoolean();
            try {
                boolean success;
                if (isBuy) {
                    success = exchange.buy(amount);
                    if (success) boughtShares += amount;
                } else {
                    success = exchange.sell(amount);
                    if (success) soldShares += amount;
                }
                if (success) successfulOperations++;
                else failedOperations++;
            } catch (Exception e) {
                failedOperations++;
                logger.error("{}: ошибка операции: {}", threadName, e.getMessage());
            }
        }
        double duration = (System.nanoTime() - startTime) / 1_000_000.0;
        logger.debug("{} завершил работу. Операций: {}, успешно: {}, ошибок: {}, время: {} мс",
                threadName, operationsCount, successfulOperations, failedOperations, duration);
    }

    public int getSuccessfulOperations() { return successfulOperations; }
    public int getFailedOperations() { return failedOperations; }
    public int getBoughtShares() { return boughtShares; }
    public int getSoldShares() { return soldShares; }
}
```

### 4.6. src/main/java/executor/ExchangeSimulator.java

Класс, отвечающий за запуск потоков, ожидание завершения их работы, сбор статистики и измерение производительности.

```java
package executor;

import model.StockExchange;
import thread.TraderThread;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class ExchangeSimulator {
    private final StockExchange exchange;
    private final int threadCount;
    private final int operationsPerThread;
    private final String mode;

    public ExchangeSimulator(StockExchange exchange, int threadCount,
                             int operationsPerThread, String mode) {
        this.exchange = exchange;
        this.threadCount = threadCount;
        this.operationsPerThread = operationsPerThread;
        this.mode = mode;
    }

    public SimulationResult run() {
        System.out.println("\n=== " + mode + " ===");
        int initialVolume = exchange.getVolume();
        double initialPrice = exchange.getPrice();
        ExecutorService executor = Executors.newFixedThreadPool(threadCount);
        CountDownLatch readyLatch = new CountDownLatch(threadCount);
        CountDownLatch startLatch = new CountDownLatch(1);
        CountDownLatch finishLatch = new CountDownLatch(threadCount);
        List<TraderThread> traders = new ArrayList<>();

        for (int i = 0; i < threadCount; i++) {
            TraderThread trader = new TraderThread(exchange, operationsPerThread, 100L + i);
            traders.add(trader);
            executor.submit(() -> {
                readyLatch.countDown();
                try {
                    startLatch.await();
                    trader.run();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    finishLatch.countDown();
                }
            });
        }

        double durationMs;
        try {
            if (!readyLatch.await(30, TimeUnit.SECONDS)) {
                throw new IllegalStateException("Потоки не успели подготовиться");
            }
            long startTime = System.nanoTime();
            startLatch.countDown();
            if (!finishLatch.await(30, TimeUnit.SECONDS)) {
                throw new IllegalStateException("Превышено время выполнения");
            }
            durationMs = (System.nanoTime() - startTime) / 1_000_000.0;
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Выполнение было прервано", e);
        } finally {
            executor.shutdownNow();
        }

        int totalOperations = traders.stream().mapToInt(TraderThread::getSuccessfulOperations).sum();
        int totalErrors = traders.stream().mapToInt(TraderThread::getFailedOperations).sum();
        int totalBought = traders.stream().mapToInt(TraderThread::getBoughtShares).sum();
        int totalSold = traders.stream().mapToInt(TraderThread::getSoldShares).sum();
        int expectedVolume = initialVolume - totalBought + totalSold;
        double expectedPrice = initialPrice + 0.001 * (initialVolume - expectedVolume);

        return new SimulationResult(mode, exchange.getPrice(), expectedPrice,
                exchange.getVolume(), expectedVolume, totalBought, totalSold,
                totalOperations, totalErrors, durationMs);
    }

    public record SimulationResult(String mode, double finalPrice, double expectedPrice,
                                   int finalVolume, int expectedVolume, int totalBought,
                                   int totalSold, int totalOperations, int totalErrors,
                                   double durationMs) {
        public int getVolumeError() { return Math.abs(finalVolume - expectedVolume); }
        public double getPriceError() { return Math.abs(finalPrice - expectedPrice); }
        public boolean isCorrect() {
            return getVolumeError() == 0 && getPriceError() < 0.000001;
        }
        @Override
        public String toString() {
            return String.format("""
                    %s:
                      Куплено акций: %d
                      Продано акций: %d
                      Итоговый объём: %d
                      Ожидаемый объём: %d
                      Отклонение объёма: %d
                      Итоговая цена: %.3f руб.
                      Ожидаемая цена: %.3f руб.
                      Отклонение цены: %.3f руб.
                      Успешных операций: %d
                      Ошибок операций: %d
                      Время выполнения: %.3f мс
                      Результат корректен: %s
                    """, mode, totalBought, totalSold, finalVolume, expectedVolume,
                    getVolumeError(), finalPrice, expectedPrice, getPriceError(),
                    totalOperations, totalErrors, durationMs, isCorrect() ? "Да" : "Нет");
        }
    }
}
```

### 4.7. src/main/java/Main.java

Основной класс программы, запускающий три эксперимента.

```java
import model.StockExchange;
import model.SynchronizedStockExchange;
import model.LockStockExchange;
import executor.ExchangeSimulator;
import executor.ExchangeSimulator.SimulationResult;

public class Main {
    private static final int THREAD_COUNT = 8;
    private static final int OPERATIONS_PER_THREAD = 1000;
    private static final double INITIAL_PRICE = 100.0;
    private static final int INITIAL_VOLUME = 100000;

    public static void main(String[] args) {
        System.out.println("=== Лабораторная работа №9 ===");
        System.out.println("Вариант 8. Биржа");
        System.out.println("Количество потоков: " + THREAD_COUNT);
        System.out.println("Операций на поток: " + OPERATIONS_PER_THREAD);
        System.out.println("Начальная цена: " + INITIAL_PRICE + " руб.");
        System.out.println("Начальный объём: " + INITIAL_VOLUME);

        StockExchange exchangeNoSync = new StockExchange(INITIAL_PRICE, INITIAL_VOLUME);
        ExchangeSimulator simulatorNoSync = new ExchangeSimulator(exchangeNoSync,
                THREAD_COUNT, OPERATIONS_PER_THREAD, "Без синхронизации");
        SimulationResult resultNoSync = simulatorNoSync.run();
        System.out.println(resultNoSync);

        StockExchange exchangeSync = new SynchronizedStockExchange(INITIAL_PRICE, INITIAL_VOLUME);
        ExchangeSimulator simulatorSync = new ExchangeSimulator(exchangeSync,
                THREAD_COUNT, OPERATIONS_PER_THREAD, "С synchronized");
        SimulationResult resultSync = simulatorSync.run();
        System.out.println(resultSync);

        StockExchange exchangeLock = new LockStockExchange(INITIAL_PRICE, INITIAL_VOLUME);
        ExchangeSimulator simulatorLock = new ExchangeSimulator(exchangeLock,
                THREAD_COUNT, OPERATIONS_PER_THREAD, "С ReentrantLock");
        SimulationResult resultLock = simulatorLock.run();
        System.out.println(resultLock);

        System.out.println("\n=== Сравнение реализаций ===");
        System.out.printf("%-22s %12s %12s %12s %12s%n",
                "Режим", "Объём", "Ошибка", "Время, мс", "Корректность");
        printResult(resultNoSync);
        printResult(resultSync);
        printResult(resultLock);
        System.out.println("\nВсего операций в каждом режиме: " + THREAD_COUNT * OPERATIONS_PER_THREAD);
        if (!resultNoSync.isCorrect()) {
            System.out.println("В версии без синхронизации обнаружена гонка данных.");
        } else {
            System.out.println("В данном запуске гонка данных не проявилась.");
        }
        if (resultSync.isCorrect() && resultLock.isCorrect()) {
            System.out.println("Синхронизированные реализации работают корректно.");
        }
    }

    private static void printResult(SimulationResult result) {
        System.out.printf("%-22s %12d %12d %12.3f %12s%n", result.mode(),
                result.finalVolume(), result.getVolumeError(), result.durationMs(),
                result.isCorrect() ? "Да" : "Нет");
    }
}
```

### 4.8. src/main/resources/logback.xml

Файл конфигурации логирования.

```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```

### 4.9. src/test/java/model/StockExchangeTest.java

Модульные тесты для проверки корректности операций биржи и механизмов синхронизации.

```java
package model;

import executor.ExchangeSimulator;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class StockExchangeTest {
    private static final double DELTA = 0.000001;

    @Test
    void testBuy() {
        StockExchange exchange = new StockExchange(100.0, 100000);
        assertTrue(exchange.buy(100));
        assertEquals(99900, exchange.getVolume());
        assertEquals(100.1, exchange.getPrice(), DELTA);
    }

    @Test
    void testSell() {
        StockExchange exchange = new StockExchange(100.0, 100000);
        assertTrue(exchange.sell(100));
        assertEquals(100100, exchange.getVolume());
        assertEquals(99.9, exchange.getPrice(), DELTA);
    }

    @Test
    void testInsufficientVolume() {
        StockExchange exchange = new StockExchange(100.0, 10);
        assertFalse(exchange.buy(20));
        assertEquals(10, exchange.getVolume());
        assertEquals(100.0, exchange.getPrice(), DELTA);
    }

    @Test
    void testNegativeBuy() {
        StockExchange exchange = new StockExchange(100.0, 100000);
        assertThrows(IllegalArgumentException.class, () -> exchange.buy(-5));
    }

    @Test
    void testNegativeSell() {
        StockExchange exchange = new StockExchange(100.0, 100000);
        assertThrows(IllegalArgumentException.class, () -> exchange.sell(-5));
    }

    @Test
    void testBuyAndSell() {
        StockExchange exchange = new StockExchange(100.0, 100000);
        exchange.buy(50);
        exchange.sell(50);
        assertEquals(100000, exchange.getVolume());
        assertEquals(100.0, exchange.getPrice(), DELTA);
    }

    @Test
    void testSynchronizedExchange() {
        StockExchange exchange = new SynchronizedStockExchange(100.0, 100000);
        ExchangeSimulator simulator = new ExchangeSimulator(exchange, 8, 1000, "Тест synchronized");
        ExchangeSimulator.SimulationResult result = simulator.run();
        assertEquals(8000, result.totalOperations());
        assertEquals(0, result.totalErrors());
        assertEquals(result.expectedVolume(), result.finalVolume());
        assertEquals(result.expectedPrice(), result.finalPrice(), DELTA);
        assertTrue(result.isCorrect());
    }

    @Test
    void testLockExchange() {
        StockExchange exchange = new LockStockExchange(100.0, 100000);
        ExchangeSimulator simulator = new ExchangeSimulator(exchange, 8, 1000, "Тест ReentrantLock");
        ExchangeSimulator.SimulationResult result = simulator.run();
        assertEquals(8000, result.totalOperations());
        assertEquals(0, result.totalErrors());
        assertEquals(result.expectedVolume(), result.finalVolume());
        assertEquals(result.expectedPrice(), result.finalPrice(), DELTA);
        assertTrue(result.isCorrect());
    }
}
```

## 5. Вывод программы

Фактический результат запуска программы:

```text
=== Лабораторная работа №9 ===
Вариант 8. Биржа
Количество потоков: 8
Операций на поток: 1000
Начальная цена: 100.0 руб.
Начальный объём: 100000

=== Без синхронизации ===
Без синхронизации:
  Куплено акций: 22600
  Продано акций: 21506
  Итоговый объём: 99316
  Ожидаемый объём: 98906
  Отклонение объёма: 410
  Итоговая цена: 100,684 руб.
  Ожидаемая цена: 101,094 руб.
  Отклонение цены: 0,410 руб.
  Успешных операций: 8000
  Ошибок операций: 0
  Время выполнения: 4,938 мс
  Результат корректен: Нет


=== С synchronized ===
С synchronized:
  Куплено акций: 22600
  Продано акций: 21506
  Итоговый объём: 98906
  Ожидаемый объём: 98906
  Отклонение объёма: 0
  Итоговая цена: 101,094 руб.
  Ожидаемая цена: 101,094 руб.
  Отклонение цены: 0,000 руб.
  Успешных операций: 8000
  Ошибок операций: 0
  Время выполнения: 7,055 мс
  Результат корректен: Да


=== С ReentrantLock ===
С ReentrantLock:
  Куплено акций: 22600
  Продано акций: 21506
  Итоговый объём: 98906
  Ожидаемый объём: 98906
  Отклонение объёма: 0
  Итоговая цена: 101,094 руб.
  Ожидаемая цена: 101,094 руб.
  Отклонение цены: 0,000 руб.
  Успешных операций: 8000
  Ошибок операций: 0
  Время выполнения: 8,242 мс
  Результат корректен: Да


=== Сравнение реализаций ===
Режим                         Объём       Ошибка    Время, мс Корректность
Без синхронизации             99316          410        4,938          Нет
С synchronized                98906            0        7,055           Да
С ReentrantLock               98906            0        8,242           Да

Всего операций в каждом режиме: 8000
В версии без синхронизации обнаружена гонка данных.
Синхронизированные реализации работают корректно.
```

## 6. Анализ результатов

| Показатель | Без синхронизации | synchronized | ReentrantLock |
|---|---:|---:|---:|
| Количество потоков | 8 | 8 | 8 |
| Успешных операций | 8000 | 8000 | 8000 |
| Куплено акций | 22600 | 22600 | 22600 |
| Продано акций | 21506 | 21506 | 21506 |
| Ожидаемый объём | 98906 | 98906 | 98906 |
| Фактический объём | 99316 | 98906 | 98906 |
| Отклонение объёма | 410 | 0 | 0 |
| Ожидаемая цена, руб. | 101,094 | 101,094 | 101,094 |
| Фактическая цена, руб. | 100,684 | 101,094 | 101,094 |
| Отклонение цены, руб. | 0,410 | 0 | 0 |
| Время выполнения, мс | 4,938 | 7,055 | 8,242 |
| Корректность | Нет | Да | Да |

Ожидаемый объём акций вычисляется по формуле:

V = V0 - Nкуплено + Nпродано.

V = 100000 - 22600 + 21506 = 98906 акций.

Ожидаемая цена акции:

P = 100 + 0,001 * (100000 - 98906) = 101,094 рубля.

В реализации без синхронизации возникла гонка данных: фактический объём отличается от ожидаемого на 410 акций, а цена — на 0,410 рубля.

Причиной возникновения ошибки является одновременное изменение общих переменных несколькими потоками. Операции увеличения и уменьшения объёма акций не являются атомарными и состоят из чтения, изменения и записи значения. В результате изменения, выполненные одним потоком, могут быть перезаписаны другим потоком.

Несмотря на то, что все 8000 операций завершились успешно с точки зрения отдельных трейдеров, итоговое состояние биржи оказалось некорректным.

При использовании synchronized и ReentrantLock фактические значения объёма и цены полностью совпали с ожидаемыми. Это подтверждает корректность применённых механизмов синхронизации в проведённом эксперименте.

Наименьшее время выполнения показала реализация без синхронизации — 4,938 мс, однако её результат оказался некорректным.

Среди корректных реализаций наименьшее время выполнения показала версия с synchronized — 7,055 мс. Время выполнения версии с ReentrantLock составило 8,242 мс.

По одному измерению нельзя сделать однозначный вывод о превосходстве одного механизма синхронизации над другим. Производительность зависит от нагрузки, планирования потоков операционной системой и работы JVM.

Для проверки основных операций биржи и корректности синхронизированных реализаций предусмотрено восемь модульных тестов в файле StockExchangeTest.java.

Команда запуска тестов:

```bash
mvn clean test
```

## 7. Ответы на контрольные вопросы

### 1. Что такое процесс и что такое поток? В чём их различие?

Процесс — экземпляр выполняющейся программы, имеющий собственное адресное пространство памяти и выделенные операционной системой ресурсы.

Поток — единица выполнения программы, существующая в рамках процесса. Потоки одного процесса используют общую память и ресурсы, однако каждый поток имеет собственный стек вызовов.

Основное различие заключается в том, что процессы изолированы друг от друга, а потоки одного процесса могут непосредственно обращаться к общим данным.

### 2. Какие способы создания потоков существуют в Java?

В Java существуют следующие способы создания потоков:

- Наследование от класса Thread с переопределением метода run().
- Реализация интерфейса Runnable с последующей передачей объекта в конструктор Thread.
- Использование лямбда-выражения для реализации интерфейса Runnable.

Также для управления выполнением задач в потоках можно использовать ExecutorService.

В данной лабораторной работе класс TraderThread реализует интерфейс Runnable, а выполнение задач осуществляется с помощью пула потоков ExecutorService.

### 3. Почему нельзя просто вызвать run() для запуска потока?

Метод run() содержит код задачи, предназначенной для выполнения потоком. Однако его непосредственный вызов является обычным вызовом метода и выполняется в текущем потоке.

Метод start() запускает новый поток выполнения, в котором JVM вызывает метод run().

Таким образом, непосредственный вызов run() не создаёт новый поток и не обеспечивает многопоточность.

При использовании ExecutorService рабочие потоки создаются и запускаются самим пулом потоков.

### 4. Какие состояния может принимать поток?

В Java существуют шесть состояний потока:

- NEW — поток создан, но ещё не запущен.
- RUNNABLE — поток выполняется или готов к выполнению.
- BLOCKED — поток ожидает освобождения монитора.
- WAITING — поток находится в состоянии ожидания без установленного ограничения времени.
- TIMED_WAITING — поток ожидает в течение определённого времени.
- TERMINATED — поток завершил выполнение.

### 5. Что такое гонка данных (race condition)? Приведите пример.

Гонка данных возникает, когда несколько потоков обращаются к общей переменной без необходимой синхронизации, причём хотя бы один поток выполняет запись.

В результате итоговое состояние данных зависит от порядка выполнения операций потоками.

Например, на бирже имеется 100 акций. Два потока одновременно покупают по 10 акций. Оба потока считывают значение 100, уменьшают его на 10 и записывают значение 90.

В результате остаётся 90 акций вместо ожидаемых 80.

Одно обновление теряется, поскольку операция чтения, изменения и записи значения не является атомарной.

### 6. Как synchronized решает проблему гонки данных?

Ключевое слово synchronized обеспечивает взаимное исключение потоков при выполнении критической секции кода, использующей один и тот же монитор.

Когда поток входит в синхронизированный метод, он захватывает монитор объекта. Другие потоки, пытающиеся захватить этот же монитор, ожидают его освобождения.

Также синхронизация обеспечивает необходимую видимость изменений общих данных между потоками.

В данной лабораторной работе synchronized защищает проверку доступного количества акций, изменение объёма и пересчёт цены.

### 7. В чём разница между synchronized методом и synchronized блоком?

Синхронизированный метод защищает всё тело метода. Обычный синхронизированный метод использует монитор текущего объекта, а статический — монитор объекта класса.

Синхронизированный блок позволяет защитить только определённый участок кода и выбрать объект, который будет использоваться в качестве монитора.

Например:

```java
public synchronized boolean buy(int amount) {
    return super.buy(amount);
}
```

Аналогичная реализация с использованием синхронизированного блока:

```java
public boolean buy(int amount) {
    synchronized (this) {
        return super.buy(amount);
    }
}
```

Использование синхронизированных блоков позволяет более гибко определять границы критической секции.

### 8. Что делает ключевое слово volatile? Когда его использовать?

Ключевое слово volatile обеспечивает видимость изменений переменной между потоками.

Оно применяется для простых операций чтения и записи, например для флагов завершения работы потока.

```java
private volatile boolean running = true;
```

Однако volatile не гарантирует атомарность составных операций, таких как count++, volume += amount или volume -= amount.

Поэтому использование volatile для полей price и volume недостаточно для устранения гонки данных в разработанной программе.

### 9. Для чего используются методы wait(), notify(), notifyAll()?

Методы wait(), notify() и notifyAll() используются для организации взаимодействия между потоками.

Метод wait() переводит поток в состояние ожидания и освобождает монитор объекта.

Метод notify() уведомляет один из потоков, ожидающих на мониторе данного объекта.

Метод notifyAll() уведомляет все потоки, ожидающие на мониторе данного объекта.

Эти методы необходимо вызывать при владении соответствующим монитором, например внутри блока synchronized.

После пробуждения поток должен повторно захватить монитор и проверить условие продолжения работы. Проверку условия рекомендуется выполнять в цикле while.

### 10. Чем ReentrantLock отличается от synchronized?

Оба механизма обеспечивают взаимное исключение потоков и видимость изменений общих данных.

synchronized является ключевым словом языка Java. Захват и освобождение монитора выполняются автоматически.

ReentrantLock является классом стандартной библиотеки Java и требует явного вызова методов lock() и unlock().

ReentrantLock предоставляет дополнительные возможности:

- Попытка захвата блокировки без ожидания с помощью tryLock().
- Попытка захвата блокировки с ограничением времени ожидания.
- Прерывание ожидания блокировки с помощью lockInterruptibly().
- Использование объектов Condition для организации взаимодействия потоков.
- Возможность настройки справедливого порядка предоставления блокировки.

Таким образом, synchronized проще в использовании, а ReentrantLock предоставляет более гибкое управление блокировками.

### 11. Почему в ReentrantLock нужно вызывать unlock() в finally?

Блок finally выполняется как при нормальном завершении блока try, так и при возникновении исключения.

Если при возникновении исключения блокировка не будет освобождена, другие потоки могут бесконечно ожидать доступа к защищённому ресурсу.

Правильная конструкция:

```java
lock.lock();

try {
    // Критическая секция
} finally {
    lock.unlock();
}
```

Использование finally позволяет гарантировать освобождение успешно захваченной блокировки при выходе из защищённой секции.

### 12. Что такое взаимная блокировка (deadlock)? Как её избежать?

Взаимная блокировка — ситуация, при которой несколько потоков бесконечно ожидают ресурсы, захваченные друг другом.

Например, первый поток захватил ресурс A и ожидает освобождения ресурса B. Одновременно второй поток захватил ресурс B и ожидает освобождения ресурса A.

В результате ни один из потоков не может продолжить выполнение.

Для предотвращения взаимной блокировки необходимо:

- Захватывать ресурсы в одинаковом порядке.
- Избегать ненужных вложенных блокировок.
- Своевременно освобождать захваченные ресурсы.
- При необходимости использовать tryLock() с ограничением времени ожидания.

В разработанной модели биржи каждая синхронизированная реализация использует одну общую блокировку на объект, поэтому циклического ожидания нескольких блокировок не возникает.

### 13. Как измерить производительность многопоточного кода?

Для измерения производительности необходимо зафиксировать время начала выполнения, запустить задачи, дождаться завершения всех потоков и определить время окончания выполнения.

В Java для этого могут использоваться методы System.currentTimeMillis() и System.nanoTime().

В данной лабораторной работе используется System.nanoTime().

```java
long startTime = System.nanoTime();

// Выполнение операций в потоках

double durationMs =
        (System.nanoTime() - startTime) / 1_000_000.0;
```

Полученный результат переводится из наносекунд в миллисекунды.

Для корректного сравнения производительности необходимо использовать одинаковое количество потоков, одинаковое количество операций и одинаковые исходные данные.

Также рекомендуется проводить несколько измерений с учётом прогрева JVM.

### 14. Как отлаживать многопоточные приложения?

Для отладки многопоточных приложений используются следующие методы:

- Установка точек останова.
- Просмотр состояний потоков в отладчике.
- Анализ значений общих переменных.
- Логирование с указанием имени выполняющегося потока.
- Анализ дампов потоков.
- Модульное тестирование.
- Многократное повторение экспериментов.

В IntelliJ IDEA для отладки можно использовать режим Debug и панель Threads.

В данной лабораторной работе для логирования используются SLF4J и Logback, а для модульного тестирования — JUnit.

Дополнительно выполняется сравнение фактических значений объёма и цены с ожидаемыми, что позволяет обнаружить нарушение корректности работы программы.

### 15. Что такое паттерн Producer-Consumer?

Producer-Consumer — паттерн организации взаимодействия потоков, при котором одни потоки создают данные, а другие их обрабатывают.

Потоки-производители (Producer) помещают данные в общий буфер или очередь.

Потоки-потребители (Consumer) извлекают данные из буфера и обрабатывают их.

Основные требования паттерна:

- Производитель не должен добавлять данные в заполненную очередь.
- Потребитель не должен извлекать данные из пустой очереди.
- Доступ к общей очереди должен быть синхронизирован.

Для реализации данного паттерна в Java могут использоваться synchronized, wait(), notifyAll(), а также потокобезопасные очереди BlockingQueue.

## 8. Вывод по лабораторной работе

В ходе выполнения лабораторной работы были изучены основные механизмы создания и управления потоками в Java.

В соответствии с индивидуальным вариантом № 8 была разработана многопоточная модель фондовой биржи, в которой восемь потоков-трейдеров выполняют по 1000 операций покупки и продажи акций. Реализована зависимость цены акции от количества доступных акций.

Были разработаны три реализации биржи: без синхронизации, с использованием ключевого слова synchronized и с использованием класса ReentrantLock.

При выполнении несинхронизированной версии была обнаружена гонка данных. Итоговый объём акций составил 99316 при ожидаемом значении 98906. Отклонение составило 410 акций, а отклонение стоимости акции — 0,410 рубля.

При использовании synchronized и ReentrantLock фактические значения объёма и стоимости акций полностью совпали с ожидаемыми.

Время выполнения несинхронизированной реализации составило 4,938 мс, реализации с synchronized — 7,055 мс, а реализации с ReentrantLock — 8,242 мс.

Среди корректных реализаций в данном эксперименте наименьшее время выполнения показала версия с synchronized. Однако для окончательного сравнения производительности необходимо провести дополнительные измерения.

Таким образом, применение механизмов синхронизации позволяет предотвратить гонку данных, обеспечить согласованность общих переменных и корректность выполнения операций в многопоточных приложениях.




<img width="1920" height="1152" alt="{C2080307-98BC-46E2-BC15-4BC925B5C993}" src="https://github.com/user-attachments/assets/7e79d30b-f9ea-47d4-a4be-57d000cfa666" />

<img width="1920" height="1154" alt="{5FB58544-3293-497E-AFDA-63683DA58706}" src="https://github.com/user-attachments/assets/062693ba-ba97-46f3-9923-49bb932adb0f" />

