# Logistic Emulator

An educational Kotlin/JVM console application simulating concurrent truck arrivals, cargo unloading, warehouse storage and loading.

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.0-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Coroutines](https://img.shields.io/badge/Coroutines-1.8.1-9B72CF)](https://github.com/Kotlin/kotlinx.coroutines)
[![Gradle](https://img.shields.io/badge/Gradle-8.5-02303A?logo=gradle)](https://gradle.org/)

## Features

- Random truck generation and four cargo categories.
- Concurrent loading and unloading using Kotlin Coroutines.
- Eight typed channels and semaphore-based unloading coordination.
- In-memory warehouse and capacity-based loading.
- Timed simulation and coroutine cancellation.

## Architecture

```mermaid
flowchart LR
    G[Truck generator] --> U[Unloading queues]
    U --> W[Unloading workers]
    W -->|Cargo| H[Warehouse]
    W -->|Truck| L[Loading queues]
    L --> P[Loading workers]
    H --> P
    P --> D[Departure]
```

## Run

Open `logistic_emulator/logistics_emulator` in IntelliJ IDEA, sync Gradle and run `main()` in `Main.kt`. The project targets JVM 16.

Build:

```bash
cd logistic_emulator/logistics_emulator
bash ./gradlew build
```

## Status

Educational prototype. Further improvements include coroutine-safe synchronization, bounded queues, inventory consistency and automated tests.
