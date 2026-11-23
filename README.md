# Holocubic NES Dynamic Module

这是一个给 Clocteck Holocubic / cubic Lua 固件使用的 NES 动态模块。模块会被 ESP-ELFLoader 加载为 `nes.so`，Lua app 通过 `require("/sd/modules/nes.so")` 调用它。
只能在Clocteck Holocubic 设备上运行，可以参考视频 https://www.bilibili.com/video/BV1Jv5v6TED9。


设备资料：[HoloCubic 平台介绍](https://clocteck.com/pages/holocubic) · [ClocTeck 官网](https://clocteck.com/)

## 特性

- 以 `module_host_api_v1` 作为唯一宿主 ABI。
- 通过 ESP-ELFLoader 构建和加载 `.so`。
- 示例 Lua app 支持从 `/sd/nes` 扫描 ROM，并使用 Xbox BLE 手柄映射 NES 输入。
- 内置 2A03 APU 模拟（脉冲 ×2 / 三角 / 噪声 / DMC），音频优先经宿主 `host.audio` 输出，不可用时回退 Lua 拉取模式。
- 在设备上可以跑到50帧左右
- 当前支持 mapper：`0, 1, 2, 3, 4, 7, 15, 69, 226`。

## 目录结构

```text
.
├── core/                  NES CPU/PPU/APU/cartridge/mapper 核心
├── main/                  ESP-ELFLoader 模块入口和 ESP-IDF component 配置
├── port/                  面向 NES core 的 Arduino 兼容接口
├── runtime/               C 接口到 C++ NES core 的运行时桥接
├── video/                 RGB565 显示输出封装
├── docs/
│   └── module_host_api_v1.md
├── examples/
│   └── nes-gamepad.lua    Holocubic Lua 示例 app
├── include/
│   └── module_abi.h       动态模块 host ABI
├── config.h
├── debug.h
├── nes_config.h           NES 运行配置
├── nes_types.h
├── CMakeLists.txt
├── LICENSE
└── README.md
```

## 外部依赖

构建需要：

- ESP-IDF，并已设置 `IDF_PATH`；
- `espressif/elf_loader` 组件，`main/idf_component.yml` 会声明该依赖；
- 与目标固件一致的 `module_abi.h`，仓库内已带一份当前 ABI；


`module_abi.h` 查找顺序：

1. CMake 参数 `-DMODULE_ABI_DIR=/path/to/src/dynmod`；
2. 环境变量 `CUBICLUA_ROOT` 指向的 `$CUBICLUA_ROOT/src/dynmod/module_abi.h`；
3. 仓库内 `include/module_abi.h`；
4. 原工程内嵌路径 `../../../../src/dynmod/module_abi.h`。

## 编译
具体构建方法可以参考ESP elf-loader 官方说明
PowerShell 示例：

```powershell
Set-Location "E:\cubicsrc\开源APP\nes"
$env:CUBICLUA_ROOT="E:\cubicsrc\cubic_lua\cubic_arduino\cubic-develop"
idf.py set-target esp32s3
idf.py menuconfig
idf.py build
```

如果不使用 `CUBICLUA_ROOT`，直接传入 ABI 目录：

```powershell
Set-Location "E:\cubicsrc\开源APP\nes"
idf.py "-DMODULE_ABI_DIR=E:\cubicsrc\cubic_lua\cubic_arduino\cubic-develop\src\dynmod" build
```

需要在 menuconfig 中确认 ESP-ELFLoader 的 shared object 动态加载选项已启用：

```text
CONFIG_ELF_DYNAMIC_LOAD_SHARED_OBJECT=y
```

仓库的 `sdkconfig.defaults` 已默认启用这个选项；如果本地已有旧 `sdkconfig`，仍需要在 menuconfig 中确认一次。如果这个选项关闭，`project_so(nes)` 不会创建 `so` target，也不会生成 `build/nes.so`。

成功后产物位于：

```text
build/nes.so
```

说明：`esp-elf-loader` 1.3.x 的 `project_so()` 默认只直接收集 C 源文件。本项目的 C++ NES core 会先编译进 `esp-idf/main/libmain.a`，再由根目录 `CMakeLists.txt` 通过 `ELF_LIBS` 链接进 `nes.so`。

## 部署和运行

把文件复制到 SD 卡：

```text
/sd/modules/nes.so
/sd/apps/nes-gamepad.lua
/sd/nes/your_game.nes
```

最小 Lua 用法：

```lua
local nes = require("/sd/modules/nes.so")

local header, err = nes.read_header("/sd/nes/demo.nes")
if not header then
  print(err)
  return
end

local emu, err = nes.create({
  rom = "/sd/nes/demo.nes",
  fps = 60,
  autorun = true,
  video = { x = 32, y = 0 },
})
if not emu then
  print(err)
  return
end

emu:start()
emu:set_input_mask(nes.PAD_START)
```

示例 app：

```lua
dofile("/sd/apps/nes-gamepad.lua")
```

示例 app 默认：

- 从 `/sd/nes` 扫描 `.nes` 文件；
- 从 `/sd/modules/nes.so` 加载模块；
- 使用 Xbox BLE 手柄；
- `HOME` 长按从游戏返回选择页，再长按退出 app。

## Lua API

模块级：

```lua
nes.VERSION
nes.WIDTH
nes.HEIGHT
nes.AUDIO
nes.EMULATOR_CORE
nes.PAD_A
nes.PAD_B
nes.PAD_SELECT
nes.PAD_START
nes.PAD_UP
nes.PAD_DOWN
nes.PAD_LEFT
nes.PAD_RIGHT
nes.read_header(path)
nes.create([opts])
nes.info()
```

`emu` 对象：

```lua
emu:load(path)
emu:start()
emu:stop()
emu:pause()
emu:resume()
emu:reset()
emu:init([level])
emu:step([frames])
emu:info()
emu:input()
emu:set_input_mask(mask)
emu:clear_input()
emu:read_audio([max_bytes])
```

NES 手柄 bit mask：

```text
bit 0  A
bit 1  B
bit 2  SELECT
bit 3  START
bit 4  UP
bit 5  DOWN
bit 6  LEFT
bit 7  RIGHT
```

## 音频

`nes.AUDIO == true` 表示模块已内置 APU 模拟。音频默认开启（22050Hz / 16bit / 单声道 / 音量 80%），后端按顺序探测：

1. 宿主 `host.audio.begin / write / end` 都存在且 `begin` 返回 `MODULE_OK` → `emu:info().audio_backend == "host"`，模块直接推流；
2. 否则、且 `audio.lua_fallback` 没被关掉（默认开）→ `audio_backend == "lua"`，走模块内环形队列，需要 Lua app 周期调用 `emu:read_audio()` 取走 PCM，否则队列写满会丢数据；
3. 两条都不成立 → `audio_backend == "none"`，无声，原因记在 `emu:info().audio_error`（模拟照常跑）。

后端只在 `begin()` 时定一次，运行中不会从 `"host"` 切到 `"lua"`。

音频选项只能在 `nes.create` 里给（`emu:start()` 不接受任何选项），都可省略，`audio = false` 是整体关闭的简写：

```lua
local emu = nes.create({
  rom = "/sd/nes/demo.nes",
  audio = {
    enabled = true,        -- false 只跑画面
    lua_fallback = true,   -- 允许回退到 emu:read_audio() 拉取模式
    volume = 80,           -- 1..100
    queue_bytes = 32768,   -- 4096..131072，仅 lua 后端有意义
  },
})
```

关于格式与音量的两个坑（都是当前实现的限制，不要照着 clamp 范围随便填）：

- `audio.rate` / `audio.bits` / `audio.channels` 仍然可以传（保持向后兼容），但**会被忽略**：格式恒为 22050Hz / 16bit / 单声道。APU 固定按 `core/apu2A03.h` 的 `SAMPLE_RATE = 22050` 生成 `int16_t[AUDIO_BUFFER_SIZE=256]` 单声道采样，链路上没有重采样和格式转换，所以 `apply_options()` 直接丢弃这三个值，`NesAudioOut::begin()` 也会把 spec 收敛回真实格式。`emu:info()` 里 `audio_rate/audio_bits/audio_channels` 报告的就是实际生效的值。要真支持多格式得先在 `audio/nes_audio_out.*` 里加转换。
- `volume = 0` 就是静音。（旧版本里 `NesCoreRuntime::start()` 会把 0 当成"未设置"改回 80，已修。）也可以用 `audio = false` / `audio.enabled = false` 彻底关掉音频，那样还会省掉 APU 任务和队列开销。

`emu:read_audio([max_bytes])` 返回 PCM 二进制字符串；`max_bytes` 默认 4096、clamp 到 256..8192 并按帧长对齐，没有数据时返回空串。

`emu:info()` 里可用于排查音频的字段：`audio_enabled`、`audio_requested`、`audio_active`、`audio_backend`、`audio_error`、`audio_lua_fallback`、`audio_rate`、`audio_channels`、`audio_bits`、`audio_volume`、`audio_queue_bytes`、`audio_queued_bytes`、`audio_dropped_bytes`。音频出错不会中断模拟，运行时只记录 `audio_error` 并关掉音频继续出画面。

## Host API 使用范围

`nes.so` 当前使用这些 host API：

```text
host.sd.begin / open
host.file.read / seek / position / size_bytes / available / close
host.display.width / height / acquire / start_write / push_image_dma / end_write / release
host.audio.begin / write / end        # 可选，缺失时音频回退 Lua 拉取模式
host.time.millis / micros / delay
host.task.create / remove / yield / delay
host.heap.malloc / calloc / free / free_size / largest_free_block
host.serial.print / println
host.lua.*
```

输入由 Lua app 读取手柄状态后映射成 NES 8-bit mask，再通过 `emu:set_input_mask(mask)` 下发给 core。

其中 `start_write / push_image_dma / end_write` 是 TFT_eSPI 风格的 DMA 分块推屏语义。`module_host_api_v1` 的完整说明见 [docs/module_host_api_v1.md](docs/module_host_api_v1.md)。

## 当前限制

- 音频已接入（`nes.AUDIO == true`），但回退到 `"lua"` 后端时必须由 Lua app 主动调用 `emu:read_audio()`，否则听不到声音且 `audio_dropped_bytes` 持续增长；自带的 `examples/nes-gamepad.lua` 目前**没有**消费这个队列，所以宿主没有 `host.audio` 时示例是无声的。
- 音频格式固定 22050Hz / 16bit / 单声道，`audio.rate/bits/channels` 会被忽略（见「音频」一节）。
- 帧率还没到 60fps（设备实测 50 帧左右），默认开启隔帧渲染（`nes_config.h` 的 `FRAMESKIP`）。
- NES 2.0 ROM 暂不支持。
- `module_abi.h` 必须和宿主固件完全匹配，否则可能加载失败或运行异常。

## 致谢

感谢 [Anemoia-ESP32](https://github.com/Shim06/Anemoia-ESP32) 对 ESP32 NES core、mapper 支持和性能优化方向的启发。本项目将相关思路整理为 Holocubic/cubic Lua 固件可动态加载的 `nes.so` 模块形态。本项目的 NES CPU、PPU、mapper 和渲染链路参考了 Anemoia-ESP32 ，本项目也采用 GPL-3.0 协议，见 [LICENSE](LICENSE)。
