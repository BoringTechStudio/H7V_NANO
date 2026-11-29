# DCMI 摄像头取图显示 / DCMI camera to LCD demo

通过 DCMI + DMA 采集摄像头图像，按屏的实际尺寸等比缩放后居中显示在 SPI 接口的 ST7789 屏上，并在底部显示帧率。摄像头驱动支持 OV5640 / OV2640（工程内同时带有 OV7670 / OV7725 驱动）。

Captures frames from a camera through DCMI + DMA, scales them to fit the SPI ST7789 panel and shows an FPS read-out at the bottom. OV5640 / OV2640 are the tested sensors (OV7670 / OV7725 drivers are also included).

## 硬件 / Hardware

| 项目 | 说明 |
| --- | --- |
| MCU | STM32H750VBT6 |
| 摄像头 | OV5640 或 OV2640（SCCB 配置，**QVGA 320×240** RGB565，`CAM_USE_QVGA` 可切回 HQVGA 240×160） |
| 屏幕 | ST7789：**1.47" / 2.0" / 2.4"** 由 `CAM_LCD_TYPE` 选择（2.0 与 2.4 寸同为 320×240），当前 `LCD_ROTATE_0`（不旋转） |
| 显示方式 | 三种模式可选：`CAM_SCALE_MODE` 0=cover 铺满 / 1=fit 完整 / **2=1:1 不缩放（最清晰，默认）** |
| XCLK | TIM1_CH1 PWM 输出（PA8） |
| 串口 | USART1，PA9 / PA10，115200 8N1 |

### 摄像头 / DCMI 引脚

| 信号 | MCU | 信号 | MCU |
| --- | --- | --- | --- |
| DCMI_HSYNC | **PA4** | DCMI_PCLK | **PA6** |
| DCMI_VSYNC | **PB7** | DCMI_XCLK | **PA8**（TIM1_CH1） |
| DCMI_D0 / D1 | **PC6 / PC7** | DCMI_D2 / D3 | **PE0 / PE1** |
| DCMI_D4 | **PE4** | DCMI_D5 | **PB6** |
| DCMI_D6 / D7 | **PE5 / PE6** | DCMI_D8 | **PE3** |
| SCCB_SCL | **PB8**（I2C1） | SCCB_SDA | **PB9**（I2C1） |

### LCD 引脚（SPI1）

| LCD_SCL | LCD_SDA | LCD_CS | LCD_DC | LCD_RST | LCD_PWR |
| --- | --- | --- | --- | --- | --- |
| **PB3** | **PB5** | **PB6** | **PB4** | **PD6** | **PD3** |

## 编译 / Build

- Keil MDK：`MDK-ARM/DCMI2LCD_OV5640_OV2640.uvprojx`
- 命令行：`UV4.exe -b MDK-ARM\DCMI2LCD_OV5640_OV2640.uvprojx -j0 -o build.log`
- 当前状态：**0 Error / 0 Warning**

## 运行 / Expected

上电后屏幕持续显示摄像头画面：**驱动不旋转**，画面等比放大**铺满整屏**，底部黑底白字显示 `xxFPS`。

`CAM_ROTATE_90` 控制是否把图像数据软件转 90°（驱动仍为 `LCD_ROTATE_0`，不会引入斜纹），`CAM_SCALE_MODE` 控制缩放：

| `CAM_SCALE_MODE` | 含义 | 2.4" 240×320 + `CAM_ROTATE_90=1` 时 |
| --- | --- | --- |
| 0 | cover：铺满，裁掉多余 | 1.50×，全屏 |
| 1 | fit：整幅可见 | 1.00×，160×240 居中 |
| **2** | **1:1：无缩放，最清晰** | 1×，160×240 居中（无插值） |

## 代码结构 / Files

| 文件 | 作用 |
| --- | --- |
| `Core/Src/main.c` | 外设初始化、LCD 初始化、摄像头初始化、DCMI 连续模式 DMA 启动、刷屏主循环 |
| `Core/Src/dcmi.c` / `dma.c` / `tim.c` / `i2c.c` / `spi.c` | CubeMX 外设配置 |
| `BSP/Camera/camera.c` | 统一摄像头接口（识别、寄存器读写、帧率统计） |
| `BSP/Camera/ov5640.c` / `ov2640.c` | 传感器初始化序列（`ov*_regs.c` 为寄存器表） |
| `BSP/LCD_ST7789/*` | ST7789 驱动（`lcd_show_picture()` 直接刷 RGB565 图像） |

## 说明 / Notes

- 帧缓存 `s_frame[240][160]`（RGB565）按 **32 字节对齐**，DCMI 帧中断里做 `SCB_InvalidateDCache_by_Addr()`，因此开了 D-Cache 也不会花屏。
- 采集用 `DCMI_MODE_CONTINUOUS` + 循环 DMA：DCMI 持续往 `s_frame` 写，主循环每帧读一次同一块缓存，帧率最高；快速摇动镜头时可能出现轻微撕裂/斜纹，这是「单缓冲 + 无 TE 同步」的固有限制（彻底消除需要双缓冲或接 TE 引脚做同步）。
- **铺满屏幕的实现**（`Cam_SetupDisplay()` + `Cam_DrawFrame()`）：从 `lcd_desc.hw->width/height` 读实际分辨率，按 **cover** 取 `max(屏宽/帧宽, 屏高/帧高)` 缩放，超出部分居中裁切；采样表 `s_col_map / s_row_map` 启动时算好（含裁剪偏移），每行一次 `lcd_write_bulk()`，全整数运算。
- **软件转 90°**（`CAM_ROTATE_90 = 1`）：LCD 驱动保持 `LCD_ROTATE_0`（无斜纹），只把采样改成转置——一条目标行 = 一列源数据（`rotated(u,v) = frame(v, CAM_FRAME_HEIGHT-1-u)`，顺时针 90°），有效源尺寸变 160×240，竖屏只需 1.3~1.5× 即可铺满。
- **帧缓存位置**：QVGA 一帧 153.6 KB，DTCM 只有 128 KB → `CAM_FRAME_IN_SRAM = 1` 时用 `__attribute__((section("CAM_FRAME_SRAM")))` 把它放到 **AXI SRAM 0x24000000**，由 `MDK-ARM/cam_frame_sram.sct`（uvprojx 中 `umfTarg=0` + `ScatterFile`）定位；map 里可确认 `s_frame 0x24000000 153600`。AXI SRAM Cacheable，帧中断的 `SCB_InvalidateDCache_by_Addr()` 保证数据一致性。
- **缩放模式**（`CAM_SCALE_MODE`）：0=cover（裁边铺满）、1=fit（整幅可见）、2=**1:1（默认，清晰度最高）**——采样表退化为恒等映射，每个屏幕像素对应一个传感器像素，无插值、无重复行列。
- **切换屏幕**：改 `CAM_LCD_TYPE`（`LCD_1_47_INCH` / `LCD_2_00_INCH` / `LCD_2_40_INCH`）、`CAM_LCD_ROTATE`、`CAM_ROTATE_90`、`CAM_SCALE_MODE` 四个宏即可，布局自动重算。
- 刷屏时 `lcd_set_address()` 只对整屏开一次窗口，之后每行拼好 `s_line[320]` 再 `lcd_write_bulk()`；不需要 320×172 的整帧缓存（省 110 KB RAM），速度也比逐点绘制快得多。
- 想要「整幅可见、不裁切」，把 `DISP_SRC_X / DISP_SRC_Y` 换成 X/Y 独立缩放的拉伸公式即可，画面会被轻微横向拉伸。
- 分辨率由 `CAM_FRAME_WIDTH / CAM_FRAME_HEIGHT / CAM_FRAMESIZE`（默认 `FRAMESIZE_HQVGA`）统一控制；改大时注意 DTCM 128 KB 的限制（QVGA 就要 150 KB，放不下，需要把缓存搬到 AXI SRAM）。
- 帧率统计窗口固定 1000 ms（`CAM_FPS_WINDOW_MS`），主循环只在 `s_frame_ready` 置位时刷一次屏。
- 若画面全黑：先确认 SCCB 上能读到摄像头 ID（`Camera_read_id()`），再查 XCLK 与 DCMI 引脚。
