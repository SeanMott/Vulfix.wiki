The Debug Logger allows you to create a logger for Vulkan data. A Logging method will have to be made as it does not provide one.
## Vulfix_DebugLogger_CreateInfo struct
```c
//what kinds of messages should be recived
VkDebugUtilsMessageSeverityFlagsEXT messageSeverity;
VkDebugUtilsMessageTypeFlagsEXT messageType;

//flags
VkDebugUtilsMessengerCreateFlagsEXT flags;

//the method the user writes to handle logging
PFN_vkDebugUtilsMessengerCallbackEXT debugLogCallback;

//data pointers
const void* pNext;
void* pUserData;

//allocators
const VkAllocationCallbacks* allocator;
const VkAllocationCallbacks* deallocator;
```
## Vulfix_DebugLogger struct
```c
VkDebugUtilsMessengerEXT debugLogger;
const VkAllocationCallbacks* deallocator;
```
## Vulfix_DLogger_MsgType enum
This enum is the same as the VkDebugUtilsMessageTypeFlagBitsEXT but just a shorter and clearer name
```c
Vulfix_MsgType_General = 0x00000001, //general info should be logged
Vulfix_MsgType_Error = 0x00000002, //a error message should be logged
Vulfix_MsgType_Performance = 0x00000004, //logs when Vulkan isn't used optimally
Vulfix_MsgType_All = Vulfix_MsgType_General | Vulfix_MsgType_Error | Vulfix_MsgType_Performance
```
## Vulfix_DLogger_MsgSeverity enum
This enum is the same as the VkDebugUtilsMessageSeverityFlagBitsEXT but just a shorter and clearer name
```c
Vulfix_MsgSev_DriverLoaderLevel = 0x00000001, //logs messages from the driver, layer, and Vulkan loader level
Vulfix_MsgSev_Info = 0x00000010, //logs data from resources
Vulfix_MsgSev_Warning = 0x00000100, //any warnings Vulkan may spit out such as using unmapped memory for textures or errors in shader compile
Vulfix_MsgSev_Error = 0x00001000, //logs Vulkan errors, misused GPU calls or something related to the speciifcation
Vulfix_MsgSev_All = Vulfix_MsgSev_DriverLoaderLevel | Vulfix_MsgSev_Info | Vulfix_MsgSev_Warning | Vulfix_MsgSev_Error
```
## Methods
### PFN_vkCreateDebugUtilsMessengerEXT Vulfix_DLogger_GetCreateFunc(VkInstance instance) <br>
Return: PFN_vkCreateDebugUtilsMessengerEXT || this is the function pointer to the Create Debug Logger method that is needed. <br>
<br>
Params: VkInstance || This is the raw Vulkan instance handle. It can be retrived from within the Vulfix_Instance struct. <br>
<br>
Function: Validation Layers are not built directly into Vulkan. This method grabs the function pointer function for creating the Debug Logger for layer callbacks. <br>
<br>

### PFN_vkDestroyDebugUtilsMessengerEXT Vulfix_DLogger_GetDestroyFunc(VkInstance instance) <br>
Return: PFN_vkDestroyDebugUtilsMessengerEXT || this is the function pointer to the Destroy Debug Logger method that is needed. <br>
<br>
Params: VkInstance || This is the raw Vulkan instance handle. It can be retrived from within the Vulfix_Instance struct. <br>
<br>
Function: Validation Layers are not built directly into Vulkan. This method grabs the function pointer function for destroying the Debug Logger used for layer callbacks. <br>
<br>

### void Vulfix_DLogger_InitVulkanCreateInfo(VkDebugUtilsMessengerCreateInfoEXT* vulkanLoggerCreateInfo) <br>
Return: void <br>
<br>
Params: VkDebugUtilsMessengerCreateInfoEXT* || this is a pointer to a raw Vulkan debug logger create info struct, you wish to zero out. <br>
<br>
Function: This will zero out a raw Vulkan debug logger create info struct. This can be used if you want to make a Debug Logger without Vulfix. If making a Debug Logger via Vulfix use \"Vulfix_DLogger_InitCreateInfo\" to zero out a \"Vulfix_DebugLogger_CreateInfo\". <br>
<br>

### void Vulfix_DLogger_InitCreateInfo(Vulfix_DebugLogger_CreateInfo* info) <br>
Return: void <br>
<br>
Params: Vulfix_DebugLogger_CreateInfo* || The Create Info you wish to zero out. <br>
<br>
Function: Zeros out a Vulfix Debug Logger Create Info. If you wish to make a Debug Logger without Vulfix use \"Vulfix_DLogger_InitVulkanCreateInfo\". It defaults the message type and severity to All.<br>
<br>

### Vulfix_DebugLogger* Vulfix_DLogger_Create(VkInstance instance, Vulfix_DebugLogger_CreateInfo* info) <br>
Return: Vulfix_DebugLogger* || The Vulfix Debug Logger that was created. <br>
<br>
Params: VkInstance || The raw Vulkan instance handle, it can be found inside the Vulfix_Instance. <br>
<br>
Params: Vulfix_DebugLogger_CreateInfo* || The Vulfix Create Info you wish to use to make the logger. <br>
<br>
Function: Creates a Debug Logger that will log message callbacks from the validation layers. <br>
<br>

### void Vulfix_DLogger_Destroy(VkInstance instance, Vulfix_DebugLogger* info) <br>
Return: void <br>
<br>
Params: VkInstance || The raw Vulkan instance handle, it can be found inside the Vulfix_Instance. <br>
<br>
Params: Vulfix_DebugLogger* || A pointer to a Vulfix Debug Logger you wish to destroy. <br>
<br>
Function: Destroys a Vulfix Debug Logger. Will free the logger and deallocator pointer. Will VK_NULL_HANDLE the internal Vulkan debug logger handle. <br>