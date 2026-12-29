Memoryfilesystem JUnit Provider [![Build Status](https://github.com/marschall/memoryfilesystem-junit-provider/actions/workflows/maven.yml/badge.svg?branch=master)](https://github.com/marschall/memoryfilesystem-junit-provider/actions?query=branch%3Amaster) [![Maven Central](https://img.shields.io/maven-central/v/com.github.marschall/memoryfilesystem-junit-provider?color=31c653&label=maven%20central)](https://central.sonatype.com/artifact/com.github.marschall/memoryfilesystem-junit-provider)  [![Javadocs](https://www.javadoc.io/badge/com.github.marschall/memoryfilesystem-junit-provider.svg)](https://www.javadoc.io/doc/com.github.marschall/memoryfilesystem-junit-provider) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/marschall/memoryfilesystem-junit-provider/badge)](https://scorecard.dev/viewer/?uri=github.com/marschall/memoryfilesystem-junit-provider)
===============================

A memoryfilesystem based [@TempDir](https://docs.junit.org/current/api/org.junit.jupiter.api/org/junit/jupiter/api/io/TempDir.html) provider for JUnit 5.10+.

Only `Path` is supported, `File` can not be supported.

- versions 3.x are for JUnit 6 and require Java 17
- versions 2.x are for JUnit 6 and require Java 17
- version 1.x are for Junit 5 and require Java 8

Usage
-----

```xml
<dependency>
  <groupId>com.github.marschall</groupId>
  <artifactId>memoryfilesystem-junit-provider</artifactId>
  <version>3.0.0</version>
  <scope>test</scope>
</dependency>
```

You can either change individual elements annoated with `@TempDir` to use memoryfilesystem by use of the `factory` annotation value.

```java
class SomeTests {

  @TempDir(factory = MemoryFileSystemTempDirFactory.class)
  Path tempDirectory;

  @Test
  void someTest() {
    Path input = Files.createFile(this.tempDirectory.resolve("input.txt"));
    // test code
  }

}

```

Alternatively you can also use the `@MemoryTempDir` meta-annotation.

```java
class SomeTests {

  @MemoryTempDir
  Path tempDirectory;

  @Test
  void someTest() {
    Path input = Files.createFile(this.tempDirectory.resolve("input.txt"));
    // test code
  }

}

```

Global Configuration
--------------------

You can also make all elements annoated with `@TempDir` to use memoryfilesystem by use of the [junit.jupiter.tempdir.factory.default](https://docs.junit.org/current/api/org.junit.jupiter.api/org/junit/jupiter/api/io/TempDir.html#DEFAULT_FACTORY_PROPERTY_NAME) configuration property.

```properties
junit.jupiter.tempdir.factory.default=com.github.marschall.memoryfilesystem.junit.MemoryFileSystemTempDirFactory
```

