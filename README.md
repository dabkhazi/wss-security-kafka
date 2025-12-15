# Quarkus Native Build Issue with CXF, WS-Security and Kafka

## Overview

This project demonstrates a **native image build failure** in **Quarkus 3.30.3** when the following extensions are used together:

- `quarkus-messaging-kafka`
- `quarkus-cxf`
- `quarkus-cxf-rt-ws-security`

The issue occurs **only during native image build** (GraalVM) and does **not** appear in JVM mode.

The purpose of this repository is to provide a **minimal reproducible example** of the problem.

---

## Environment

- **Quarkus:** 3.30.3 (verified)
- **Build mode:** Native image
- **Java:** 21.0.9+10-LTS
- **GraalVM:** Mandrel-23.1.9.0-Final
- **OS:** Ubuntu 22.04 LTS

---

## Used Quarkus Extensions

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-messaging-kafka</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkiverse.cxf</groupId>
    <artifactId>quarkus-cxf</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkiverse.cxf</groupId>
    <artifactId>quarkus-cxf-rt-ws-security</artifactId>
</dependency>
```

---

## How to Reproduce

1. Clone this repository
2. Build the native image:

```bash
./mvnw clean package -Pnative
```

---

## Observed Behavior

The native build **fails at image build time** with the following error:

```text
Error: Class initialization of org.apache.cxf.bus.spring.SpringBusFactory failed.
This error is reported at image build time because class
org.apache.cxf.bus.spring.SpringBusFactory is registered for linking at image
build time by command line and command line.

Use the option

  --initialize-at-run-time=org.apache.cxf.bus.spring.SpringBusFactory

to explicitly request initialization of this class at run time.
```

### Root Cause

```text
Caused by: java.lang.NoClassDefFoundError:
org/springframework/beans/BeansException
```

---

## Key Notes

- The application **starts and works correctly in JVM mode**
- The failure happens **only during native image generation**
- The error indicates that **CXF Spring-based infrastructure** is being initialized at build time
- `SpringBusFactory` depends on Spring classes that are **not available in the native image**
- The issue appears when **WS-Security** is used together with CXF

---

## Purpose of This Repository

- Provide a **clear reproduction case**
- Help Quarkus / CXF maintainers analyze the problem
- Document the interaction between:
  - Apache CXF
  - WS-Security
  - Kafka Messaging
  - GraalVM native image

---

## Status

❌ Native build fails  
✅ JVM mode works
