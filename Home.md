Vulfix Run down <br>
<br>
Vulfix is the Vulkan specific version of Gwafix. It is still in early stages and the API is being worked on.
## Naming
All structs, methods, enums, ect have Vulfix as the start of their names. Objects have Vulfix then their type.
```c
//the Instance.h is about creating a Vulkan Instance
Vulfix_Instance

//the DebugLogger.h is about creating a Vulkan Logger
Vulfix_DebugLogger

```
All Objects will have a Create Info, Create Infos and enums will have the type or a shortened version before their name
```c

//the debug logger create info
Vulfix_DebugLogger_CreateInfo

//the debug logger message enums
Vulfix_DLogger_MsgSeverity
Vulfix_DLogger_MsgType

```