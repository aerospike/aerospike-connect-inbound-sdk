# Aerospike Connect Inbound SDK

SDK for building message transformer or plugins for
[Aerospike inbound connectors](https://www.aerospike.com/docs/connect/index.html).

## Java version compatibility

| SDK Version   | Minimum Java Version |
|---------------|----------------------|
| <= 1.3.2      | 8                    |
| 1.4.x         | 11                   |
| 2.0.0+        | 17                   |

## Usage

Add a dependency to com.aerospike:aerospike-connect-inbound-sdk.

### Maven

```xml

<dependency>
    <groupId>com.aerospike</groupId>
    <artifactId>aerospike-connect-inbound-sdk</artifactId>
    <version>1.4.4</version>
</dependency>
```

See this example [pom.xml](examples/kafka/pom.xml).

### Gradle

#### Kotlin DSL

```kotlin
dependencies {
    api("com.aerospike:aerospike-connect-inbound-sdk:1.4.4")
}
```

#### Groovy

```groovy
dependencies {
    api "com.aerospike:aerospike-connect-inbound-sdk:1.4.4"
}
```

## Releasing

Development lands on `master` via squash-merge. Tag `X.Y.Z-N` from any branch
for a DEV try-out. For QE, tag `-N` from `master` and promote. If QE rejects,
fix forward on `master` and tag a new N. After certification, tag GA
(`X.Y.Z`) at the same commit as that `-N`. See
[docs/releasing.md](docs/releasing.md).
