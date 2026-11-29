# SPI LCD 示例 / SPI LCD (ST7789) demo

通过 SPI6 驱动 1.47 寸 ST7789 IPS 屏（320 × 172），显示板卡信息与一个每秒递增的计数器。

Drives a 1.47" ST7789 IPS panel (320 × 172) over SPI6 and shows board information plus a 1 Hz counter.

## 硬件 / Hardware

| 项目 | 说明 |
| --- | --- |
| MCU | STM32H743VIT6 |
| 屏幕 | ST7789 / ST7789V，1.47 寸，320 × 172，RGB565 |
| 接口 | SPI6（单向 MOSI，速度见 `spi.c`） |
| 背光 | `LCD_PWR` 直接控制（低电平点亮，见 `lcd_io_desc.bl.invert`） |

| LCD 引脚 | MCU 引脚 | 说明 |
| --- | --- | --- |
| LCD_SCL | **PB3** | SPI 时钟 |
| LCD_SDA | **PB5** | SPI 数据 (MOSI) |
| LCD_CS | **PD7** | 片选 |
| LCD_DC | **PB4** | 数据 / 命令 |
| LCD_RST | **PD4** | 复位 |
| LCD_PWR | **PD3** | 电源 / 背光 |

## 编译 / Build

- Keil MDK：`MDK-ARM/SPI_LCD.uvprojx`
- 命令行：`UV4.exe -b MDK-ARM\SPI_LCD.uvprojx -j0 -o build.log`
- 当前状态：**0 Error / 0 Warning**

## 运行 / Expected

屏幕（旋转 90°，横屏）自上而下显示：

```
> Boring_TECH
> IPS LCD 1.47inch 320x172
> STM32H743VIT6
> 2024/4/1
> count:0        <- 每秒 +1
```

## 代码结构 / Files

| 文件 | 作用 |
| --- | --- |
| `Core/Src/main.c` | 屏幕对象初始化、横幅（`Lcd_ShowBanner()`）、计数器刷新 |
| `BSP/LCD_ST7789/lcd.h` | 公共 API：`lcd_init_dev / lcd_print / lcd_clear / lcd_fill / lcd_show_picture` |
| `BSP/LCD_ST7789/lcd_core.c` | ST7789 初始化序列、窗口、绘图原语 |
| `BSP/LCD_ST7789/lcd_port.c` | SPI + GPIO 底层（`lcd_io` 描述符，含背光极性 `invert`） |
| `BSP/LCD_ST7789/lcd_font.c` | 字库 |

## 说明 / Notes

- 布局参数集中在 `main.c` 的 `USER CODE BEGIN PD`：`LCD_TEXT_X / LCD_TEXT_Y0 / LCD_LINE_STEP / LCD_REFRESH_MS`，改这里即可调整排版。
- 背光约定：`gpio_io.invert = 0` + `lcd_io_bl(io, 0)`，即引脚拉低点亮（与 H743ZIT6 / G474 各板一致）。
- `lcd_print()` 走的是自定义 `vsnprintf` 风格格式化，支持 `%d / %u / %s / %c / %x`。
