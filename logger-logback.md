The chronicle-logger-logback module provides four appender for Logback targeting Chronicle as underlying persistence framework:

  * BinaryIndexedChronicleAppender
  * TextIndexedChronicleAppender
  * BinaryVanillaChronicleAppender
  * TextVanillaChronicleAppender


### Configuration

* BinaryIndexedChronicleAppender

  This appender writes log entries to an IndexedChronicle as binary
  
  ```xml
  <appender name  = "BinaryIndexedAppender"
            class = "net.openhft.chronicle.logger.logback.BinaryIndexedChronicleAppender">
      
      <!-- Path used by the underlying IndexedChronicle -->
      <path>${java.io.tmpdir}/BinaryIndexedAppender</path>

      <!-- Format or serialise log arguments, default false -->
      <formatMessage>false</formatMessage>

      <!--
      Configure the underlying IndexedChronicle, for a list of the options have
      a look at net.openhft.chronicle.ChronicleConfig 
      -->
      <chronicleConfig>
          <indexFileCapacity>128</indexFileCapacity>
      </chronicleConfig>
  </appender>
  ```

* TextIndexedChronicleAppender

  This appender writes log entries to an IndexedChronicle as text

  ```xml
  <appender name  = "TextIndexedAppender"
            class = "net.openhft.chronicle.logger.logback.TextIndexedChronicleAppender">
      
      <!-- Path used by the underlying IndexedChronicle -->
      <path>${java.io.tmpdir}/TextIndexedAppender</path>

      <!--
      Configure the underlying IndexedChronicle, for a list of the options have
      a look at net.openhft.chronicle.ChronicleConfig 
      -->
      <chronicleConfig>
          <indexFileCapacity>128</indexFileCapacity>
      </chronicleConfig>
  </appender>
  ```

* BinaryVanillaChronicleAppender

  This appender writes log entries to a VanillaChronicle as binary

  ```xml
  <appender name  = "BinaryVanillaAppender"
            class = "net.openhft.chronicle.logger.logback.BinaryVanillaChronicleAppender">

      <!-- Path used by the underlying VanillaChronicle -->
      <path>${java.io.tmpdir}/BinaryVanillaAppender</path>

      <!-- Format or serialise log arguments, default false -->
      <formatMessage>false</formatMessage>

      <!--
      Configure the underlying VanillaChronicle, for a list of the options have
      a look at net.openhft.chronicle.VanillaChronicleConfig 
      -->
      <chronicleConfig>
          <dataCacheCapacity>128</dataCacheCapacity>
      </chronicleConfig>
  </appender>
  ```

* TextVanillaChronicleAppender

  This appender writes log entries to a VanillaChronicle as text

  ```xml
  <appender name  = "TextVanillaAppender"
            class = "net.openhft.chronicle.logger.logback.TextVanillaChronicleAppender">
      
      <!-- Path used by the underlying VanillaChronicle -->
      <path>${java.io.tmpdir}/TextVanillaAppender</path>

      <!--
      Configure the underlying VanillaChronicle, for a list of the options have
      a look at net.openhft.chronicle.VanillaChronicleConfig 
      -->
      <chronicleConfig>
          <dataCacheCapacity>128</dataCacheCapacity>
      </chronicleConfig>

  </appender>
  ```