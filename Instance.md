The Vulfix Instance allows you to create a Vulkan instance

## Vulfix_Instance_CreateInfo struct
```c
//tells it to enable the layers or not
bool enableDebugger;

//application info
uint32_t applicationVersion, engineVersion, apiVersion;

//instance info
VkInstanceCreateFlags flags;
uint32_t layerCount, extensionCount;
const char** layerNames;
const char** extensionNames;

//names
const char* appName;
const char* engineName;

//next pointers
const void* applicationPNext;
const void* instancePNext;

//allocators
const VkAllocationCallbacks* allocator;
const VkAllocationCallbacks* deallocator;
```

## Vulfix_Instance struct
```c
VkInstance instance;
const VkAllocationCallbacks* deallocator;
bool debuggerIsEnabled;
```

## Methods
### void Vulfix_Instance_InitCreateInfo(Vulfix_Instance_CreateInfo* info)
Return: void <br>
<br>
Params: Vulfix_Instance_CreateInfo* info || The Create Info you wish to write data into <br>
<br>
Function: NULLS the pointers in the info struct. Will set the app name to "Vulfix App". Engine name is set to "None". Also sets the version for Vulkan, check the C file for specifics as the default may change over time. You can set theses values before creation but pass it through here to zero it out. <br>

### Vulfix_Instance* Vulfix_Instance_Create(Vulfix_Instance_CreateInfo* info)
Return: Vulfix_Instance* || The instance struct <br>
<br>
Params: Vulfix_Instance_CreateInfo* || The info used to create the instance <br>
<br>
Function: Makes the Vulkan instance, loads required extensions and any you set. Also handles layers and they can be turned off and on here. It will create a Vulkan Debug Logger if debug is enabled. This logger will be used to log object creation for this instance. You will still have to make your own Vulfix or Vulkan Debug Logger. If debug is enabled it will push the VK_EXT_DEBUG_UTILS_EXTENSION_NAME to the extensions on it's own.
<br>

### void Vulfix_Instance_Destroy(Vulfix_Instance* instance)
Return: void <br>
<br>
Params: Vulfix_Instance* || the instance you wish to destroy <br>
<br>
Function: Destroys the Vulkan instance. It will also free the instance pointer, Null_Vulkan_Handle the internal instance handle, and NULL the deallocator.