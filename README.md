# Logistic Emulator

A Kotlin/JVM learning project that models concurrent truck arrivals, cargo unloading, warehouse storage and outbound loading using coroutines and typed channels.

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.0-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Coroutines](https://img.shields.io/badge/Coroutines-1.8.1-9B72CF)](https://github.com/Kotlin/kotlinx.coroutines)
[![Gradle](https://img.shields.io/badge/Gradle-8.5-02303A?logo=gradle)](https://gradle.org/)

## Overview

The simulation generates trucks at three-second intervals, routes them according to their cargo type, unloads goods into an in-memory warehouse and schedules the trucks for subsequent loading. The main coroutine runs the simulation for 60 seconds before closing channels and cancelling its jobs.

This project explores producer–consumer workflows, coroutine lifecycles, typed message passing and resource coordination in a small console application.

## Architecture

```mermaid
flowchart TD
    G["Truck generator"] --> U["4 typed unloading channels"]
    U --> W["Unloading coroutines"]
    S["Java Semaphore: 4 permits"] -.-> W
    W -->|Store cargo| H["Warehouse: 4 cargo categories"]
    W -->|Forward truck| L["4 typed loading channels"]
    L --> P["Loading coroutines"]
    H -->|Retrieve cargo| P
    P --> D["Truck departure"]
```

- **Generator:** creates trucks with randomly selected cargo categories, capacities, goods, weights and handling times.
- **Unloading:** workers receive trucks from category-specific channels, acquire a shared semaphore permit and add goods to the corresponding warehouse list.
- **Warehouse:** in-memory mutable collections for food, small, medium and large goods.
- **Loading:** workers receive trucks from loading channels and attempt to load goods according to the remaining capacity.
- **Lifecycle:** the entry point uses `runBlocking`, `launch`, channel closure and `cancelAndJoin`.

## Concurrency model

| Component | Current implementation |
| --- | --- |
| Truck generator | One producer coroutine, three-second delay between arrivals |
| Unloading queues | Four typed channels with unlimited capacity |
| Unloading workers | Four workers per category; four shared semaphore permits |
| Loading queues | Four typed channels with unlimited capacity |
| Loading workers | Six workers per category (24 in total), without a shared loading-port semaphore |
| Cargo handling | Suspending delays based on generated handling times |
| Simulation duration | 60 seconds in the entry point |

Food and small-goods loading use a five-second waiting limit when inventory is empty. Medium and large-goods workers wait for inventory until cancelled.

## Tech stack

- Kotlin/JVM 2.0.0
- kotlinx.coroutines 1.8.1
- Gradle 8.5 with Kotlin DSL
- JVM toolchain 16
- Kotlin data classes and enums
- Coroutine channels and Java Semaphore

## Project structure

```text
logistic_emulator/logistics_emulator/
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew
└── src/main/kotlin/
    ├── Main.kt
    ├── food_categories.kt
    ├── goods.kt
    ├── trucks.kt
    ├── generator_trucks.kt
    ├── warehouse_and_queues.kt
    ├── run_ports.kt
    └── trucks_anload_and_load.kt
```

## Getting started

Open the nested Gradle project, `logistic_emulator/logistics_emulator`, in IntelliJ IDEA. Use a compatible JDK for Gradle and the configured Java 16 toolchain. Sync Gradle, then run the top-level `main()` function in `Main.kt`.

To compile from the repository root on macOS or Linux:

```bash
cd logistic_emulator/logistics_emulator
bash ./gradlew build
```

The current build does not configure the Gradle application plugin, so there is no dedicated `run` task. No automated test sources are present in the repository at the time of this documentation review.

## Engineering notes and limitations

This is an early educational implementation rather than a production logistics system. The following are opportunities for future improvement:

- Replace blocking `java.util.concurrent.Semaphore.acquire()` with a coroutine-friendly semaphore and guarantee permit release during cancellation and exceptions.
- Introduce bounded channels and an explicit backpressure policy.
- Protect warehouse state if introducing multi-threaded dispatchers; use atomic inventory operations.
- Preserve items that do not fit rather than removing them permanently from storage. Align generated cargo weights with truck capacities: large items currently exceed every generated capacity.
- Enforce a shared loading-port limit if the intended model is six physical ports, rather than six workers per category.
- Make shutdown cancellation-safe and distinguish a partially loaded truck from an empty one.
- Add deterministic tests for inventory conservation, waiting policies and cancellation.

These notes describe the current source, not implemented fixes. Runtime behavior and build commands have not been independently executed during this documentation-only update.

---

An early step in exploring asynchronous and concurrent software engineering.
