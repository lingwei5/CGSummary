# Vulkan 学习笔记

![alt text](<Vulkan Objects.png>)
instance 与 physicaldevice 直接交互，physicaldevice 与 device 交互，所以 device 的 create / destroy 没有 instance 参数。

每个对象都按同一条线索梳理：**有哪些性质、需要哪些信息、用到哪些 API（创建、赋值、使用、销毁）**。

## Vulkan 与 OpenGL 对比

1. reduces driver overhead by allowing programmers to clearly specify their intent using a more verbose API（显式声明、驱动开销更低）
2. allows multiple threads to create and submit commands in parallel（通过类似 osg 的 operation queue 实现）
3. reduce inconsistencies in shader compilation by switching to a standardized byte code format with a single compiler（SPIR-V）
4. acknowledges the general purpose processing capabilities of modern graphics cards by unifying the graphics and compute functionality into a single API

## 章节结构（对齐 vulkan-tutorial.com/en）

- Drawing a triangle
  - Setup（Base code / Instance / Validation layers / Physical devices and queue families / Logical device and queues）
  - Presentation（Window surface / Swap chain / Image views）
  - Graphics pipeline（Introduction / Shader modules / Fixed functions / Render passes / Conclusion）
  - Drawing（Framebuffers / Command buffers / Rendering and presentation）
  - Frames in flight
  - Swap chain recreation
- Vertex buffers（Vertex input description / Vertex buffer creation / Staging buffer / Index buffer）
- Uniform buffers（Descriptor set layout / Descriptor sets）
- Texture mapping（Images / Image views / Samplers / Combined image sampler）
- Depth buffering
- Loading models
- Generating mipmaps
- Multisampling
- Compute shader
- 附录：Object Model、名词术语与概念解析

layer name在develop doc,就是个字符串"VK_LAYER_KHRONOS_validation"
extension的name是在头文件里有的，_EXTENSION_NAME,也是个字符串

layer(instance) VK_EXT_surface
extension (instance device)提供了api 结构体 标志位等构成的某种能力
feature 一开始只有VkPhysicalDeviceFeatures下的几个bool值，小驼峰形式，后来变成pNext链

vulkan的pipeline是baked immutable烘焙死了，不会变，只有DynamicState指定的状态可以运行时改变

createinfo里的flag在填充某些功能时挺有用，如创建一signaled的Fence VK_FENCE_CREATE_SIGNALED_BIT
其实就是给驱动添加了一些额外信息帮助更好的创建资源，在buffer创建上很明显，可以通过flag指定用途 存储类型等

present engine 硬件相关的模块 尤其是相互没有关系 可并行的模块

## 贯穿全局的基础：所有权与 Handle（FAQ 补充，先读这一节）

### 所有权铁律：谁创建，谁销毁

> 一个对象的生命周期绑定在“创建它的那个调用/对象”上：由你显式 `vkCreate*` / `vkAllocate*` 出来的，你显式 `vkDestroy*` / `vkFree*`；通过 `vkGet*` / `vkEnumerate*` 拿到的 handle 归父对象所有，你不要销毁。

| API 形态 | 谁负责销毁 | 例子 |
|---|---|---|
| `vkCreate*` / `vkAllocate*` | **你**，配对 `vkDestroy*` / `vkFree*` | `VkBuffer`、`VkImage`、`VkImageView`、`VkPipeline`、`VkDeviceMemory`、`VkCommandPool` |
| `vkGet*` / `vkEnumerate*` | **父对象**，你只借用 | `vkGetSwapchainImagesKHR` 拿到的 `VkImage`、`vkGetDeviceQueue` 拿到的 `VkQueue`、`vkEnumeratePhysicalDevices` 拿到的 `VkPhysicalDevice` |

- **口诀**：`Create`/`Allocate` → 要 `Destroy`/`Free`；`Get`/`Enumerate` → 借来的，别销毁。
- **Swapchain image 的特别之处**：handle 随 swapchain 自动回收，背后的显存也由驱动管理（拿到时已经绑好内存），你既不能 destroy 它也不能 `vkBindImageMemory`。但你为它创建的 `VkImageView` 是你 `vkCreateImageView` 出来的，**必须自己 `vkDestroyImageView`**。
- **普通 Image 相反**：`vkCreateImage` 只是个“壳”，还要 `vkAllocateMemory` + `vkBindImageMemory`，销毁时先 `vkDestroyImage` 再 `vkFreeMemory`（且要确保不再被 GPU 使用）。

对象父子层级与销毁顺序（先子后父，Vulkan 不替你拓扑排序）：

```text
VkInstance
  └── VkPhysicalDevice (Get，自动)
        └── VkDevice
              ├── VkQueue (Get，自动)
              ├── VkSwapchainKHR (Create → Destroy，手动)
              │     └── VkImage (Get，自动，随 swapchain)
              │           └── VkImageView (Create → Destroy，手动)
              ├── VkImage / VkBuffer (Create → Destroy，手动)
              │     └── VkDeviceMemory (Allocate → Free，手动)
              └── VkCommandPool (Create → Destroy，手动)
                    └── VkCommandBuffer (Allocate → Free，手动)
```

- 销毁顺序典型规则：先 destroy framebuffer → imageView → swapchain → device；command buffer 先于 pool；device 之前销毁 device 级对象，device 之后销毁 surface，最后 instance。
- 不确定时靠三个依据：API 动词（Create/Get）、spec 的对象生命周期说明、validation layer 的泄漏/无效 handle 报告。

### Dispatchable 与 Non-dispatchable Handle

| | Dispatchable | Non-dispatchable |
|---|---|---|
| 例子 | `VkInstance`、`VkPhysicalDevice`、`VkDevice`、`VkQueue`、`VkCommandBuffer`（共 5 种） | `VkImage`、`VkBuffer`、`VkPipeline`、`VkSemaphore`、`VkSwapchainKHR` 等几十种 |
| 是否必须指向可读内存 | **必须**（loader 要读它拿到 dispatch table） | 不必 |
| 64 位平台类型 | `struct VkXxx_T*`（不完整类型） | 同样定义为 `struct VkXxx_T*`，但可被实现当作不透明 64 位值 |
| 32 位平台类型 | 指针 | `uint64_t` |

- 规范不保证 non-dispatchable handle 是真实地址：可能是驱动内部结构指针、句柄表索引、内核对象 ID 等，**解释由实现定义**。
- 64 位统一用指针类型/8 字节，保证 ABI 一致，并让 `VkImage`、`VkBuffer` 成为不同类型（C++ 类型安全）。
- **为什么可以不是真地址**：loader 靠每次调用的第一个 dispatchable 参数（instance 或 device）找到驱动 dispatch table 转发；不需要解引用 non-dispatchable handle。
- 应用侧不能解引用、不能推断其值，只能原样传回；用 `VK_NULL_HANDLE`（0）表示无效，可用 `vkSetDebugUtilsObjectNameEXT` 起名字方便 RenderDoc 等工具查看。

---

# Drawing a triangle

## Setup

### Base code

- 初始化 GLFW，创建窗口并检测扩展支持；随后依次创建 Instance、Surface、Physical Device、Logical Device、Swapchain、Render Pass、Graphics Pipeline、Command Pool/Buffers、同步对象，最后进入帧循环并在退出时按逆序清理。
- Vulkan 对象创建失败通常返回 `VkResult`，教程常用 `VK_CHECK` / `assert(result == VK_SUCCESS)`。

### Instance

`VkInstance` 是应用与 Vulkan 之间的连接起点，是进程级共享状态（applications、instance layers、instance extensions）。

- `VkInstanceCreateInfo`：
  - `applicationInfo`（`VkApplicationInfo`：应用名、引擎名、apiVersion）
  - `enabledLayerCount` / `ppEnabledLayerNames`：启用的 instance layer（如验证层）
  - `enabledExtensionCount` / `ppEnabledExtensionNames`：启用的 instance extension
  - `pNext`：可挂 `VkDebugUtilsMessengerCreateInfoEXT`，使 instance 创建/销毁阶段的调试信息也能收到
- API：`vkCreateInstance`、`vkDestroyInstance`
- 一个 VkInstance 可枚举和使用多个物理设备。
- 注意：`vkDestroyInstance` 前应销毁所有 device，且 surface 等 instance 级对象也要先销毁。

#### VkDebugUtilsMessengerEXT

- 用于接收 validation layer 消息的自定义回调。
- `VkDebugUtilsMessengerCreateInfoEXT`：`messageSeverity`、`messageType`、`pfnUserCallback`、`pUserData`。
- `vkCreateDebugUtilsMessengerEXT`、`vkDestroyDebugUtilsMessengerEXT` 是扩展函数，需要显式加载：

```cpp
auto func = (PFN_vkDestroyDebugUtilsMessengerEXT)
    vkGetInstanceProcAddr(instance, "vkDestroyDebugUtilsMessengerEXT");
```

### Validation layers

- **Layer**：可插入的中间件/hook，在 Vulkan 调用链中注入额外代码，主要干活在开发阶段：参数校验、对象生命周期检查、线程安全检查、API 转储等。常用 `VK_LAYER_KHRONOS_validation`。
- 启用前用 `vkEnumerateInstanceLayerProperties` 查询可用层；在 `vkCreateInstance` 时传入。
- 现代 Vulkan 中 **layer 只有 instance 级**（device layer 已废弃，`vkEnumerateDeviceLayerProperties` 属于已废弃的旧接口，不要再用）；**extension 分 instance 级和 device 级**。
- 验证层需要 `VK_EXT_debug_utils` 扩展 + 调试 messenger 才能输出消息；validation layer 在 debug 构建启用、release 关闭。

### Physical devices and queue families

#### VkPhysicalDevice 与查询 API

VkPhysicalDevice 是只读的“能力目录”，代表一块具体 GPU，创建 instance 后枚举：

- `vkEnumeratePhysicalDevices`
- `vkGetPhysicalDeviceQueueFamilyProperties`（RTX 3050 实测有 6 个 queue family）
- `vkGetPhysicalDeviceFeatures` / `vkGetPhysicalDeviceFeatures2`
- `vkGetPhysicalDeviceProperties`
- `vkGetPhysicalDeviceMemoryProperties`
- `vkEnumerateDeviceExtensionProperties`
- `vkGetPhysicalDeviceSurfaceSupportKHR`、`vkGetPhysicalDeviceSurfaceCapabilitiesKHR`、`vkGetPhysicalDeviceSurfaceFormatsKHR`、`vkGetPhysicalDeviceSurfacePresentModesKHR`（presentation 需要）
- 新的 Vulkan 版本/扩展通常通过 `VkPhysicalDeviceFeatures2` 的 `pNext` 链查询结构化能力（如 `VkPhysicalDeviceVulkan11Features`、`VkPhysicalDeviceVulkan12Features`、`VkPhysicalDeviceVulkan13Features`、`VkPhysicalDeviceExtendedDynamicStateFeaturesEXT` 等）。

#### VkPhysicalDeviceType：显卡类型 独显 / 集显

```c
VK_PHYSICAL_DEVICE_TYPE_OTHER = 0,
VK_PHYSICAL_DEVICE_TYPE_INTEGRATED_GPU = 1,
VK_PHYSICAL_DEVICE_TYPE_DISCRETE_GPU = 2,
VK_PHYSICAL_DEVICE_TYPE_VIRTUAL_GPU = 3,
VK_PHYSICAL_DEVICE_TYPE_CPU = 4,
VK_PHYSICAL_DEVICE_TYPE_MAX_ENUM = 0x7FFFFFFF
```

#### VkPhysicalDeviceFeatures：硬件支持的核心功能开关

例如几何/细分着色器、逻辑操作、depthClamp、多视口、纹理压缩等。**查询在物理设备，启用必须在逻辑设备创建时显式指定，否则逻辑设备上不可用。**

```c++
VkBool32 robustBufferAccess;
VkBool32 fullDrawIndexUint32;
VkBool32 imageCubeArray;
VkBool32 independentBlend;
VkBool32 geometryShader;
VkBool32 tessellationShader;
VkBool32 sampleRateShading;
VkBool32 dualSrcBlend;
VkBool32 logicOp;
VkBool32 multiDrawIndirect;
VkBool32 drawIndirectFirstInstance;
VkBool32 depthClamp;
VkBool32 depthBiasClamp;
VkBool32 fillModeNonSolid;
VkBool32 depthBounds;
VkBool32 wideLines;
VkBool32 largePoints;
VkBool32 alphaToOne;
VkBool32 multiViewport;
VkBool32 samplerAnisotropy;
VkBool32 textureCompressionETC2;
VkBool32 textureCompressionASTC_LDR;
VkBool32 textureCompressionBC;
// ...
```

#### VkPhysicalDeviceLimits：硬件极值

如最大纹理尺寸、最大纹理数、uniform buffer 数量/大小、最大 viewport 数等。

```c
uint32_t maxImageDimension3D;
uint32_t maxViewports;
uint32_t maxClipDistances;
// ...
```

#### VkPhysicalDeviceProperties：设备属性

驱动版本、厂商、名称、设备类型、限制等。

```c
uint32_t apiVersion;
uint32_t driverVersion;
uint32_t vendorID;
uint32_t deviceID;
VkPhysicalDeviceType deviceType;
char deviceName[VK_MAX_PHYSICAL_DEVICE_NAME_SIZE];
uint8_t pipelineCacheUUID[VK_UUID_SIZE];
VkPhysicalDeviceLimits limits;
VkPhysicalDeviceSparseProperties sparseProperties;
```

#### VkExtensionProperties / VkLayerProperties

```c
// VkExtensionProperties
char     extensionName[VK_MAX_EXTENSION_NAME_SIZE];
uint32_t specVersion;

// VkLayerProperties
char     layerName[VK_MAX_EXTENSION_NAME_SIZE];
uint32_t specVersion;
uint32_t implementationVersion;
char     description[VK_MAX_DESCRIPTION_SIZE];
```

#### Layer 与 Extension 的级别

- **Layer**：只有 instance 级（现代 Vulkan）；`vkEnumerateInstanceLayerProperties`。设备层是 1.0 遗留且已废弃的概念。
- **Extension**：
  - instance 级：`vkEnumerateInstanceExtensionProperties`，如 `VK_KHR_surface`、平台 surface 扩展、`VK_EXT_debug_utils`。
  - device 级：`vkEnumerateDeviceExtensionProperties`，如 `VK_KHR_swapchain`、光追扩展。

#### Feature 的查询与启用（FAQ 补充）

| 动作 | 发生在哪 | API | 含义 |
|---|---|---|---|
| 查硬件支持 | 物理设备（只读） | `vkGetPhysicalDeviceFeatures` / `vkGetPhysicalDeviceFeatures2` | 这块 GPU **能**干什么 |
| 启用能力 | 逻辑设备创建（有状态） | `VkDeviceCreateInfo::pEnabledFeatures`，或 `pNext` 挂 `VkPhysicalDeviceFeatures2` | 这次连接**要用**哪些 |
| 使用能力 | 逻辑设备及其派生对象 | VkQueue / VkCommandBuffer / VkPipeline 等 | 启用后才合法 |

- **Feature 与 Extension 的关系**：extension 是“新增 API 表面”（新函数/枚举/结构体，如 `VK_KHR_swapchain` 提供 `vkCreateSwapchainKHR`）；feature 是“已有 API 表面上的可选行为开关”（如 `geometryShader`、`samplerAnisotropy`）。
- 二者生命周期结构一致：**在物理设备上查询，在逻辑设备创建时启用**。
- 准确表述不是“feature 是 physical 级的”，而是：**feature 的查询答案由物理设备给出，feature 的启用效果由逻辑设备兑现**。

#### VkQueueFamilyProperties 与队列类型

```c
VkQueueFlags queueFlags;          // 支持的操作类型
uint32_t     queueCount;          // 该 family 的队列数
uint32_t     timestampValidBits;
VkExtent3D   minImageTransferGranularity;
```

常见 queue flag（同一 family 可同时具备多个位）：

```c
VK_QUEUE_GRAPHICS_BIT        = 0x00000001, // 图形队列
VK_QUEUE_COMPUTE_BIT         = 0x00000002, // 通用计算队列
VK_QUEUE_TRANSFER_BIT        = 0x00000004, // 内存传输队列
VK_QUEUE_SPARSE_BINDING_BIT  = 0x00000008, // 稀疏绑定队列
VK_QUEUE_PROTECTED_BIT       = 0x00000010, // 保护队列（受保护内容访问）
VK_QUEUE_VIDEO_DECODE_BIT_KHR= 0x00000020, // 视频解码
VK_QUEUE_VIDEO_ENCODE_BIT_KHR= 0x00000040, // 视频编码
VK_QUEUE_OPTICAL_FLOW_BIT_NV = 0x00000100
```

- 不同 queue family 对应硬件不同的执行能力；**queue family 是 physical device 级概念，queue 是 logical device 级对象**。
- 从 command pool 分配的 command buffer 提交到 VkQueue，硬件从 queue 抽取命令执行；多个 queue / 多线程录制可并行。
- 选择 physical device 时：检查是否支持所需队列类型（如同时支持 GRAPHICS 和向 surface present），检查支持的 device extension（`VK_KHR_swapchain`）和 features。

### Logical device and queues

根据需求从物理设备的 features / extensions / queue families 创建逻辑设备；一个物理设备可以创建多个 VkDevice。

```c
VkDeviceCreateInfo:
    uint32_t                           queueCreateInfoCount;
    const VkDeviceQueueCreateInfo*     pQueueCreateInfos;
    // enabledLayerCount / ppEnabledLayerNames 已废弃，不应使用
    uint32_t                           enabledExtensionCount;
    const char* const*                 ppEnabledExtensionNames;
    const VkPhysicalDeviceFeatures*    pEnabledFeatures;
```

- API：`vkCreateDevice`、`vkDestroyDevice`
- 创建步骤：指定 queue family 及队列数量、指定启用的 device extensions、启用需要的 features（`pEnabledFeatures` 或 `pNext` 上的 `VkPhysicalDeviceFeatures2`）。
- 现代写法使用 `VkPhysicalDeviceFeatures2` + 版本/扩展 Features 链，把核心 1.0 之外的新 feature 也放进 `pNext`。

#### VkDeviceQueueCreateInfo

```c
uint32_t     queueFamilyIndex;
uint32_t     queueCount;
const float* pQueuePriorities; // 每个队列一个优先级，范围 [0.0, 1.0]
```

#### VkQueue

- 创建逻辑设备后队列由驱动自动创建，但需要用句柄接口获取：

```cpp
vkGetDeviceQueue(device, queueFamilyIndex, queueIndex, &queue);
```

- 队列从 queue family 分配，不同 family 可能分别支持 graphics / compute / transfer 等。
- 常用命令：`vkQueueSubmit`、`vkQueueWaitIdle`、`vkQueuePresentKHR`、`vkQueueBindSparse`；调试标签：`vkQueueBeginDebugUtilsLabelEXT` 等。

---

## Presentation

### Window surface

#### VkSurfaceKHR 与相关 API

- `VK_KHR_surface`（instance extension）+ 平台扩展（如 `VK_KHR_win32_surface`、`VK_KHR_xcb_surface`；教程通过 GLFW 封装）。
- `VkWin32SurfaceCreateInfoKHR`：`hinstance`、`hwnd`（GLFW 在 Windows 下最终就是绑定窗口的 HINSTANCE/HWND）。
- `vkCreateWin32SurfaceKHR` / `vkCreateXcbSurfaceKHR` 等创建，`vkDestroySurfaceKHR` 销毁（surface 是 instance 级对象，销毁在 instance 之前、通常在 device 销毁之后）。
- `vkGetPhysicalDeviceSurfaceSupportKHR`：判断某 queue family 是否支持向该 surface present（present 是 queue-family 级能力）。
- 使用前检查 `VK_KHR_surface` 和平台 surface 扩展在 instance 上启用。

#### Surface 的定位与边界（FAQ 纠正）

- surface 是**呈现目标的抽象端点**（可能是窗口，也可能是显示硬件 plane），不是简单“窗口的一块区域”。
- 因果顺序：**surface 先定义呈现目标 → swapchain 据此协商格式/尺寸/呈现模式并分配可呈现图像 → framebuffer 引用这些图像 → present 交回 surface**。
- `vkQueuePresentKHR` 只接受**从 swapchain acquire 出来的图像**；离屏渲染用普通 VkImage，要上屏需先 blit/copy 到 swapchain image。`VkFramebuffer` 只是 attachment view 的描述，不是存储。
- 离屏渲染（render to texture、compute 输出、headless）**完全不需要 surface 和 swapchain**。

#### Swapchain 与 Surface：多对一（FAQ）

- **没有 surface 建不出 swapchain**：`VkSwapchainCreateInfoKHR::surface` 必填且不可为 `VK_NULL_HANDLE`。
- 但**有 surface 不一定建 swapchain**（例如只为查询 formats/presentModes/capabilities，或在选设备阶段查询 surface 支持）。
- swapchain 不只绑 surface，还绑：`VkDevice`、`imageFormat`/`imageColorSpace`、`presentMode`、`imageExtent`、队列族（sharingMode/pQueueFamilyIndices）、旧 swapchain（`oldSwapchain`）。
- 关系是 **N:1**：一个 swapchain 恰好对应一个 surface；一个 surface 可被多个 swapchain（重建时新旧并存、多 GPU/多 device、多 swapchain 指向同一 surface）使用。
- surface 是 instance 级，swapchain 是 device 级扩展（`VK_KHR_swapchain`），因为它需要 device 的显存与队列提交能力。

#### Display plane 与 VK_KHR_display（FAQ）

- **display plane** 是显示硬件里的扫描输出图层（类似 DRM/KMS 的 primary/overlay/cursor plane），有 z 序（`currentStackIndex`）、可叠加、属于设备级资源池。`VkDisplayPlanePropertiesKHR { currentDisplay; currentStackIndex; }`。
- `VK_KHR_display` 可以把 display plane + display mode 包装成 `VkSurfaceKHR`（`vkCreateDisplayPlaneSurfaceKHR`），绕过窗口系统直接呈现；用法与窗口 surface 后续一致。
- 日常桌面开发很少用：桌面 OS 的合成器（Windows DWM / Linux Wayland/X11 / macOS WindowServer）独占扫描输出权；Windows 上要独占全屏通常用 `VK_EXT_full_screen_exclusive` 而非 `VK_KHR_display`。常见于嵌入式、kiosk、车机、合成器后端。
- 其它特殊 surface：`VK_EXT_headless_surface` 创建不显示的假 surface，用于无窗口测试 swapchain 流程。

### Swap chain

Vulkan 没有默认 framebuffer，需要一个基础设施管理呈现用 render target：swapchain。本质是一组等待被 present 到 window 的图像（image queue）。

#### 需要支持的扩展与查询

- device extension：`VK_KHR_swapchain`（创建逻辑设备时启用）。
- 创建前必须查询：
  1. `VkSurfaceCapabilitiesKHR`（`vkGetPhysicalDeviceSurfaceCapabilitiesKHR`）：`minImageCount`/`maxImageCount`、`currentExtent`、`minImageExtent`/`maxImageExtent`、`maxImageArrayLayers`、`supportedTransforms`、`supportedCompositeAlpha`、`supportedUsageFlags` 等。
  2. `VkSurfaceFormatKHR`（`vkGetPhysicalDeviceSurfaceFormatsKHR`）：pixel format + color space（如 `VK_FORMAT_B8G8R8A8_SRGB` + `VK_COLOR_SPACE_SRGB_NONLINEAR_KHR`）。
  3. `VkPresentModeKHR`（`vkGetPhysicalDeviceSurfacePresentModesKHR`）：可用呈现模式。

#### VkSwapchainCreateInfoKHR 关键字段

| 字段 | 含义 |
|---|---|
| `surface` | 绑定的 surface，必填 |
| `minImageCount` | 通常取 `capabilities.minImageCount + 1`，若 `maxImageCount > 0` 则不超过它 |
| `imageFormat` / `imageColorSpace` | 从 surface formats 列表中选择 |
| `imageExtent` | 若 `currentExtent` 为 `0xFFFFFFFF`（如 Wayland/可变尺寸）则在 min/max 间选择；否则一般直接用 `currentExtent` |
| `imageArrayLayers` | 非立体渲染取 1 |
| `imageUsage` | 如 `VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT`；需在 `supportedUsageFlags` 内 |
| `imageSharingMode` + `queueFamilyIndexCount`/`pQueueFamilyIndices` | 图像被哪些 queue family 访问（见下） |
| `preTransform` | 一般直接用 `capabilities.currentTransform` |
| `compositeAlpha` | 与窗口系统合成方式，常用 `VK_COMPOSITE_ALPHA_OPAQUE_BIT_KHR` |
| `presentMode` | 呈现模式 |
| `clipped` | 通常 `VK_TRUE`，遮挡区域不参与呈现 |
| `oldSwapchain` | 重建时填旧 swapchain，便于驱动复用内部资源；创建后旧的通常销毁 |

- API：`vkCreateSwapchainKHR`、`vkDestroySwapchainKHR`。

#### Present Mode 表格

| 模式 | 特点 |
|---|---|
| `VK_PRESENT_MODE_IMMEDIATE_KHR` | 提交后立即显示，可能撕裂 |
| `VK_PRESENT_MODE_FIFO_KHR` | 垂直同步队列（保证支持），无撕裂，可能增加延迟/掉帧 |
| `VK_PRESENT_MODE_FIFO_RELAY_KHR` | FIFO 的改进版，出现新图像时更新显示（用于虚拟现实低延迟同步） |
| `VK_PRESENT_MODE_MAILBOX_KHR` | 无撕裂、不等垂直同步，新图替换等待中的旧图（可能跳帧），低延迟 |

#### 创建流程小结

1. 启用 instance 扩展（`VK_KHR_surface` + 平台扩展）和 device 扩展（`VK_KHR_swapchain`）。
2. 由 GLFW 创建 `VkSurfaceKHR`（Win32 下即 HINSTANCE + HWND）。
3. 查询 `VkSurfaceCapabilitiesKHR`、`VkSurfaceFormatKHR`、`VkPresentModeKHR`。
4. 根据查询结果创建 `VkSwapchainKHR`。

#### Swapchain images 与所有权（FAQ 补充）

- `VkImage` 由 swapchain 内部创建，用 `vkGetSwapchainImagesKHR` 获取，**不需要显式 create/destroy**，销毁 swapchain 时自动回收，且显存也由驱动分配好。
- 重建 swapchain 时要销毁的是：旧 swapchain + 所有 framebuffer + 所有 imageView；**swapchain image 本身不用碰**。
- swapchain image 只是 `VkImage` 的一种，类型上和纹理 Image 相同，usage 不同（用作 color attachment 而非 sampled）。

#### Sharing mode

- `VK_SHARING_MODE_EXCLUSIVE`：同一时刻只被一个 queue family 使用，跨 family 访问需要显式所有权转移（barrier 的 acquire/release）。
- `VK_SHARING_MODE_CONCURRENT`：显式声明多个 queue family，可并发访问，无需 ownership transfer。
- swapchain 图像若 graphics 与 present 使用同一 queue family，用 EXCLUSIVE 即可。

### Image views

#### VkImage / VkImageView / VkSampler / texture 的关系（FAQ 补充）

Vulkan 没有 `VkTexture` 对象，“纹理”是概念，由一组对象配合实现：

```text
VkDeviceMemory   ← 显存里的原始字节
      ↑ 绑定（swapchain image 由驱动隐式绑定）
VkImage          ← 结构化像素：格式/维度/mip/层/tiling/layout/usage
      ↑ 派生（可多个）
VkImageView      ← 取景框 + 解释方式：viewType/format/swizzle/subresourceRange
      ↑ 配合
VkSampler        ← 采样规则：过滤/寻址/mip LOD（仅被采样时需要）
```

- **VkImage 管“存什么”**：物理事实（格式、尺寸、mip 数、层数、tiling、usage、当前 layout）；创建后除 layout 外基本固定（MUTABLE_FORMAT 等特例除外）。
- **VkImageView 管“怎么看”**：不占显存，是访问入口；管线、descriptor、framebuffer attachment 消费的几乎都是 `VkImageView` 而不是裸 `VkImage`（因为着色器/固定功能需要知道 viewType、子资源范围、aspect 等）。
- **VkSampler 管“怎么采”**：过滤、寻址、各向异性等；只用于着色器采样的纹理需要，作为 render target 的 image（颜色/深度附件）不需要 sampler。
- **Image 与 View 解耦**：同一张 Image 可创建多个 View，各自暴露不同 mip/layer/aspect/swizzle（例如 View A 全 mip 用于采样，View B 只暴露 mip 5 用于 blit，View C 只取 DEPTH aspect）。
- 注意点：
  - Image 必须建时带 `VK_IMAGE_USAGE_SAMPLED_BIT` 才能被采样；usage 在 Image 上，ImageView 没有 usage 字段。
  - ImageView 的 format 默认必须与 Image 一致；只有 Image 建了 `VK_IMAGE_CREATE_MUTABLE_FORMAT_BIT` 才能用兼容格式重新解释。
  - `aspectMask` 要匹配用途：颜色 `VK_IMAGE_ASPECT_COLOR_BIT`，深度 `VK_IMAGE_ASPECT_DEPTH_BIT`，模板 `STENCIL_BIT`。

#### VkImageViewCreateInfo 字段

```c
VkImage               image;           // 底层 Image
VkImageViewType       viewType;        // 1D/2D/3D/CUBE/1D_ARRAY/2D_ARRAY...（类似 GL texture target）
VkFormat              format;          // 通常等于 Image format，或兼容格式
VkComponentMapping    components;      // 通道重排 / swizzle
VkImageSubresourceRange subresourceRange; // aspectMask/baseMipLevel/levelCount/baseArrayLayer/layerCount
```

```c
subresourceRange.aspectMask      = VK_IMAGE_ASPECT_COLOR_BIT;
subresourceRange.baseMipLevel    = 0;
subresourceRange.levelCount      = 1;
subresourceRange.baseArrayLayer  = 0;
subresourceRange.layerCount      = 1;
```

- API：`vkCreateImageView`、`vkDestroyImageView`。
- 有 ImageView 后，它既可以作为纹理采样入口，也可以作为 framebuffer 的 attachment；要作为 render target 还需要按 render pass + framebuffer 使用（framebuffer 把 attachment 槽位绑到该 view）。

#### VkImageLayout（FAQ 辨析）

`VkImageLayout` **不是内存字节布局**，而是图像的“使用状态/驻留形态”枚举，用于同步和驱动内部布局优化：

- `VK_IMAGE_LAYOUT_UNDEFINED`：内容未定义，可丢弃
- `VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL`：作为颜色附件渲染中
- `VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL`：着色器采样读
- `VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL`：作为拷贝目标
- `VK_IMAGE_LAYOUT_PRESENT_SRC_KHR`：等待呈现
- `VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL` 等

- 真正决定像素物理排布的是创建时的 `tiling`（`VK_IMAGE_TILING_OPTIMAL` 分块优化 / `VK_IMAGE_TILING_LINEAR` 线性，通常仅回读用），创建后不可改。
- 用途切换要 layout transition（`vkCmdPipelineBarrier` 的 `VkImageMemoryBarrier`，或 version 1.3 的 `vkCmdPipelineBarrier2` + `VkImageMemoryBarrier2`），同时给出 src/dst stage 与 access mask。
- Render pass 的 attachment `initialLayout`/`finalLayout` 与 reference 的 layout 会让驱动自动插入转换，不需要手动 barrier。

---

## Graphics pipeline

### 概述：GL 对象到 Vulkan 的映射（FAQ 补充）

| OpenGL | Vulkan | 粒度 |
|---|---|---|
| `glCreateShader` + `glCompileShader` 的 shader object | `VkShaderModule` | 单个 stage 的编译产物（二进制 SPIR-V） |
| `glAttachShader` | `VkPipelineShaderStageCreateInfo` | 结构体，不是对象：把 module 放到某个 stage |
| `glLinkProgram` 的 program object | `VkPipeline` | 完整可执行状态（含所有固定功能状态） |
| `glUseProgram` | `vkCmdBindPipeline` | 绑定 |
| context 全局状态机（`glEnable` 等） | 也烘焙进 `VkPipeline` | 最大架构差异 |

- GL 是“少量对象 + 庞大可变全局状态机”，Vulkan 是“一切皆不可变对象”。
- 没有 link 步骤：跨 stage 接口匹配、优化、机器码生成都在 `vkCreateGraphicsPipelines` 内完成；接口不匹配在创建 pipeline 时报错。
- 改状态（深度测试开关、剔除模式等）默认要重建 pipeline，除非该状态在 dynamic state 白名单里（见下文）。
- Specialization constant 让编译期常量在 pipeline 创建时定值，编译器可做死代码消除。

### Shader modules

#### SPIR-V

- 使用标准可移植中间表示 SPIR-V（图形与计算通用），由 `glslangValidator` / `glslc` 从 GLSL 编译。
- 入口不再是固定的 `main`，由 `pName` 指定；一个 module 内可有多个入口。
- Vulkan 的 NDC 与 GL 不同：窗口坐标原点为左上角，深度范围 `[0, 1]`（与 Direct3D 一致）。

#### VkShaderModule

```c
VkShaderModuleCreateInfo: // codeSize 字节数、pCode 是 uint32_t*（SPIR-V 字）
```

- API：`vkCreateShaderModule`、`vkDestroyShaderModule`。
- `VkShaderModule` 只是字节码的简单包装，真正的编译链接发生在 `vkCreateGraphicsPipelines`；pipeline 创建返回后 module 即可销毁（可在创建 pipeline 后立即 destroy）。

#### VkPipelineShaderStageCreateInfo

- 字段：`stage`（`VK_SHADER_STAGE_VERTEX_BIT` 等）、`module`、`pName`（入口函数名）、`pSpecializationInfo`。
- **Specialization constant**：Vulkan 独有。`VkSpecializationInfo` 包含 `mapEntryCount`、`pMapEntries`（`constantID`、`offset`、`size` 的 `VkSpecializationMapEntry` 数组）和 `pData`（值数据）。在 pipeline 创建时给 shader 中的 `layout(constant_id = N) const ...` 常量赋值，之后不可变，编译器可据此优化。

### Fixed functions

OpenGL 有默认状态；Vulkan 需要显式指定，绝大多数烘焙进不可变的 pipeline state object。

#### Dynamic State（FAQ 详解）

Vulkan 里一个可动态化的状态涉及三层，`VkDynamicState` 本身不是状态值，而是“允许运行时修改的状态白名单”：

```text
① 静态值      VkPipelineDepthStencilStateCreateInfo.depthTestEnable = VK_TRUE → 烘焙进 pipeline，创建后不可改
② 动态声明    VkDynamicState dyn[] = { VK_DYNAMIC_STATE_VIEWPORT, ... } → 告诉驱动这些状态不要烘死
③ 运行时设置  vkCmdSetViewport(cmd, ...) → 在 command buffer 中真正设值
```

- `VkPipelineDynamicStateCreateInfo`：`dynamicStateCount` + `pDynamicStates`。
- **Vulkan 1.0 核心只有 9 个动态状态**：

| VkDynamicState | 对应 GL | 说明 |
|---|---|---|
| `VK_DYNAMIC_STATE_VIEWPORT` | `glViewport` | 最常用 |
| `VK_DYNAMIC_STATE_SCISSOR` | `glScissor` | 最常用 |
| `VK_DYNAMIC_STATE_LINE_WIDTH` | `glLineWidth` | 很多驱动只支持 1.0 |
| `VK_DYNAMIC_STATE_DEPTH_BIAS` | `glPolygonOffset` | 阴影贴图常用 |
| `VK_DYNAMIC_STATE_BLEND_CONSTANTS` | `glBlendColor` | 混合常量 |
| `VK_DYNAMIC_STATE_DEPTH_BOUNDS` | `glDepthRange` 部分 | 少用 |
| `VK_DYNAMIC_STATE_STENCIL_COMPARE_MASK` | `glStencilFunc` mask | |
| `VK_DYNAMIC_STATE_STENCIL_WRITE_MASK` | `glStencilMask` | |
| `VK_DYNAMIC_STATE_STENCIL_REFERENCE` | `glStencilFunc` ref | |

- 修正原笔记：`color mask`、深度/模板开关、`cull-mode`、`logic op`、`line stipple`、`coverage`、`rasterizer discard`、`primitive restart`、`sample location` 等**不是 Vulkan 1.0 核心动态状态**（line stipple/coverage 等甚至不是 Vulkan 状态）；GL 那种 `glEnable(GL_DEPTH_TEST)` / `glEnable(GL_CULL_FACE)` / `glDepthFunc` 在 1.0 中默认都是静态的。
- **Vulkan 1.3 核心新增**（来自 `VK_EXT_extended_dynamic_state`/`_2`）：`CULL_MODE`、`FRONT_FACE`、`PRIMITIVE_TOPOLOGY`、`DEPTH_TEST_ENABLE`、`DEPTH_WRITE_ENABLE`、`DEPTH_COMPARE_OP`、`STENCIL_TEST_ENABLE`、`STENCIL_OP`、`RASTERIZER_DISCARD_ENABLE`、`DEPTH_BIAS_ENABLE`、`PRIMITIVE_RESTART_ENABLE`、`VIEWPORT_WITH_COUNT`/`SCISSOR_WITH_COUNT`（一次设多个 viewport/scissor）等；`VK_EXT_extended_dynamic_state3` 进一步动态化混合方程、颜色写掩码、多重采样、多边形模式等。
- 性能权衡：静态状态让驱动做更激进优化（如把 viewport 变换烘进 shader）；动态状态越多 pipeline 创建越快但绘制开销略增。频繁变化的（viewport/scissor）用动态；全程序不变的用静态；少数组合切换的建少量 pipeline 或用 1.3 动态 state。
- 实操坑：
  1. 声明动态但 draw 前忘了 `vkCmdSet*` → 未定义值，validation 报错（如 `VUID-vkCmdDraw-None-07844`）。
  2. 动态化后 `pViewports` 可 nullptr，但 `viewportCount` 仍必须 ≥ 1。
  3. `VIEWPORT_WITH_COUNT` 与 `VIEWPORT`（同理 SCISSOR）互斥，不能同时出现在 `pDynamicStates`。
  4. 扩展/版本动态状态要查 device feature（如 `extendedDynamicState` 或 Vulkan 1.3 features）并启用。

#### VkPipelineVertexInputState

```c
VkPipelineVertexInputStateCreateInfo
    uint32_t vertexBindingDescriptionCount;
    const VkVertexInputBindingDescription* pVertexBindingDescriptions; // binding, stride, inputRate
    uint32_t vertexAttributeDescriptionCount;
    const VkVertexInputAttributeDescription* pVertexAttributeDescriptions; // location, binding, format, offset
```

- `VkVertexInputBindingDescription` 描述顶点缓冲的绑定点、步长（stride）、输入率（per-vertex / per-instance）。
- `VkVertexInputAttributeDescription` 描述某个 shader location 从哪个 binding 的哪个 offset 读、按什么 format 解释。

#### VkPipelineInputAssemblyState

- `VkPipelineInputAssemblyStateCreateInfo`：`topology`（`VK_PRIMITIVE_TOPOLOGY_TRIANGLE_LIST` / `TRIANGLE_STRIP` 等）、`primitiveRestartEnable`。

#### Viewport and Scissors

- `VkPipelineViewportStateCreateInfo`：`viewportCount`、`pViewports`、`scissorCount`、`pScissors`。
- `VkViewport`：`x, y, width, height, minDepth, maxDepth`（可用负 height 翻转 Y）。
- 放进 dynamic state 后，一个 command buffer / 一个 pipeline 可以多次改 viewport/scissor；否则改变就要重建 pipeline。

#### Rasterizer

`VkPipelineRasterizationStateCreateInfo`：

- `depthClampEnable`：超出 near/far 的片元 clamp 而不是丢弃
- `rasterizerDiscardEnable`：光栅化阶段丢弃所有片元（只跑 vertex）
- `polygonMode`：FILL / LINE / POINT（非 FILL 需 `fillModeNonSolid` feature）
- `cullMode`：剔除模式；`frontFace`：绕序
- `depthBiasEnable` 及 `depthBiasConstantFactor`/`depthBiasSlopeFactor`（多边形偏移）

#### Multisample

- `VkPipelineMultisampleStateCreateInfo`：`rasterizationSamples`、`sampleShadingEnable`、`minSampleShading`、`pSampleMask`、`alphaToCoverageEnable`、`alphaToOneEnable`。
- 教程三角形阶段设为 `VK_SAMPLE_COUNT_1_BIT`，后面 Multisampling 章节再细化。

#### Depth and stencil testing

- `VkPipelineDepthStencilStateCreateInfo`：`depthTestEnable`、`depthWriteEnable`、`depthCompareOp`、`depthBoundsTestEnable`、`depthBounds`、`stencilTestEnable`、`front`/`back`（`VkStencilOpState`：failOp/passOp/depthFailOp/compareOp/compareMask/writeMask/reference）。
- 若没有 depth attachment，通常全部关闭。

#### Color blending

两种方式：

1. blend 新旧颜色得到 final（`VkPipelineColorBlendAttachmentState`：`blendEnable`、`srcColorBlendFactor`、`dstColorBlendFactor`、`colorBlendOp`、`srcAlphaBlendFactor`、`dstAlphaBlendFactor`、`alphaBlendOp`、`colorWriteMask`）。
2. 按位逻辑运算（`logicOpEnable` + `logicOp`，需 `logicOp` feature）。

- `VkPipelineColorBlendStateCreateInfo`：`attachmentCount`、`pAttachments`、`logicOpEnable`、`logicOp`、`blendConstants[4]`。
- 每个 render target 对应一个 `VkPipelineColorBlendAttachmentState`；`colorWriteMask` 控制 RGBA 哪些通道可写（不做 blend 时钟常也要打开对应位）。

### Pipeline layout（FAQ 详解）

#### 是什么：着色器资源接口的“契约”

- **`VkPipelineLayout` 不存任何 uniform 数据**，它描述“pipeline 里的 shader 能访问哪些外部资源、以什么形状访问”：
  - `VkPipelineLayoutCreateInfo`：`setLayoutCount` + `pSetLayouts`（数组，每个 set 的 `VkDescriptorSetLayout`）、`pushConstantRangeCount` + `pPushConstantRanges`（`VkPushConstantRange`：stageFlags/offset/size）。
- 层级：`VkDescriptorSetLayout`（一个 set 里的 binding 形状）→ 数组聚合进 `VkPipelineLayout` → 创建 `VkPipeline` 时引用；运行时 `vkCmdBindDescriptorSets(..., pipelineLayout, ...)` 也要传它。
- 为什么独立对象：pipeline 创建时需要它做寄存器分配/描述符表布局优化；绑定 descriptor set 时需要校验兼容性；兼容性判定依赖它。
- API：`vkCreatePipelineLayout`、`vkDestroyPipelineLayout`，创建后通常活到程序结束（或对应 pipeline 组生命周期）。

#### 两条运行时数据通道（都在 pipeline layout 里声明）

| 通道 | layout 里怎么声明 | 运行时怎么传 |
|---|---|---|
| Descriptor Set（UBO/SSBO/sampler 等） | `pSetLayouts[]` | `vkCmdBindDescriptorSets`（+ `vkUpdateDescriptorSets` 写具体 buffer/image） |
| Push Constant | `pPushConstantRanges[]` | `vkCmdPushConstants` |

- 唯一不走 layout 的例外是 **Specialization Constant**（走 `VkPipelineShaderStageCreateInfo::pSpecializationInfo`，pipeline 创建时定值，不是“运行时传数据”）。

#### Uniform Block 的传递链路

GLSL 中必须写 `layout(set = N, binding = M)`：

```glsl
layout(set = 0, binding = 0) uniform UniformBufferObject {
    mat4 model;
    mat4 view;
    mat4 proj;
} ubo;
```

C++ 侧链路：

1. 创建 `VkDescriptorSetLayout`：`VkDescriptorSetLayoutBinding` 指定 `binding`、`descriptorType = VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER`、`descriptorCount`、`stageFlags`。
2. 创建 `VkPipelineLayout`：把 set layout 数组交给它。
3. 创建 `VkBuffer` + `VkDeviceMemory` 写入数据。
4. 从 `VkDescriptorPool` 分配 `VkDescriptorSet`。
5. `vkUpdateDescriptorSets` 把 buffer 信息（`VkDescriptorBufferInfo`：buffer/offset/range）写进对应 binding。
6. 渲染时 `vkCmdBindDescriptorSets` 绑定 set。

- 间接寻址的好处：同一 buffer 可被多个 descriptor set / pipeline 共享；GL 的 `glGetUniformLocation` + `glUniform*` 按名字查找的机制在 Vulkan 中不存在，靠编译期 set/binding 编号固定。
- `set = N` 必须对应 `pSetLayouts[N]`，`binding = M` 对应那个 set layout 中 binding M 的项，映射在 pipeline 创建时固化。
- Uniform Buffer 与 Push Constant 对比：UBO 适合大量数据/低频更新（材质、光照，容量受 `maxUniformBufferRange` 约束，通常 64KB+）；Push Constant 适合少量数据/高频更新（每物体 MVP、颜色），无需 VkBuffer/descriptor，数据直接嵌在命令流里，但容量很小（规范至少保证 128 字节，桌面常见 128~256 字节），需在 layout 中声明 `VkPushConstantRange` 且 `vkCmdPushConstants` 指定 range。

#### 名字里的 layout 辨析（FAQ）

| 名字 | 是什么的 layout | 是内存字节布局吗 | 谁定义 |
|---|---|---|---|
| `VkPipelineLayout` | 资源槽位编排（“shader 参数列表/接口签名”） | 否，逻辑接口 | 应用 |
| `VkDescriptorSetLayout` | 单个 set 内 binding 的槽位编排 | 否（驱动映射细节不承诺） | 应用 |
| `VkImageLayout` | 图像的使用状态/驻留形态 | 半是（用途状态，不是字节序） | Vulkan 枚举 |
| `std140` / `std430` | UBO/SSBO 内部成员字节排布与对齐 | 是 | GLSL/SPIR-V 规范 |
| `VkVertexInputAttributeDescription.offset` | 顶点 buffer 内字段偏移 | 是 | 应用 |

- `VkPipelineLayout` 的 layout 是印刷排版式的“位置安排”：有几个 set、每个 set 有哪些 binding、push constant 占多大，一个字节日志都不描述。
- 真正的内存布局：
  - UBO 成员排布看 **std140** 规则（`vec3` 对齐到 16、数组元素按 16 字节对齐等），C++ 结构体要 `alignas(16)` 手工匹配；
  - 顶点字段看 `offsetof` / attribute offset；
  - 图像看 `tiling` + `VkImageLayout`。

### Render passes（FAQ 详解）

#### 概念：一帧/一次渲染的 I/O 契约

- `VkRenderPass` 不占显存、不存像素，是给驱动看的“渲染流程说明书”：用哪些附件（逻辑槽位）、每个附件格式/采样/load/store/前后 layout、分几个 subpass、每个 subpass 读写哪些附件、subpass 间同步依赖。
- 它不描述“具体是哪张图”（那是 Framebuffer）、“清屏用什么值”（`vkCmdBeginRenderPass` 的 `clearValues`）、“用哪个 pipeline/shader/draw call”。
- 它独有且核心的信息：**subpass 拓扑与依赖**，让驱动（尤其移动端 tile-based GPU）能在片上 tile memory 内传递中间数据、跳过显存往返。
- 顺序：`createRenderPass()` 必须在 `createGraphicsPipeline()` 之前，因为 pipeline 创建时要指定所用 renderPass 与 subpass，且固定功能状态/附件格式必须与 render pass 兼容。

#### VkAttachmentDescription

“附件槽位的完整规格书”，是槽位声明而非图像本身：

```c
typedef struct VkAttachmentDescription {
    VkFormat              format;         // 与绑定的 ImageView 一致
    VkSampleCountFlagBits samples;
    VkAttachmentLoadOp    loadOp;         // 渲染前旧数据怎么处理
    VkAttachmentStoreOp   storeOp;        // 渲染后结果怎么处理
    VkAttachmentLoadOp    stencilLoadOp;
    VkAttachmentStoreOp   stencilStoreOp;
    VkImageLayout         initialLayout;  // 渲染前假定 layout
    VkImageLayout         finalLayout;    // 渲染结束后自动转成 layout
} VkAttachmentDescription;
```

- `loadOp`：`LOAD` 保留旧内容；`CLEAR` 清成 clearValue；`DONT_CARE` 丢弃（性能优，tile GPU 跳过回读）。
- `storeOp`：`STORE` 保存；`DONT_CARE` 丢弃（中间附件省显存带宽）。
- 教程颜色附件：`CLEAR` + `STORE`，`initialLayout = UNDEFINED`（旧内容不要），`finalLayout = PRESENT_SRC_KHR`（画完交给呈现）。
- `format`/`samples` 必须与 framebuffer 绑定的 ImageView 格式和采样数一致，否则校验层报错。

#### VkSubpassDescription 与 VkAttachmentReference

- 一个 render pass 可含多个 subpass（延迟渲染 G-buffer → 光照、后处理等），tile-based GPU 可在片上连续处理多个 subpass。
- `VkSubpassDescription`：
  - `pipelineBindPoint`（GRAPHICS；compute 不在 render pass subpass 中）
  - `pInputAttachments`：读前面 subpass 写出的附件（帧缓冲局部读，需 input attachment descriptor）
  - `pColorAttachments`：颜色输出附件数组（`layout(location = N)` 对应第 N 个）
  - `pResolveAttachments`：MSAA resolve 目标
  - `pDepthStencilAttachment`：深度/模板附件
  - `pPreserveAttachments`：本 subpass 不用但要保留内容的附件索引
- `VkAttachmentReference`：`attachment`（指向 render pass 全局 `pAttachments[]` 的索引，不是 0 号色彩附件之类的约定）+ `layout`（本 subpass 访问它时希望处于的 layout）。
- **Description vs Reference**：Description 是全局“定义”，Reference 是某个 subpass 的“一次使用”；同一附件可有多个 subpass 引用它。layout 转换链：`initialLayout` → 第一个引用它的 subpass 的 reference layout → 各 subpass 之间 reference layout 转换 → 最后一个引用后的 reference layout → `finalLayout`，驱动自动补齐。
- 数据流（三角形单 subpass）：`UNDEFINED` → 清屏 → 自动转到 `COLOR_ATTACHMENT_OPTIMAL` → 片元写入 → 自动转到 `PRESENT_SRC_KHR` 供 present。

#### VkRenderPassCreateInfo

```c
VkAttachmentDescription* pAttachments; // 全局附件表
VkSubpassDescription*    pSubpasses;
VkSubpassDependency*     pDependencies; // subpass 间依赖
```

- API：`vkCreateRenderPass`、`vkDestroyRenderPass`。

#### VkSubpassDependency 同步语义

render pass 内 subpass 默认不保证先后（GPU 深度流水，tile GPU 甚至会合并执行），需要显式依赖声明“谁等谁 + 数据何时可见”：

```c
typedef struct VkSubpassDependency {
    uint32_t             srcSubpass;
    uint32_t             dstSubpass;
    VkPipelineStageFlags srcStageMask;
    VkPipelineStageFlags dstStageMask;
    VkAccessFlags        srcAccessMask;
    VkAccessFlags        dstAccessMask;
    VkDependencyFlags    dependencyFlags;
} VkSubpassDependency;
```

- **两组字段**：`stageMask` 管**执行顺序**（源哪些阶段完成后目标哪些阶段才能开始）；`accessMask` 管**内存可见性**（availability 把源写入刷出缓存，visibility 让目标读看到写入）。两者独立，缺一可能读到脏数据。
- `srcSubpass`/`dstSubpass`：`dstSubpass` 等待 `srcSubpass`；`VK_SUBPASS_EXTERNAL = ~0U` 表示 render pass 外部：
  - `EXTERNAL → 0`：等外部（上一帧 present / 别的 command buffer / transfer）完成后 subpass 0 才能开始（教程用法）。
  - `N → EXTERNAL`：subpass N 完成后才开始外部操作（如 present）。
  - 约束：src 应小于 dst（或含 EXTERNAL）；`src == dst` 也合法，用于 feedback loop（同 subpass 既读又写同一附件，如模糊读原图写回）。
- stage 常用值：`TOP_OF_PIPE`、`VERTEX_INPUT`、`VERTEX_SHADER`、`FRAGMENT_SHADER`、`EARLY_FRAGMENT_TESTS`、`LATE_FRAGMENT_TESTS`、`COLOR_ATTACHMENT_OUTPUT`、`TRANSFER`、`BOTTOM_OF_PIPE`、`ALL_COMMANDS`（慎用，精确指定才有并行度）。
- access 常用值：`COLOR_ATTACHMENT_READ/WRITE`、`DEPTH_STENCIL_ATTACHMENT_READ/WRITE`、`SHADER_READ/WRITE`、`INPUT_ATTACHMENT_READ`、`TRANSFER_READ/WRITE`；access 必须与对应 stage 实际能力匹配。
- **`srcAccessMask = 0` 的合法场景**：源数据不被目标读取时（如 `CLEAR` 覆盖旧内容），只需执行顺序，不需内存传递。
- **与 loadOp 的联动**：若 `loadOp` 改成 `LOAD`，需要读旧数据，`srcAccessMask` 不能再是 0，应包含 `COLOR_ATTACHMENT_READ_BIT | COLOR_ATTACHMENT_WRITE_BIT`（或相应访问），否则可能读到脏数据/残影。
- `VK_DEPENDENCY_BY_REGION_BIT`：依赖仅在同一图像区域内生效，让 tile-based GPU 按 tile 粒度衔接（subpass 1 的 tile N 只等 subpass 0 的 tile N），前提是目标只访问相同像素区域的数据；跨区域读（全屏模糊）不能加。
- 驱动会把 subpass dependency 自动翻译成 barrier 并做合并/延迟到 tile 边界等优化，比手写 `vkCmdPipelineBarrier` 对 tile GPU 更友好。
- 多 subpass 时：G-buffer → 光照需要 `subpass 0 → 1` 的依赖，`srcAccessMask = COLOR_ATTACHMENT_WRITE`，`dstAccessMask = INPUT_ATTACHMENT_READ`。
- 教程经典依赖（单 subpass 也需要与外部衔接）：

```c
VkSubpassDependency dep{};
dep.srcSubpass    = VK_SUBPASS_EXTERNAL;
dep.dstSubpass    = 0;
dep.srcStageMask  = VK_PIPELINE_STAGE_COLOR_ATTACHMENT_OUTPUT_BIT;
dep.srcAccessMask = 0; // loadOp=CLEAR，不读旧数据
dep.dstStageMask  = VK_PIPELINE_STAGE_COLOR_ATTACHMENT_OUTPUT_BIT;
dep.dstAccessMask = VK_ACCESS_COLOR_ATTACHMENT_WRITE_BIT;
```

#### 与引擎 render pass 的关系 / Dynamic Rendering（FAQ）

- `VkRenderPass` 是“附件 schema + subpass 拓扑 + 同步图式”的后端对象，与引擎里“一个渲染阶段（如 Shadow Pass / GBuffer Pass）”的概念不等价：一个引擎 pass 可能映射成 0/1/N 个 VkRenderPass。
- 历史设计原因：移动端 tile-based GPU 需要提前知道附件用途与数据流以优化带宽/功耗；同时尝试把 render pass 做成 task-graph 但未完全兑现；桌面 immediate-mode GPU 上单 subpass 场景显得冗余。
- **Vulkan 1.3 Dynamic Rendering**（`VK_KHR_dynamic_rendering` 进核心）：不再创建 `VkRenderPass` / `VkFramebuffer` 对象，直接在 command buffer 中使用：
  - `vkCmdBeginRendering(cmd, &VkRenderingInfo)` → draw → `vkCmdEndRendering(cmd)`。
  - `VkRenderingAttachmentInfo` 集合了原 `VkAttachmentDescription` + `VkAttachmentReference` + `VkFramebuffer` 的绑定职责：`imageView`、`imageLayout`、`resolveMode`/`resolveImageView`/`resolveImageLayout`、`loadOp`、`storeOp`、`clearValue`；因为 imageView 自带格式和采样数，所以**没有 format/samples 字段**，也消除了格式不匹配一类错误。
  - `VkRenderingInfo` 描述整批（renderArea、layerCount、viewMask、color/depth/stencil attachment 数组指针）；附件格式改为在 pipeline 的 `VkPipelineRenderingCreateInfo`（`pNext` 挂到 `VkGraphicsPipelineCreateInfo`）中声明：`colorAttachmentCount`、`pColorAttachmentFormats`、`depthAttachmentFormat`、`stencilAttachmentFormat`。
  - 代价：layout 转换和同步要手写 barrier（Synchronization2：`vkCmdPipelineBarrier2` + `VkImageMemoryBarrier2`）；没有“每帧一个 framebuffer”的簿记，resize 只需重建 swapchain imageView。
  - Vulkan 1.4 吸收 `VK_KHR_dynamic_rendering_local_read`，通过 `VK_IMAGE_LAYOUT_RENDERING_LOCAL_READ_KHR` 与 barrier 让 dynamic rendering 也支持瓦片局部读，功能上可完全替代传统多 subpass；`VK_EXT_shader_object` 则试图缓解 pipeline 变体冗余（仍在扩展阶段）。
- 选型：PC/新硬件直接用 1.3+ dynamic rendering；移动端延迟渲染追求带宽可评估传统多 subpass（可配合 `VK_EXT_subpass_merge_feedback` 检查是否实际合并）；维护老代码/老驱动继续用传统 RenderPass。

### Conclusion：组装并创建 VkPipeline

```c
VkGraphicsPipelineCreateInfo:
    // 各阶段 state create info（shader stages、vertex input、input assembly、viewport、rasterizer、multisample、depth/stencil、color blend、dynamic state）
    VkPipelineLayout layout;      // 资源接口契约（handle，不是指针）
    VkRenderPass     renderPass;  // 传统路径：所用 render pass
    uint32_t         subpass;     // 该 pipeline 用于哪个 subpass
    VkPipeline       basePipelineHandle; // 派生/复用相似 pipeline，便于快速切换
    int32_t          basePipelineIndex;
    // pNext 可挂 VkPipelineRenderingCreateInfo（dynamic rendering）等
```

- API：`vkCreateGraphicsPipelines`、`vkDestroyPipeline`。
- `VkPipelineCache`：存储 pipeline 创建过程中可复用的数据，可序列化到文件，加速后续创建。
- 创建顺序总结：RenderPass → PipelineLayout → ShaderModule → GraphicsPipeline（可立即销毁 ShaderModule）；视图/交换链相关的固定状态（如 viewport）尽量用动态状态，减少 resize 时重建 pipeline。

---

## Drawing

### Framebuffers

- Framebuffer 把 render pass 的附件槽位绑定到具体的 `VkImageView`：`VkFramebufferCreateInfo { renderPass; attachmentCount; pAttachments; width; height; layers; }`，`pAttachments` 的 `VkImageView` 数组按 render pass `pAttachments` 的索引一一对应（不是随便放几个 view）。
- **修正**：不是“有多少个 VkImageView 就建多少个 Framebuffer”，而是**每个 swapchain image 建一个 Framebuffer**，每个 Framebuffer 包含该帧所有附件（颜色 view + 深度 view 等）。颜色和深度 view 一起构成同一个 framebuffer 的附件数组。
- API：`vkCreateFramebuffer`、`vkDestroyFramebuffer`。
- 重建 swapchain 时所有 framebuffer 都要重建；清理时先 destroy framebuffer，再 destroy image view，再 destroy swapchain。

### Command buffers

#### 概述

Vulkan 的 draw、data transfer 等操作不是直接调用函数完成，而是把所有命令 record 到 `VkCommandBuffer` 里，然后一次性提交到 queue；好处是驱动可提前校验/优化，且 command buffer 录制可多线程并行。

#### VkCommandPool

- 管理 command buffer 内存的池（类似内存池），一个 pool 分配出的 command buffer 只能提交到**同一个 queue family** 的 queue。
- `VkCommandPoolCreateInfo`：`flags`（如 `VK_COMMAND_POOL_CREATE_RESET_COMMAND_BUFFER_BIT` 允许单独 reset/重录 command buffer；`VK_COMMAND_POOL_CREATE_TRANSIENT_BIT` 用于短命 buffer）、`queueFamilyIndex`。
- API：`vkCreateCommandPool`、`vkDestroyCommandPool`（销毁池会自动销毁其分配的所有 command buffer）。

#### VkCommandBuffer

- `VkCommandBufferAllocateInfo`：`commandPool`、`level`（PRIMARY 提交到 queue / SECONDARY 被 primary 调用）、`commandBufferCount`。
- `vkAllocateCommandBuffers` 分配；`vkFreeCommandBuffers` 单独释放（或随 pool 销毁）。

#### Recording commands

```text
VkCommandBufferBeginInfo
vkBeginCommandBuffer
    vkCmdBeginRenderPass(cmd, &VkRenderPassBeginInfo{ renderPass, framebuffer, renderArea, clearValueCount, pClearValues })
        vkCmdBindPipeline
        vkCmdSetViewport / vkCmdSetScissor（dynamic state 时）
        vkCmdBindVertexBuffers / vkCmdBindIndexBuffer
        vkCmdDraw
    vkCmdEndRenderPass
vkEndCommandBuffer
```

- `vkCmd` 前缀函数用于录制命令；`vkQueueSubmit` 提交后 GPU 执行。
- 录制前状态必须不在 pending；使用 per-frame command buffer 时每帧先 `vkResetCommandBuffer`（池需带 RESET 标志）再重新录制。
- 相机/场景等单帧提交后 command buffer 变为 executable 状态，可重复提交，但若内容需变化先重置重录。

### Rendering and presentation

#### 同步对象：Semaphore / Fence

- **Semaphore**：GPU 之间/队列之间的同步；有 binary 与 timeline（1.2+）两种。状态 signaled / unsignaled；binary semaphore 一次 signal 后必须被 wait 消费才能再次使用。用于 `vkQueueSubmit` 的 wait/signal 与 `vkQueuePresentKHR` 的 wait。
- **Fence**：CPU 与 GPU 之间的同步，状态 signaled / unsignaled；由 `vkQueueSubmit` 的 fence 参数 signal，CPU 用 `vkWaitForFences` 等待、`vkResetFences` 重置。
- API：`vkCreateSemaphore`、`vkCreateFence`、`vkDestroySemaphore`、`vkDestroyFence`。
- `pWaitDstStageMask`：`vkQueueSubmit` 中每个 wait semaphore 对应的等待阶段（例如等 swapchain image 可用时可设 `COLOR_ATTACHMENT_OUTPUT_BIT`，让 vertex stage 提前跑）。

#### 一帧的提交与呈现流程

1. **等待上一帧槽位完成**：`vkWaitForFences` 等待该 frame slot 的 in-flight fence；`vkResetFences` 重置它（首次创建时可直接创建一个 signaled fence 或首次不 wait）。
2. **获取 swapchain image**：`vkAcquireNextImageKHR(device, swapchain, timeout, acquireSemaphore, fence, &imageIndex)`，拿 `imageIndex` 并 signal `acquireSemaphore`。
3. **录制 command buffer**：重置并重新记录（begin render pass、bind pipeline、draw、end render pass）。
4. **提交命令**：`vkQueueSubmit(queue, 1, &VkSubmitInfo, frameFence)`：
   - `pWaitSemaphores` = acquire semaphore，`pWaitDstStageMask` = `COLOR_ATTACHMENT_OUTPUT_BIT`
   - `pCommandBuffers` = 本帧 command buffer
   - `pSignalSemaphores` = render-finished semaphore（等渲染完毕才能 present）
   - fence = 本帧 in-flight fence（CPU 下次复用帧槽前等待它）
5. **呈现**：`vkQueuePresentKHR(queue, &VkPresentInfoKHR)`：
   - `waitSemaphoreCount`/`pWaitSemaphores` = render-finished semaphore
   - `swapchainCount`/`pSwapchains`/`pImageIndices` = 目标 swapchain 与 image index
   - 返回 `OUT_OF_DATE` / `SUBOPTIMAL` 时进入重建流程。

#### vkAcquireNextImageKHR：为什么同时要 semaphore 和 fence（FAQ）

- acquire 是**两阶段**：
  1. 同步返回阶段：决定给你哪张图，写 `pImageIndex`，安排“可用时 signal”；`timeout` 控制这一步最多等多久。
  2. 异步完成阶段：呈现引擎真正交出 image 后才 signal semaphore/fence。
- **semaphore 给 GPU 队列用**（`vkQueueSubmit` 的 wait list），让渲染等 image 真正可用；**fence 给 CPU 用**（`vkWaitForFences`），让 CPU 知道 acquire 完成。
- 规范要求 **semaphore 与 fence 不能同时为 `VK_NULL_HANDLE`**（`VUID-vkAcquireNextImageKHR-semaphore-01780`）；传入的 binary semaphore 必须处于 unsignaled 且无 pending 操作，fence 必须 unsignaled 且未被其他未完成命令关联。
- 日常帧循环通常只传 semaphore，fence 传 `VK_NULL_HANDLE`：因为 GPU 用 acquire semaphore 就接住了，CPU 复用帧槽靠的是 submit 的 fence，而不是 acquire fence。**不要把 acquire fence 当成帧完成 fence。**
- acquire fence 的少见用途：无 `VK_EXT_swapchain_maintenance1` 时，借“同 image index 的 acquire 完成”反推上一轮 present 交还资源（较脏，且时机偏晚）；有 swapchain maintenance1 的 present fence 后可用更直接方式。`vkQueuePresentKHR` 本身不接受 fence。

#### vkDeviceWaitIdle：语义、坑与替代（FAQ）

- 语义：对设备拥有的**每一个 queue** 等价调用 `vkQueueWaitIdle`，阻塞 CPU 直到该 device 上所有队列的所有已提交工作完成；不覆盖其他 physical device、未提交的录制、host 映射内存 flush，也不保证像素已真正上屏。
- 惯性坑：
  1. **要求对 device 的外部同步**：不能在别的线程还在使用 device 时调用，否则是数据竞争/UB。关停顺序应是“先 join/停掉所有使用 device 的线程 → `vkDeviceWaitIdle` → 逆序销毁”。
  2. **不保证上屏**：present 被处理完 ≠ 显示到屏幕；要确认上屏用 `vkWaitForPresentKHR`（`VK_KHR_present_wait`）或 maintenance1 present fence。
  3. 返回码可能为 `VK_ERROR_DEVICE_LOST`（GPU hang/TDR），此时该 device 上对象都不能再用。
- 合理场景：程序退出清理、低频资源重建/加载关卡、调试同步探针、离线工具/测试。
- 禁止场景：每帧调用、每次 submit 后调用（CPU-GPU 流水线被彻底排空，in-flight 帧数变 1，性能崩塌，相当于拆掉 CPU/GPU 并行）；多线程录制期间调用（UB）；为“保险”随手加。
- 替代：帧循环用 per-frame-slot fence（`vkWaitForFences` 只等对应槽）；只想等某队列用 `vkQueueWaitIdle`（粒度更细）；等第 N 帧完成用 timeline semaphore + `vkWaitSemaphores`；现代引擎“等这一帧”都用这些精确手段。

---

## Frames in flight

- 单帧版本缺陷：必须等上一帧完全执行完才能录/提交下一帧，CPU 与 GPU 串行。
- 若为每个 in-flight frame 独立准备：command buffer、acquire semaphore、render-finished semaphore、in-flight fence（典型 `MAX_FRAMES_IN_FLIGHT = 2`），则 GPU 画第 N 帧时 CPU 可以同时录制/提交第 N+1 帧，形成流水线。
- 提交时 `vkQueueSubmit` 的 fence 对应 frame slot 的 fence；下一轮使用该槽前 `vkWaitForFences` 等待并 reset。
- 注意 semaphore 复用安全：同一 binary semaphore 不能在未消费前再次 signalled；swapchain 图像数量与 frame slot 数不相等时，还需要防止“某张 swapchain image 仍被 GPU 使用就被再次 acquire/渲染”（可增加 per-swapchain-image 的 fences 或在 present 返回后再 acquire）。
- 所有 per-frame 对象在清理时统一销毁，销毁顺序仍是先同步对象使用停止（device wait idle）再逐类销毁。

## Swap chain recreation

- 需要重建的时机：窗口 resize（framebuffer resize 回调）；`vkAcquireNextImageKHR` / `vkQueuePresentKHR` 返回 `VK_ERROR_OUT_OF_DATE_KHR`；`VK_SUBOPTIMAL_KHR` 建议重建（present 结果仍可能接受，但布局不再匹配）。
- 需要重建的资源：swapchain 本身、所有 imageView（swapchain 的）、所有 framebuffer（因为依赖 imageView 和尺寸）。若 pipeline 里写死了 viewport/scissor 则需要重建 pipeline；用动态 viewport/scissor 则不用。
- 重建步骤（教程简化版）：
  1. 处理窗口最小化（extent 为 0 时等待，不能创建 0 尺寸 swapchain）。
  2. 等待设备空闲（`vkDeviceWaitIdle`；更精细做法是用 fence 等旧 swapchain 图像不再使用）。
  3. `cleanupSwapChain`：销毁 framebuffer → 销毁 imageView → 销毁旧 swapchain。
  4. 重新查询 surface capabilities、选择格式/模式/extent，创建新 swapchain（`oldSwapchain` 可指向旧句柄，创建新后销毁旧）、`vkGetSwapchainImagesKHR`、重建 imageView、重建 framebuffer。
- **经典死锁坑**：不要把 `vkResetFences` 放在 acquire 之前且之后可能 early-return —— 如果 acquire 返回 OUT_OF_DATE 提前重建并跳过 submit，被 reset 且永远不会被 signal 的 fence 会让下一次 `vkWaitForFences` 永久阻塞。教程做法是在 acquire 之后、submit 之前紧跟着 reset fence。
- `vkAcquireNextImageKHR` / `vkQueuePresentKHR` 的返回码处理应在主循环与 `recreateSwapChain` 里统一判断，不能只处理 `VK_SUCCESS`。

---

# Vertex buffers

## Vertex input description

1. `VkVertexInputBindingDescription`：描述顶点缓冲的绑定点与步长
   - `binding`：对应 `vkCmdBindVertexBuffers` 的 binding 索引
   - `stride`：每个顶点跨多少字节
   - `inputRate`：`VK_VERTEX_INPUT_RATE_VERTEX` 或 `VK_VERTEX_INPUT_RATE_INSTANCE`
2. `VkVertexInputAttributeDescription`：描述单个顶点属性的解释方式
   - `location`：对应 GLSL 中 `layout(location = N) in ...`
   - `binding`：来自哪个 `VkVertexInputBindingDescription`
   - `format`：如 `VK_FORMAT_R32G32_SFLOAT`、`VK_FORMAT_R32G32B32_SFLOAT`
   - `offset`：该属性在顶点结构体中的字节偏移（可用 `offsetof`）
3. `VkPipelineVertexInputStateCreateInfo`：把上述两个数组交给 pipeline
   - `vertexBindingDescriptionCount` / `pVertexBindingDescriptions`
   - `vertexAttributeDescriptionCount` / `pVertexAttributeDescriptions`

## Vertex buffer creation

1. 创建 `VkBuffer` 对象：

```c
VkBufferCreateInfo:
    VkBufferCreateFlags  flags;
    VkDeviceSize         size;
    VkBufferUsageFlags   usage;       // 如 VK_BUFFER_USAGE_VERTEX_BUFFER_BIT
    VkSharingMode        sharingMode;
    uint32_t             queueFamilyIndexCount;
    const uint32_t*      pQueueFamilyIndices;

vkCreateBuffer / vkDestroyBuffer
```

2. 查询内存需求并分配显存：

- `vkGetBufferMemoryRequirements` → `VkMemoryRequirements { size; alignment; memoryTypeBits; }`
- `vkGetPhysicalDeviceMemoryProperties` → `VkPhysicalDeviceMemoryProperties { memoryTypeCount; memoryTypes[]; memoryHeapCount; memoryHeaps[]; }`
  - 每个 `VkMemoryType` 有 `propertyFlags`（如 `VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT`、`HOST_VISIBLE_BIT`、`HOST_COHERENT_BIT`、`HOST_CACHED_BIT`）和 `heapIndex`；`VkMemoryHeap` 有 `size` 和 `flags`（如 `DEVICE_LOCAL`）。
  - **修正理解**：memory type/heap 不是 CUDA 的 register/local/shared/constant 地址空间分类；它主要是“显存 VRAM（device local）”与“主存/可映射内存（host visible）”以及是否 coherent/cached 等属性，用来决定从哪个 heap 分配并通过 `memoryTypeBits` 过滤。
- 选择合适的 `memoryTypeIndex`：满足 `(memoryTypeBits & (1 << i)) != 0` 且 `memoryTypes[i].propertyFlags` 含所需标志（如 `HOST_VISIBLE | HOST_COHERENT`）。
- `VkMemoryAllocateInfo { allocationSize; memoryTypeIndex; }` → `vkAllocateMemory`。
- `vkBindBufferMemory(device, buffer, memory, offset)` 绑定；`vkMapMemory` / `vkUnmapMemory` 写数据（驱动可能要求对齐，且要 `vkFlushMappedMemoryRanges` 若非 HOST_COHERENT）。
- 使用完毕销毁：`vkDestroyBuffer`，再 `vkFreeMemory`（确认 GPU 不再使用）。Buffer 生命周期独立于 SwapChain，可以一直用到程序结束。

3. 渲染时绑定：`vkCmdBindVertexBuffers(cmd, firstBinding, bindingCount, pBuffers, pOffsets)`，提交命令 buffer 执行。

## Staging buffer（占位，对应教程 Staging buffer 章节）

- 顶点数据往往先在 CPU 可见（host visible）的 staging buffer 中写入，再用 `vkCmdCopyBuffer` 拷贝到 device local 的顶点缓冲，避免 GPU 直接用主机内存导致性能低。

## Index buffer（占位，对应教程 Index buffer 章节）

- 使用 `VK_BUFFER_USAGE_INDEX_BUFFER_BIT` 的 buffer + `vkCmdBindIndexBuffer` + `vkCmdDrawIndexed` 复用顶点。

---

# Uniform buffers

（对应教程 Uniform buffers 章节：先建 `VkDescriptorSetLayout`，再在 pipeline layout 引用，创建 `VkDescriptorPool`/`VkDescriptorSet`，`vkUpdateDescriptorSets` 写入 `VkDescriptorBufferInfo`；每帧 UBO 用 per-frame buffer 避免读写冲突。详见上文 Pipeline layout 一节。）

# Texture mapping

（对应教程 Texture mapping：Images / Image views / Samplers / Combined image sampler。核心关系见上文 Image views 与 VkImageLayout 一节：`VkImage` 存像素，`VkImageView` 描述怎么看，`VkSampler` 描述怎么采，descriptor 里组合 `VkDescriptorImageInfo { sampler, imageView, imageLayout }`。）

# Depth buffering

（`VK_FORMAT_D32_SFLOAT` 等深度格式 + `VK_IMAGE_USAGE_DEPTH_STENCIL_ATTACHMENT_BIT`，attachment `aspectMask = DEPTH_BIT`，render pass 增加 depth attachment 描述与 reference，pipeline 开启 depth test/write。）

# Loading models

（对应教程章节占位：解析 OBJ 等模型数据，建立顶点/索引 buffer、纹理加载与 descriptor 更新。）

# Generating mipmaps

（`vkCmdBlitImage` 逐级生成 mip，注意 layout transition 与每级 blit。）

# Multisampling

（MSAA：swapchain/attachment 采样数改为支持的最大 sample count，添加 resolve attachment 以及 `VkAttachmentReference` resolve，pipeline `rasterizationSamples` 同步修改。）

# Compute shader

（对应教程后续/扩展章节占位。）

---

# 附录：Object Model

dispatchable vs non-dispatchable handle 的设计依据不是“与硬件相关就是 handle，纯软件就是 struct”：

- dispatchable 共 5 种（`VK_DEFINE_HANDLE`）：`VkInstance`、`VkPhysicalDevice`、`VkDevice`、`VkQueue`、`VkCommandBuffer`。它们必须可被解引用用于 loader 分发（拿到 dispatch table）。
- non-dispatchable（`VK_DEFINE_NON_DISPATCHABLE_HANDLE`）有几十种（不同版本/扩展数量不同，早期资料记为 45+）：`VkImage`、`VkBuffer`、`VkImageView`、`VkPipeline`、`VkSwapchainKHR` 等。
- 64 位平台二者在类型层面均为不完整类型指针；32 位平台 non-dispatchable 退化为 `uint64_t`，以保持 8 字节统一 ABI。
- 均为 opaque 类型，只作为 API 句柄传递，应用不可解引用或假设内部布局；non-dispatchable 是否为真实地址由实现定义（可能是指针，也可能是索引/ID）。

vulkan 结构体几个大类：

- `VkStructureType`：枚举所有扩展/核心结构体类型 ID（1.4 时代已超千个），用于 `sType` 校验与 `pNext` 链遍历。
- `VkxxxFeatures`：通常以 `VkStructureType sType; void* pNext;` 开头，字段是 VkBool32 功能开关。
- `VkxxxProperties`：通常以 `VkStructureType sType; void* pNext;` 开头，字段是只读属性。
- `VkxxxInfo`：通常以 `VkStructureType sType; const void* pNext;` 开头，用于创建或调用参数。
- `VkxxxCreateInfo`：在 Info 基础上再加 `VkxxxCreateFlags flags`。

---

# 附录：名词术语

## pass pipeline draw-call

1. **Draw call**：调用 `gl*Draw*` 一类函数启动渲染管线；在 Vulkan 中对应 `vkCmdDraw` / `vkCmdDrawIndexed` 等录进 command buffer 的命令。
2. **Rendering pipeline**：从输入顶点到最终生成图像的完整流程；Vulkan 中固化为 `VkPipeline` 对象。
3. **render pass**：图形学里常指“渲染阶段”；Vulkan 里 `VkRenderPass` 是包含附件槽位元信息、subpass 拓扑与同步依赖的渲染通道描述模板（两者不等价，见 Render passes 一节）。

## image / image-view / swap-chain / texture / framebuffer / attachment / renderpass

1. **VkImage**：结构化像素数据（格式/尺寸/mip/层/layout/usage）；普通 Image 由 `vkCreateImage` 创建后还需绑定 `VkDeviceMemory`；**swapchain 的 VkImage 由 swapchain 创建并由 `vkGetSwapchainImagesKHR` 获取**，无需也不可手动创建/销毁。
2. **VkImageView**：如何看待这块内存（viewType、format、swizzle、子资源范围、aspect）；是 descriptor、framebuffer attachment 等真正消费的句柄。
3. **VkSwapchainKHR**：一组可呈现图像，用来向 `VkSurfaceKHR` present 渲染结果。
4. **texture**：概念而非对象，通常指 Image + DeviceMemory + ImageView（+ Sampler）。
5. **attachment**：Render pass 中的逻辑槽位声明（`VkAttachmentDescription`）；在 Framebuffer 中绑定到具体 `VkImageView`。
6. **VkFramebuffer**：包含 `VkImageView` 数组以及所属 `VkRenderPass` 和尺寸，每个 swapchain image 对应一个。
7. **VkRenderPass**：包含 attachment 元信息、subpass、依赖，用于创建 `VkPipeline` 和 `VkFramebuffer`（Vulkan 1.3+ 可用 dynamic rendering 替代）。

---

# 附录：几个名词的解析

## enumerate 是枚举有什么东西，get 是获取某个东西的内容

`vkEnumerate*` 主要出现在 instance / physical device 的 layer、extension、device、queue family 等列表查询：

1. PhysicalDevices
2. InstanceExtensionProperties
3. DeviceExtensionProperties
4. InstanceLayerProperties
5. InstalledVersion / InstanceVersion
6. PhysicalDeviceGroups / PhysicalDeviceGroupsKHR
7. PhysicalDeviceQueueFamilyPerformanceQueryCountersKHR

`vkGet*` 有 180+，常见如：

1. PhysicalDeviceProperties / PhysicalDeviceProperties2
2. PhysicalDeviceFeatures / PhysicalDeviceFeatures2
3. PhysicalDeviceMemoryProperties
4. PhysicalDeviceQueueFamilyProperties
5. InstanceProcAddr / DeviceProcAddr
6. DeviceQueue
7. SwapchainImagesKHR
8. BufferMemoryRequirements / ImageMemoryRequirements
9. PhysicalDeviceSurfaceSupportKHR / SurfaceCapabilitiesKHR / SurfaceFormatsKHR / SurfacePresentModesKHR

- `Enumerate` 通常是“先传 null 查数量，再分配数组传进去”的两段式；拿到的 handle（PhysicalDevice 等）属于借来的，不销毁。

## Instance / Layer / Extension / PhysicalDevice / Feature / QueueFamily 核心概念对比

| 概念 | 中文 | 比喻 | 目的与关键点 |
|---|---|---|---|
| **Instance** | 实例 | 公司总部 | 连接 App 与 Vulkan 驱动。全局上下文，包含应用信息、启用的 instance layer 和 instance extension。 |
| **Layer** | 层 | 质量检测部门/翻译官 | 用于调试、验证、监控，在调用链中注入额外代码；现代 Vulkan 仅 instance 级。 |
| **Extension** | 扩展 | 公司的特殊技能 | 提供额外 API 功能（新函数/结构体/枚举），分 instance 扩展与 device 扩展；支持不等于启用，必须显式启用。 |
| **Physical Device** | 物理设备 | 办公室里的具体电脑硬件 | 代表具体 GPU，只读；查询 Properties、Features、Extensions、Queue Families、Memory。 |
| **Feature** | 功能 | 硬件部件的开关 | 核心 API 上的可选能力开关，查询在物理设备，启用必须在逻辑设备创建时显式打开。 |
| **Queue Family** | 队列家族 | 硬件里的不同专业部门 | 按能力分组的队列集合（graphics/compute/transfer 等），成员 Queue 是逻辑设备级对象。 |

### 详细分解与比较

#### 1. Vulkan Instance（实例）

- 应用的起点，包含全局状态，是 App 与 Vulkan 驱动之间的桥梁。
- 第一个创建的对象，`vkCreateInstance`。
- 包含/指定：应用信息（`VkApplicationInfo`）、要启用的 instance 层（如验证层）、instance 扩展（如 `VK_KHR_surface`、平台 surface 扩展、`VK_EXT_debug_utils`）。
- 不绑定任何硬件；有了 instance 才能枚举 physical device。

#### 2. Layers（层）

- 可插入的 hook，用于拦截、监控或增强 Vulkan API 调用，主要面向开发阶段。
- 验证层（Validation Layers）最重要：检查参数错误、内存泄漏、线程安全等；还有 API 转储层等。
- 作用范围：现代 Vulkan 所有层都在 instance 级别启用，作用于 instance 和其所有 device；device layer 概念已废弃。

#### 3. Extensions（扩展）

- 核心 API 之外的功能扩展；核心精简，许多高级功能由扩展提供。
- **Instance 扩展**：创建 Instance 时启用（`ppEnabledExtensionNames`），通常与平台/窗口系统/调试有关（`VK_KHR_surface`、`VK_KHR_win32_surface`、`VK_EXT_debug_utils`）。
- **Device 扩展**：创建 Logical Device 时启用，与具体硬件功能有关（`VK_KHR_swapchain`、`VK_KHR_dynamic_rendering`、光追扩展等）。
- 必须先查询支持的扩展再显式启用。

#### 4. Physical Device（物理设备）

- 系统中一个具体 Vulkan 兼容硬件，创建 Instance 后 `vkEnumeratePhysicalDevices` 枚举。
- 查询能力：
  - Properties：`vkGetPhysicalDeviceProperties` → 名称、类型、驱动版本、API 版本、厂商 ID 等。
  - Features：`vkGetPhysicalDeviceFeatures` → 布尔开关（`geometryShader`、`samplerAnisotropy` 等）。
  - Extensions：`vkEnumerateDeviceExtensionProperties` → 设备扩展列表。
  - Queue Families：`vkGetPhysicalDeviceQueueFamilyProperties` → 队列家族及操作能力。
- 只读；依据其结果选择并创建逻辑设备。

#### 5. Features（功能）

- 核心 Vulkan 规范内的硬件功能开关（`VkPhysicalDeviceFeatures` 以及 `pNext` 链上的 `VkPhysicalDeviceVulkan11Features` 等）。
- 与 Extension 区别：Feature 是核心 API 的可选行为/能力开关；Extension 是核心之外的附加 API 面。
- 即使物理设备支持（查询为 `VK_TRUE`），也必须在创建 Logical Device 时显式启用（`pEnabledFeatures` 或 `pNext` 的 `VkPhysicalDeviceFeatures2`），否则逻辑设备上不可用。

#### 6. Queue Family 与 Queue

- Queue Family 按硬件执行能力分组：图形家族、计算家族、传输家族等；也可一个 family 同时支持多种位。
- Queue 是 queue family 的具体实例；提交 command buffer 给 queue，硬件从 queue 取出执行。
- 先 `vkGetPhysicalDeviceQueueFamilyProperties` 查询，创建逻辑设备时通过 `VkDeviceQueueCreateInfo` 请求队列，再用 `vkGetDeviceQueue` 获取句柄。
- 选择设备时还要检查目标 queue family 是否支持 present 到 surface（`vkGetPhysicalDeviceSurfaceSupportKHR`）。

### 创建流程与关系总结

1. 创建 Instance：填应用信息，指定启用的 instance layers 和 instance extensions，调用 `vkCreateInstance`。
2. 枚举选择 Physical Device：`vkEnumeratePhysicalDevices`，检查 properties、features、device extensions（`VK_KHR_swapchain` 等）、queue families（是否支持 graphics 与 present）。
3. 创建 Logical Device：选定 physical device，启用 device extensions 和 features（`pEnabledFeatures` / `pNext` 链），填写队列创建信息，调用 `vkCreateDevice`。
4. 获取队列：`vkGetDeviceQueue`。

**总结**：
- Instance 是入口；Layer 是开发时的保障（instance 级）；Extension 分 instance/device 两级；
- 用 Physical Device 查询一切能力（Properties、Features、Extensions、Queue Families、Memory）；
- 根据查询结果在创建 Logical Device 时显式启用 Extensions 和 Features；
- Queue Family 决定任务被哪类硬件单元执行，Queue 是具体提交入口；
- 能力查询在 physical，能力启用与兑现都在 logical device。

---

# 附录：question lists（原问题清单与简要索引）

1. layer vs extension vs feature vs property vs queue → 见 Setup 与附录概念对比；layer 为 instance 级 hook；extension 分两级；feature 是核心能力开关，查询在 physical、启用在 logical；property 是只读属性；`VkQueueFlagBits` 表示 queue family 支持的队列能力。
2. `vkxxxGetyyy` vs `vkxxxEnumerateyyy` → Enumerate 枚举列表（physical device/extension/layer 等）；Get 获取某个对象的具体属性/内容或句柄（如 `vkGetDeviceQueue`、`vkGetSwapchainImagesKHR`）。
3. 不同阶段 OpenGL 变量通过 name/location/binding/index 哪个链接 → GLSL 用 `layout(location)`/`binding`/`set` 显式固定，Vulkan 无按名字运行时查找。
4. `VkPipelineLayout` 干啥的 → 资源接口契约，见 Pipeline layout（descriptor set + push constant）。
5. multisample → 见 Multisampling。
6. image/imageView/framebuffer/attachment/texture 关系 → 见 Image views 与附录。
7. allocate vs create vs bind vs map vs unmap vs destroy → create 创建对象壳；allocate 分配内存；bind 绑定内存/资源；map/unmap 映射到 CPU 地址；destroy 销毁对象；free 释放内存；执行顺序与同步约束见所有权一节。
8. instance extension vs device specific extension → 见 Extension 和 Feature 一节。
9. instance layer vs device layer → 现代 Vulkan 只有 instance layer，device layer 已废弃。
10. Vulkan 如何实现多线程 → 关键是 command buffer 可多线程并行录制，且 queue submit 可多线程（需外部同步）与 per-thread command pool。
11. 实例/物理设备/设备/队列/队列族/layer/extension/feature/property → 见附录概念对比。
12. 其他问题已由 FAQ 补充：surface/swapchain/display plane、非 dispatchable handle、render pass/subpass dependency、dynamic rendering、acquire semaphore/fence、`vkDeviceWaitIdle` 等。

学习方式备忘：看 pdf，同时查找资料加深理解，反复添加 struct 里的细节，建立思维导图：
1. 有哪些概念
2. 这些概念是什么
3. 相互之间如何联系

补充记录：11 个 layer（好像没在 api 里写出来）；6 个 queue family（也没见 api 里有，见 `queue类型.png`）；`VK_KHR_SWAPCHAIN_EXTENSION_NAME` 的命名模式为 `VK_<org>_<name>_EXTENSION_NAME`，Vulkan 1.4 左右扩展数量 380 个左右。
