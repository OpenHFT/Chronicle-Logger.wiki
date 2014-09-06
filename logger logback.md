logger-logback

  * BinaryIndexedChronicleAppender

```xml
<appender name  = "BinaryIndexedAppender"
          class = "net.openhft.chronicle.logger.logback.BinaryIndexedChronicleAppender">
    <path>${java.io.tmpdir}/BinaryIndexedAppender</path>
    <formatMessage>false</formatMessage>
    <includeCallerData>false</includeCallerData>
    <includeMappedDiagnosticContext>false</includeMappedDiagnosticContext>

    <chronicleConfig>
        <indexFileCapacity>128</indexFileCapacity>
    </chronicleConfig>

</appender>
```

  * TextIndexedChronicleAppender

```xml
<appender name  = "TextIndexedAppender"
          class = "net.openhft.chronicle.logger.logback.TextIndexedChronicleAppender">
    <path>${java.io.tmpdir}/TextIndexedAppender</path>

    <chronicleConfig>
        <indexFileCapacity>128</indexFileCapacity>
    </chronicleConfig>

</appender>
```

  * BinaryVanillaChronicleAppender

```xml
<appender name  = "BinaryVanillaAppender"
          class = "net.openhft.chronicle.logger.logback.BinaryVanillaChronicleAppender">
    <path>${java.io.tmpdir}/BinaryVanillaAppender</path>
    <formatMessage>false</formatMessage>
    <includeCallerData>false</includeCallerData>
    <includeMappedDiagnosticContext>false</includeMappedDiagnosticContext>

    <chronicleConfig>
        <dataCacheCapacity>128</dataCacheCapacity>
    </chronicleConfig>

</appender>
```

  * TextVanillaChronicleAppender
```xml
<appender name  = "TextVanillaAppender"
          class = "net.openhft.chronicle.logger.logback.TextVanillaChronicleAppender">
    <path>${java.io.tmpdir}/TextVanillaAppender</path>

    <chronicleConfig>
        <dataCacheCapacity>128</dataCacheCapacity>
    </chronicleConfig>

</appender>
```