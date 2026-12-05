# Modern Java Standard Library: A Practical Elaboration

A professional refresher on the Java platform APIs that underpin production applications: their contracts, modern alternatives, version boundaries, and operational trade-offs. This guide assumes familiarity with Java syntax, object-oriented programming, and routine application development; it emphasizes what experienced developers should re-check when returning to an API or modernizing a codebase. It covers the **standard library** (APIs shipped with the JDK), not the full language specification or third-party ecosystem.

> **Version baseline:** Core examples use APIs available in Java 17 unless a release is stated. Newer topics are labeled with their release or preview status. Java 21 and 25 are LTS releases, but vendor support timelines differ. Verify availability and behavior against the exact JDK distribution and release you build and deploy. Preview/incubator APIs are not stable contracts.

## How to use this guide

Use the sections as a review map, not a tutorial sequence. For modernization work, start with [legacy APIs](#16-legacy-apis-and-migration-guidance), then check the relevant domain section and its version notes. For design reviews, focus on the contracts called out in each section—especially resource ownership, mutability, concurrency, encoding, time-zone handling, and failure behavior. Confirm details in the JDK API documentation before relying on subtle guarantees.

## Contents

- [1. The platform and modules](#1-the-platform-and-modules)
- [2. A useful mental model](#2-a-useful-mental-model)
- [3. Core language support](#3-core-language-support)
- [4. Collections and data structures](#4-collections-and-data-structures)
- [5. Text, Unicode, and regular expressions](#5-text-unicode-and-regular-expressions)
- [6. Numbers, math, and randomness](#6-numbers-math-and-randomness)
- [7. Dates, times, and durations](#7-dates-times-and-durations)
- [8. Input/output, files, and processes](#8-inputoutput-files-and-processes)
- [9. Networking and HTTP](#9-networking-and-http)
- [10. Concurrency and asynchronous work](#10-concurrency-and-asynchronous-work)
- [11. Streams and functional-style processing](#11-streams-and-functional-style-processing)
- [12. Errors, logging, and diagnostics](#12-errors-logging-and-diagnostics)
- [13. Data formats, security, and other APIs](#13-data-formats-security-and-other-apis)
- [14. Common application patterns](#14-common-application-patterns)
- [15. What the standard library does not include](#15-what-the-standard-library-does-not-include)
- [16. Legacy APIs and migration guidance](#16-legacy-apis-and-migration-guidance)
- [17. Newer APIs and topics to explore](#17-newer-apis-and-topics-to-explore)
- [18. Testing, benchmarking, and performance](#18-testing-benchmarking-and-performance)
- [19. Database access and persistence](#19-database-access-and-persistence)
- [20. Command-line tools and runtime packaging](#20-command-line-tools-and-runtime-packaging)
- [21. Compatibility, support, and API boundaries](#21-compatibility-support-and-api-boundaries)
- [22. Learning and reference resources](#22-learning-and-reference-resources)

## 1. The platform and modules

The Java Development Kit (JDK) contains the compiler, runtime, tools, and Java APIs. Your program typically imports types from named packages such as `java.util` or `java.nio.file`. Since Java 9, the JDK itself is organized into **modules**. The foundational module, `java.base`, is available by default and contains packages including `java.lang`, `java.util`, `java.io`, and `java.time`.

A normal classpath application does not need to declare a module. A modular application can use `module-info.java` to state dependencies and exports:

```java
module com.example.app {
    requires java.net.http;
    exports com.example.app.api;
}
```

Use modules when explicit boundaries and reliable dependency declarations help; they are not a prerequisite for learning or using the standard library. The JDK API documentation is the authoritative reference for classes, methods, behavior, and version availability.

## 2. A useful mental model

For a refresher, focus less on memorizing class names and more on the contracts at boundaries: mutability, ownership, ordering, failure, concurrency, encoding, and version availability. Most production defects arise from assumptions about one of these contracts.

The standard library is a set of interoperating abstractions, not one monolithic utility class:

- **Values and object contracts:** `Object`, `String`, wrapper types, `equals`, `hashCode`, and `Comparable`.
- **Containers and algorithms:** collections, maps, queues, sorting, and streams.
- **Boundaries:** files, sockets, HTTP, environment, and process APIs.
- **Time and measurement:** `java.time` for civil time and `System.nanoTime()` for elapsed time.
- **Coordination:** executors, futures, locks, and concurrent collections.
- **Cross-cutting behavior:** exceptions, logging, security, and diagnostics.

Prefer the most specific API for the task. For example, use `Path` for filesystem paths, `Instant` for a point on the timeline, and `BigDecimal` for decimal arithmetic where rounding rules matter. Avoid representing these concepts as unvalidated strings or numbers.

## 3. Core language support

For experienced developers, the key refresh is not syntax but semantics: distinguish value equality from identity, make mutability and nullability explicit, and treat public API contracts as part of the design. Records and newer pattern-matching features reduce ceremony but do not remove validation, compatibility, or encapsulation concerns.

### `java.lang`

`java.lang` is implicitly imported. It includes `Object`, `String`, `System`, `Math`, `Class`, `Throwable`, primitive wrappers, and `AutoCloseable`. Primitive values (`int`, `double`, etc.) are efficient values; wrapper classes (`Integer`, `Double`) are objects useful in generic APIs and nullable contexts. Autoboxing converts between them, but can introduce allocations and null-unboxing failures.

`String` is immutable. Operations such as `replace` return a new string. Use `StringBuilder` for repeated construction in a loop, and `String.formatted(...)` or `String.format(...)` for formatted output. Do not use reference equality (`==`) to compare string contents; use `equals`.

### Equality, ordering, and object design

For value-like classes, implement equality and hashing consistently: if `a.equals(b)`, then `a.hashCode() == b.hashCode()`. Records are a concise option for transparent data carriers:

```java
record UserId(String value) {
    UserId {
        if (value == null || value.isBlank()) {
            throw new IllegalArgumentException("value must not be blank");
        }
    }
}
```

Records generate accessors, `equals`, `hashCode`, and `toString`; they are shallowly immutable, so mutable fields still need care. Use `Comparable<T>` for a type's natural order and `Comparator<T>` for alternate orderings. Comparators should be consistent and should avoid subtraction-based comparisons that can overflow.

### Optional values

`Optional<T>` represents a result that may be absent, especially as a return type. Use `Optional.empty()`, `Optional.of(value)`, or `Optional.ofNullable(value)`, then `map`, `flatMap`, `orElseGet`, or `ifPresent`. Avoid calling `get()` without checking, and generally avoid using `Optional` for fields, parameters, or collection elements.

```java
String displayName = findUser(id)
        .map(User::displayName)
        .filter(name -> !name.isBlank())
        .orElse("Anonymous");
```

### Enums, annotations, and reflection

Enums model a fixed set of choices and can contain fields and methods. Annotations carry metadata used by compilers, tools, and frameworks. Reflection (`java.lang.reflect`) inspects types at runtime; it is powerful but less type-safe and may be restricted by module boundaries. Prefer ordinary interfaces and explicit APIs unless runtime discovery is genuinely needed.

## 4. Collections and data structures

The Collections Framework in `java.util` provides interfaces and implementations:

- `List`: ordered sequence; usually `ArrayList` for general-purpose indexed access and iteration.
- `Set`: unique elements; `HashSet` for fast membership, `LinkedHashSet` for predictable insertion order, `TreeSet` for sorted order.
- `Map`: key/value association; `HashMap` for general use, `LinkedHashMap` for encounter order, `TreeMap` for sorted keys.
- `Deque`: double-ended queue; `ArrayDeque` is a good stack or queue choice.
- `Queue`: work waiting to be processed; blocking variants are in `java.util.concurrent`.

Choose by required behavior, not by habit. Hash-based collections need stable `equals` and `hashCode` for keys. Sorted collections need a valid ordering. Most general-purpose collections are mutable and not thread-safe. `List.of(...)`, `Set.of(...)`, and `Map.of(...)` create unmodifiable collections; they reject null elements/keys/values and are not deep copies.

```java
List<String> names = new ArrayList<>();
names.add("Ari");
names.add("Bo");

Map<String, Integer> counts = new HashMap<>();
for (String name : names) {
    counts.merge(name, 1, Integer::sum);
}
```

Useful utilities include `Collections`, `Arrays`, `Objects`, and `Comparator`. Prefer interface types in declarations (`List<String>`) while selecting the implementation (`new ArrayList<>()`) based on needs. Generics provide compile-time type safety; they do not support primitive type arguments, so collections of numbers use wrappers such as `List<Integer>`.

## 5. Text, Unicode, and regular expressions

Java strings are sequences of UTF-16 code units. A visible Unicode character can occupy one or two `char` values, and a user-perceived grapheme may comprise multiple code points. For Unicode-aware iteration, use `String.codePoints()` rather than assuming one `char` equals one character. Normalize or validate text according to the needs of the application; do not assume all visually identical text has the same encoding.

`java.util.regex.Pattern` compiles a regular expression and `Matcher` applies it. Regex syntax has its own escaping rules, in addition to Java string escaping. Compile and reuse a `Pattern` for repeated matching. For simple literal replacement, use `String.replace`; regex replacement has different semantics.

`java.text` contains formatting and legacy internationalization APIs. For modern locale-sensitive date/time formatting, use `java.time.format`. Specify a locale when output must be stable rather than relying on the machine default.

## 6. Numbers, math, and randomness

`Math` contains common floating-point functions; `StrictMath` offers reproducible implementations for certain functions. Integer overflow is silent unless you use checked operations such as `Math.addExact`. Floating-point values are approximate, so do not compare computed decimals as if they were exact.

For money or decimal quantities requiring explicit decimal rounding, use `BigDecimal` constructed from a string (for example, `new BigDecimal("19.95")`), and specify a scale and `RoundingMode` when rounding. Avoid `new BigDecimal(0.1)`, which captures the binary floating-point approximation.

Use `RandomGenerator` APIs for ordinary simulation and randomized algorithms; use `SecureRandom` for security-sensitive random values. Never use a predictable general-purpose PRNG to create passwords, reset tokens, or cryptographic keys.

## 7. Dates, times, and durations

The `java.time` API is the modern date/time API. Prefer it to legacy `Date` and `Calendar` for new code:

- `Instant`: a point on the UTC timeline, suitable for timestamps.
- `LocalDate`, `LocalTime`, `LocalDateTime`: calendar/time values without a time zone.
- `ZonedDateTime`: a local date/time interpreted in a named time zone, including daylight-saving rules.
- `OffsetDateTime`: date/time with a fixed UTC offset.
- `Duration`: time-based amount; `Period`: calendar-based amount.
- `DateTimeFormatter`: parse and format date/time values.

A `LocalDateTime` is **not** an instant: it has no zone or offset. Use `ZoneId` (for example, `Europe/Paris`) when converting a local appointment to a timeline instant. Time-zone rules can change, so store the intended zone when future local appointments matter. Inject a `Clock` into time-dependent logic to make it testable.

```java
Instant receivedAt = Instant.now();
ZonedDateTime meeting = LocalDateTime.of(2025, 6, 1, 9, 0)
        .atZone(ZoneId.of("Europe/Paris"));
Duration elapsed = Duration.between(receivedAt, Instant.now());
```

Use `System.nanoTime()` for measuring elapsed execution time; wall-clock time can jump. Use `Instant` for recorded timestamps, not benchmarking.

## 8. Input/output, files, and processes

### Streams and readers

`java.io` provides byte streams (`InputStream`, `OutputStream`) and character streams (`Reader`, `Writer`). Use byte streams for binary data and character readers/writers with an explicit charset for text. `StandardCharsets.UTF_8` is a good explicit default for interchange formats. Close resources with try-with-resources:

```java
try (var reader = Files.newBufferedReader(path, StandardCharsets.UTF_8)) {
    for (String line; (line = reader.readLine()) != null; ) {
        process(line);
    }
}
```

`InputStream` and `OutputStream` are byte-oriented; do not decode text using platform-default encodings. APIs such as `Files.readString` and `Files.writeString` are convenient for appropriately sized files, while streaming is preferable for large data.

### NIO.2 files and paths

`java.nio.file.Path` represents a filesystem path; `Files` performs operations. Paths are not necessarily files that exist, and path syntax is platform-dependent. Resolve path components with `Path.resolve`, not string concatenation. Handle I/O failures, permissions, missing files, and race conditions explicitly.

```java
Path config = Path.of("config", "app.properties");
if (Files.exists(config)) {
    String text = Files.readString(config, StandardCharsets.UTF_8);
}
```

`Files.walk` returns a stream that should also be closed, typically with try-with-resources. Avoid following symbolic links unless required. For temporary files, use `Files.createTempFile` and apply appropriate permissions where sensitive data is involved.

### Serialization and object persistence

Java native object serialization (`ObjectInputStream`/`ObjectOutputStream`) has compatibility and security risks. Do not deserialize untrusted data. For durable or cross-language formats, choose a clearly specified format and a maintained parser/library; the JDK does not include a general-purpose JSON API.

## 9. Networking and HTTP

`java.net` provides sockets, URIs, and related primitives. For HTTP clients, use `java.net.http.HttpClient` (Java 11+), which supports synchronous and asynchronous requests, HTTP/2, and configurable timeouts.

```java
HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(5))
        .build();
HttpRequest request = HttpRequest.newBuilder(URI.create("https://example.com/"))
        .timeout(Duration.ofSeconds(10))
        .GET()
        .build();
HttpResponse<String> response = client.send(
        request, HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8));
```

Production clients should consider response status, redirects, retries, request timeouts, body size, TLS, and cancellation. Do not blindly retry non-idempotent operations. Build URIs with correct escaping; do not concatenate untrusted input into URLs. For large response bodies, use a streaming body handler rather than buffering everything in memory.

## 10. Concurrency and asynchronous work

`java.util.concurrent` provides executors, queues, locks, atomics, latches, semaphores, and futures. Prefer managed executors to manually creating threads for each task. Shared mutable state requires coordination; a collection being thread-safe does not make a multi-step operation atomic.

- `ExecutorService` runs submitted tasks; shut it down when its lifecycle ends.
- `Future` represents a result that may complete later; `CompletableFuture` supports composition of asynchronous stages.
- Concurrent collections such as `ConcurrentHashMap` support concurrent access with documented semantics.
- `synchronized`, `Lock`, and atomic classes coordinate access, but locking design should be kept simple and consistent.

Modern Java includes **virtual threads** (final in Java 21) to make large numbers of blocking tasks more scalable. They simplify thread-per-task designs, but do not make CPU-heavy work faster, remove the need to handle resource limits, or make unsafe shared state safe. Use structured concurrency only where supported by the specific JDK release; its availability and API status have varied by release.

Never use `Thread.sleep` as a synchronization mechanism. Define cancellation, timeouts, failure propagation, and executor ownership. Avoid blocking a thread that is responsible for completing the work being awaited.

## 11. Streams and functional-style processing

A `Stream<T>` describes a pipeline over data; it is not a collection and is generally consumed once. Intermediate operations (`filter`, `map`, `sorted`) are lazy; terminal operations (`toList`, `collect`, `count`, `forEach`) execute the pipeline. Streams are useful for transformations and aggregations, while ordinary loops can be clearer for complex control flow or side effects.

```java
List<String> activeNames = users.stream()
        .filter(User::active)
        .map(User::name)
        .sorted()
        .toList();
```

`toList()` returns an unmodifiable list in modern Java. Use collectors when you need a mutable result or grouping, such as `Collectors.groupingBy`. Avoid mutating external state inside stream operations. Parallel streams are not automatically faster; use them only after measuring and verifying that the work and data source suit parallel execution.

## 12. Errors, logging, and diagnostics

Exceptions communicate failure. Use checked exceptions when callers can reasonably recover and the API contract benefits from requiring handling; use unchecked exceptions for programming errors and invalid state. Preserve causes when adding context. Catch exceptions at a level that can actually respond; do not silently swallow failures or use exceptions for ordinary branching.

`try`-with-resources closes `AutoCloseable` resources even when an exception occurs. `finally` is useful for cleanup that is not represented by an `AutoCloseable` resource.

`java.util.logging` is the JDK's built-in logging API. Libraries should generally avoid configuring global logging; applications choose handlers, levels, and formats. Many production applications use third-party logging facades and implementations for richer integration. Use structured, useful context in logs, but never log passwords, access tokens, or sensitive personal data.

For diagnostics, the JDK includes tools such as `jcmd`, `jstack`, `jmap`, and Java Flight Recorder (JFR). Use profilers and measurements rather than guessing about performance. `assert` is useful for internal invariants during development but is not a substitute for validating external input; assertions may be disabled.

## 13. Data formats, security, and other APIs

- **Properties:** `java.util.Properties` supports simple key/value configuration, but has legacy encoding behavior in some loading APIs. Prefer explicit UTF-8 handling for text configuration where appropriate.
- **XML:** `javax.xml` packages provide XML parsing, transformation, and binding-related APIs. Harden parsers against external entity and resource access when processing untrusted XML.
- **Localization:** `Locale`, `ResourceBundle`, and formatting APIs support language- and region-specific behavior. Do not assume the default locale is appropriate for machine-readable formats.
- **Cryptography:** `java.security` and `javax.crypto` expose provider-based cryptographic primitives. Use established, high-level protocols and vetted libraries; do not invent algorithms, modes, or key-management schemes. Keep secrets out of source code and logs.
- **Environment and system properties:** `System.getenv` and `System.getProperty` expose process configuration. Validate values and avoid assuming a particular working directory or operating system.
- **Service loading:** `ServiceLoader` supports provider discovery through a service interface, useful for pluggable implementations.

The standard library offers building blocks, not necessarily complete application-level solutions. For example, cryptographic primitives do not by themselves make a secure protocol, and XML APIs do not guarantee safe parser configuration.

## 14. Common application patterns

### Parse, validate, then use

Convert raw strings at system boundaries into typed values. Report invalid input clearly and avoid passing unchecked data throughout the program. Distinguish missing data from malformed data.

### Keep I/O at the edges

Separate business rules from filesystem, network, and clock access. Pass dependencies (such as a `Clock` or an interface for persistence) into code that needs them. This makes behavior easier to test and reason about.

### Use immutable data where practical

Immutable values are easier to share and less prone to accidental changes. Records and unmodifiable collection factories help, but verify that nested fields are not mutable or exposed.

### Define resource ownership

The component that opens a stream, file, response body, or executor should normally close it. Use try-with-resources for closeable resources and make ownership clear in APIs.

### Make boundaries explicit

Specify charsets, locales, time zones, timeouts, numeric rounding, and error behavior. Defaults are convenient for local experiments but can vary across machines and deployments.

## 15. What the standard library does not include

Java's standard library is extensive, but many application capabilities come from external dependencies. In particular, the JDK does not provide a general-purpose JSON parser, a full database ORM, a web application framework, or a complete dependency-injection system. It does include JDBC interfaces for database access and foundational APIs such as HTTP, XML, logging, and cryptography. Select third-party libraries deliberately, keep dependencies maintained, and check licensing and security advisories.

## 16. Legacy APIs and migration guidance

“Legacy” does not always mean deprecated or unusable: many older APIs remain supported and are required for compatibility. For new code, prefer the modern alternatives below, and migrate deliberately rather than mechanically. Treat this as a review checklist, not an automatic replacement list: assess compatibility, behavior changes, and the API contract at each call site.

| Older approach | Prefer for new code | Notes |
|---|---|---|
| `Date` / `Calendar` | `java.time` (`Instant`, `LocalDate`, `ZonedDateTime`) | Bridge with `Date.from(instant)` and `date.toInstant()` when integrating old APIs. |
| `File` | `Path` and `Files` | Better composition, metadata, and filesystem operations; `File` remains useful at older API boundaries. |
| `URL` for constructing or parsing addresses | `URI`; use `HttpClient` for HTTP | `URL` is not a robust general-purpose URI builder. |
| `HttpURLConnection` | `java.net.http.HttpClient` (Java 11+) | Prefer for modern HTTP; legacy libraries may still require the older API. |
| `Vector`, `Stack`, `Hashtable` | `ArrayList`, `ArrayDeque`, `HashMap` or concurrent types | Select synchronization/concurrency behavior explicitly. |
| `StringBuffer` | `StringBuilder` | Use `StringBuffer` only when its synchronized legacy behavior is specifically needed. |
| `DataInputStream.readLine()` | `BufferedReader` with an explicit charset | `readLine()` is deprecated and has encoding limitations. |
| `Observable` / `Observer` | `java.util.concurrent.Flow` or a purpose-built event API | `Observable` is deprecated; choose based on backpressure and event semantics. |
| `java.util.Date` formatting / `SimpleDateFormat` | `DateTimeFormatter` | The old formatter is mutable and not thread-safe. |
| `java.util.Date` parsing and locale defaults | `java.time` plus explicit `Locale`/`ZoneId` | Avoid implicit machine defaults for stable formats. |
| `Thread.stop`, `suspend`, `resume` | interruption, cancellation, synchronization | Unsafe thread-control methods are deprecated; design cooperative cancellation. |
| `finalize()` for cleanup | try-with-resources / `AutoCloseable`; possibly `Cleaner` as a fallback | Finalization is deprecated for removal and nondeterministic. Never rely on it for timely resource release. |
| Native Java serialization for untrusted data | Explicit, validated formats and maintained parsers | Do not deserialize attacker-controlled object streams. |
| `System.getSecurityManager()`-based sandboxing | OS/container/process isolation and explicit permissions | The Security Manager is deprecated for removal; it is not a modern sandbox strategy. |
| `ThreadGroup` as a task-management mechanism | executors and structured task lifetimes | Thread groups are largely legacy infrastructure. |

Also distinguish old-but-valid from deprecated: `java.io`, JDBC, and many `java.util` APIs remain essential. Check `@Deprecated` documentation and release notes before replacing an API; a migration may change behavior, not just syntax.

## 17. Newer APIs and topics to explore

These are useful areas beyond the long-established core APIs, not a mandate to adopt every recent feature. Availability depends on JDK version; compile against and deploy on the same supported release line, and consult that release's documentation. Prefer finalized APIs for long-lived public interfaces; evaluate preview features behind explicit version and deployment policies.

- **Records (Java 16), sealed classes (Java 17), and pattern matching:** Records model data; sealed hierarchies constrain permitted subtypes. Modern `instanceof` patterns and switch patterns (final in Java 21) reduce boilerplate while preserving explicit type cases.
- **Text blocks (Java 15):** Multiline string literals make embedded SQL, JSON examples, and templates easier to read. They do not escape or validate embedded data; still use parameterized APIs for SQL and proper encoders for output.
- **Sequenced collections (Java 21):** `SequencedCollection`, `SequencedSet`, and `SequencedMap` provide common first/last and reverse-view operations for collections with encounter order. Explore them when APIs need to express ordering consistently.
- **Virtual threads (Java 21):** Lightweight threads are useful for blocking, thread-per-request workloads. Learn pinning considerations, cancellation, resource limits, and why CPU-bound tasks usually need bounded parallelism.
- **Foreign Function & Memory API (final in Java 22):** `java.lang.foreign` offers a safer, more structured way to access native memory and call native functions than JNI for many use cases. It is advanced; memory lifetimes and native interoperability still require care.
- **Stream gatherers (Java 24):** `Stream.gather` and the `Gatherer` API support custom intermediate stream operations. Useful for specialized windowing or stateful transformations; ordinary `map`/`filter`/collectors are simpler for common pipelines.
- **Class-File API (final in Java 24):** `java.lang.classfile` supports parsing, generating, and transforming class files without depending on third-party bytecode libraries. Explore for tooling, agents, and compiler-adjacent work.
- **Scoped values (final in Java 25):** A structured alternative to some uses of `ThreadLocal` for one-way context passing across call trees, including virtual-thread scenarios. Learn their lifetime and inheritance semantics before replacing existing context mechanisms.
- **Structured concurrency:** Explore the `StructuredTaskScope` APIs for treating related concurrent tasks as one unit with clear lifetime and cancellation. Its status has varied across releases and it has been preview/incubator in recent JDKs; verify the exact JDK status and enable preview features only intentionally.
- **Compact source files and instance main methods (Java 25):** Newer Java supports simpler entry points for small programs and teaching. These are convenience features; conventional classes remain important for libraries and larger applications.
- **JDK Flight Recorder and Mission Control:** Learn event recording and analysis for production diagnostics. JFR is built into the JDK; Mission Control availability/distribution may vary.
- **JEPs and release notes:** Follow Java Enhancement Proposals for context, but verify final API documentation. Preview and incubator APIs can change or disappear; avoid making them foundational without a clear version policy.

Some highly anticipated ideas are **not** standard-library APIs to assume: Java string templates were previewed and then withdrawn, and there is no built-in general-purpose JSON API. Verify the current JDK rather than relying on previews or proposals from older articles.

## 18. Testing, benchmarking, and performance

The JDK provides useful testing primitives but not a complete unit-testing framework. Assertions, ordinary test programs, and `java.util.concurrent` utilities can support tests; most projects use established external test frameworks for discovery, fixtures, and reporting. Keep tests deterministic by injecting dependencies such as `Clock`, random generators, and I/O abstractions. Test boundary cases: empty input, malformed data, time zones, interruption, and resource failures.

For microbenchmarks, use JMH (a separate project), not ad hoc loops or a single wall-clock measurement. The JVM uses just-in-time compilation, warmup, optimization, and garbage collection, so naive timings are misleading. Measure realistic workloads, profile before optimizing, and track allocation and latency as well as throughput. Use `System.nanoTime()` for simple elapsed-time measurements, but not as a replacement for a benchmark harness.

## 19. Database access and persistence

JDBC (`java.sql` and `javax.sql`) is the JDK's standard relational database interface. Use `DataSource` for connection acquisition where possible, parameterized `PreparedStatement` queries, and try-with-resources for connections, statements, and result sets. Close or return connections promptly; in applications, a maintained connection pool is commonly supplied externally.

```java
String sql = "SELECT name FROM users WHERE id = ?";
try (Connection connection = dataSource.getConnection();
     PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setLong(1, userId);
    try (ResultSet results = statement.executeQuery()) {
        if (results.next()) {
            String name = results.getString("name");
        }
    }
}
```

Use transactions where multiple operations must succeed or fail together, and define isolation and retry behavior with the database in mind. Never build SQL by concatenating untrusted input. JDBC does not supply a database driver, schema migration system, or ORM; obtain drivers and higher-level tools separately.

## 20. Command-line tools and runtime packaging

The JDK includes tools for the development lifecycle: `javac` compiles, `java` launches, `jar` packages, `javadoc` generates API docs, and tools such as `jshell` support exploration. `jdeps` analyzes dependencies and `jlink` can assemble a custom runtime image from modular applications. `jpackage` can create platform-specific application bundles, subject to platform tooling and packaging constraints.

For small scripts, `java SourceFile.java` (Java 11+) launches a source file directly; Java 25 also adds compact source files and instance main methods. These are useful for experiments and simple programs, not a replacement for a build, test, and dependency-management workflow in larger projects. Use a build tool such as Maven or Gradle when the application needs repeatable builds, dependency resolution, or test automation; these are not part of the JDK.

## 21. Compatibility, support, and API boundaries

The JDK contains supported public APIs as well as internal implementation details. Do not depend on `sun.*`, `com.sun.*` internals, or reflective access to non-exported JDK internals: encapsulation can prevent access and implementation details can change. Use documented public APIs and supported service-provider interfaces.

Check the minimum runtime version required by your users and dependencies. `--release` controls the language/API target at compile time; test on the actual target runtime as well. Preview features require explicit compiler and runtime flags and are not a stable compatibility promise. Review release notes for behavioral changes, removed components, security updates, and defaults that may affect deployment.

For libraries, document the minimum Java version and avoid exposing newer JDK types in public signatures if consumers must run on older versions. For applications, keep the JDK patched and use a maintained distribution with a clear support policy. “LTS” describes a release support designation, not an automatic guarantee that every vendor provides the same support duration.

## 22. Learning and reference resources

1. Start with `java.lang`, collections, exceptions, and basic I/O.
2. Learn `java.time`, `Path`/`Files`, and `HttpClient` for common application work.
3. Study generics, streams, and concurrency when a real use case calls for them.
4. Read the official JDK API documentation for the JDK you use; verify since-which-version and behavior details.
5. Compile with the intended release level (for example, `javac --release 21 ...`) and run tests on the target runtime.

This README is a conceptual map, not a replacement for API contracts. Consult the official Java API documentation and the Java Language Specification for precise guarantees.
