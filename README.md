# satline-os-esp32c3-oled-nds-
ESP32-C3 + OLED 智能显示终端 - WiFi配网，手机编辑屏幕文字 - 支持中文显示 - EEPROM自动保存
# SatLine OS

ESP32-C3 + OLED 无线文字显示器

## 功能
- 手机连接热点，网页编辑屏幕内容
- 支持中文
- 断电保存

## 接线
| OLED | ESP32-C3 |
|------|----------|
| VCC  | 3.3V     |
| GND  | GND      |
| SCL  | GPIO5    |
| SDA  | GPIO4    |

## 使用
1. 烧录代码
2. 连接WiFi: `SatLine_Config` (无密码)
3. 打开浏览器，输入文字
4. 屏幕同步显示

## 依赖
- U8g2lib
- DNSServer
- WebServer
