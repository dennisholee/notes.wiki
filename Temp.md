Objectives:

To create a reusable logging utility in Java that decouples log message content from code by storing templates in a properties file, enabling easy maintenance and internationalization.
To support parameterized logging where dynamic values (parameters) are substituted into message templates for context-specific logs.
To integrate seamlessly with a standard logging framework like SLF4J, ensuring the utility handles message retrieval, formatting, and logging in a single, efficient call.
To implement local caching of the properties file to improve performance by minimizing repeated file I/O operations, ensuring thread-safety and efficiency.
To promote best practices such as external configuration, error handling for missing keys, caching for optimization, and flexibility for different log levels.

Requirements:

The utility must accept a message key (string) and an array of parameters (objects) as input.
Messages must be loaded from a properties file (e.g., messages.properties) using Java's Properties or ResourceBundle class.
Implement local caching (e.g., using a static volatile Properties instance or a cache like ConcurrentHashMap) to load the properties file only once or on demand, with lazy initialization and thread-safety (e.g., via double-checked locking or singleton pattern).
Message templates in the properties file should use placeholders compatible with MessageFormat or String.format (e.g., "{0} failed with error {1}").
The utility should format the retrieved message by substituting parameters and handle cases where the key is missing (e.g., log a default error message).
Logging should be performed via SLF4J's Logger interface, supporting levels like INFO, WARN, ERROR, etc.
The solution must be thread-safe and efficient, with caching to avoid repeated file loading; refresh mechanisms (e.g., for development) can be optional.
Assume standard Java libraries and SLF4J; no additional dependencies required for core functionality, though caching could leverage java.util.concurrent if needed.


```
@startuml
title Sequence Diagram: Java Logging Utility with Properties File, Local Caching, and SLF4J

participant Client as "Client Code"
participant Utility as "LoggingUtility"
participant Cache as "Local Cache"  
participant Loader as "Properties Loader" 
participant Formatter as "MessageFormat"
participant Logger as "SLF4J Logger"

== Bootstrap Log Utility ==
Client -> Utility: log(key: String, level: LogLevel, params: Object[])
activate Utility

Utility -> Cache: getProperties()  
activate Cache

alt Cache hit
    Cache --> Utility: cachedProperties: Properties
else Cache miss
    Cache --> Utility: null
    Utility -> Loader: loadFromFile()  // Load properties from file
    activate Loader
    Loader --> Utility: loadedProperties: Properties
    deactivate Loader
    Utility -> Cache: store(loadedProperties)  // Cache the loaded properties
    activate Cache
    Cache --> Utility: acknowledgment (void)
    deactivate Cache
    note over Utility: Use loadedProperties for this call
end

deactivate Cache

Utility -> Utility: properties = cached or loaded Properties

== Logging ==

Utility -> Utility: getProperty(key) from properties
alt Key found
    Utility --> Utility: messageTemplate: String
else Key not found
    Utility --> Utility: defaultErrorMessage: String
end

Utility -> Formatter: format(messageTemplate, params)
activate Formatter
Formatter --> Utility: formattedMessage: String
deactivate Formatter

Utility -> Logger: log(level, formattedMessage)  // e.g., logger.info(formattedMessage)
activate Logger
Logger --> Utility: Acknowledgment (void)
deactivate Logger

Utility --> Client: void (logging complete)
deactivate Utility

@enduml
```