To configure this sl4j binding you need to specify the location of a properties files via system properties:
```
-Dslf4j.chronicle.properties=${pathOfYourPropertiesFile}
```

The following properties are supported to configure the behavior of the logger:

 **Property** | **Description**                          | **Values**                       | **Per-Logger**
--------------|------------------------------------------|----------------------------------|----------------
type          | the type of the underlying Chronicle     | indexed, vanilla                 | no
path          | the base directory of a Chronicle        |                                  | yes
level         | the default log level                    | trace, debug, info, warn, error  | yes
append        |                                          | true, false                      | yes (if a specific path is defined)
format        | write log as text or binary              | binary, text                     | yes (if a specific path is defined)
binaryFormat  | format or serialize log arguments        | formatted, serialized            | no
dateFormat    | the date format for text loggers         |                                  | no 

The default configuration needs slf4j.chronicle as prefix but you can set per-logger settings using slf4j.chronicle.logger as prefix, here an example:

```properties
# default
slf4j.chronicle.base                  = ${java.io.tmpdir}/chronicle/${today}/${pid}

# logger : root
slf4j.chronicle.type                  = vanilla
slf4j.chronicle.path                  = ${slf4j.chronicle.base}/main
slf4j.chronicle.level                 = debug
slf4j.chronicle.shortName             = false
slf4j.chronicle.append                = false
slf4j.chronicle.format                = binary
slf4j.chronicle.binaryFormat          = formatted

# logger : L1 (binary)
slf4j.chronicle.logger.L1.path        = ${slf4j.chronicle.base}/L1
slf4j.chronicle.logger.L1.level       = info

# logger : T1 (text)
slf4j.chronicle.logger.T1.path        = ${slf4j.chronicle.base}/T1
slf4j.chronicle.logger.T1.level       = debug
slf4j.chronicle.logger.T1.format      = text
slf4j.chronicle.logger.T1.dateFormat  = yyyyMMdd-HHmmss-S
```


The configuration of chronicle-slf4j supports variable interpolation where the variables are replaced with the corresponding values from the same configuration file, the system properties and from some predefined values. System properties have the precedence in placeholder replacement so one can override a value via system properties.

Predefined values are:
  * pid which will replaced by the process id
  * today which will be replaced by the current date (yyyyMMdd)


By default the underlying Chronicle is set up using the default configuration but you can tweak it via slf4j.chronicle.config prefix where the name after the prefix should be the name of the related ChronicleConfig or VanillaChronicleConfig setter (depending of the value set for slf4j.chronicle.type) i.e:

```properties
slf4j.chronicle.config.type              = DEFAULT
slf4j.chronicle.config.indexFileCapacity = 128
slf4j.chronicle.config.dataBlockSize     = 256
slf4j.chronicle.config.synchronousMode   = true
```

The only exception is the property slf4j.chronicle.config.type which does not have any related setter in ChronicleConfig or VanillaChronicleConfig but is a special property that define the configuration to start from and if omitted DEFAULT is used.

###Notes
  * Loggers are not hierarchical grouped so my.domain.package.MyClass1 and my.domain are two distinct entities.
  * The _path_ is used to track the underlying Chronicle so two loggers configured with the same _path_ will share the same Chronicle  