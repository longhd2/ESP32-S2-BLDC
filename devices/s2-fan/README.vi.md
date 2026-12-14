# ESP32-S2 Mini + EC11
Chuyển từ ngoviet/esp32-esphome-bldc-smart-fan, commit dbb1b336315d6738c44342621df75771f0ec34fa; giữ LICENSE MIT.

## Đấu dây
| ESP32-S2 Mini | Chức năng |
|---|---|
| GPIO4 | Qua 2,2 kΩ vào B transistor S8050/2N2222 |
| GPIO5 | EC11 A/CLK |
| GPIO6 | EC11 B/DT |
| GPIO7 | EC11 SW |
| 3V3 | VCC module EC11 nếu có |
| GND | GND EC11 và âm nguồn động cơ |

Transistor: E nối GND chung, C nối CLK động cơ; điện trở 10 kΩ nối B–E. Kiểm tra đúng chân B/C/E của linh kiện. Dùng khi đã xác nhận CLK là đầu vào có kéo lên 5 V. EC11 rời dùng chân chung và chân còn lại công tắc nối GND, không cần VCC.

Động cơ cấp 24 V vào VCC–GND, ESP32 cấp USB riêng khi thử. Không đưa 24 V vào GPIO hay EC11. NC để hở, FG chưa dùng. FR/BR phải xác định theo bo cụ thể, không tự nối tắt.

## Phần mềm
Từ gốc dự án, cài requirements.txt, chép common/secrets_example.yaml thành common/secrets.yaml rồi sửa Wi-Fi.
Chạy:
```sh
esphome config devices/s2-fan/s2-fan.yaml
esphome run devices/s2-fan/s2-fan.yaml
```
Nạp USB lần đầu khi chưa nối CLK động cơ. Nếu cần, giữ BOOT, nhấn/thả RESET rồi thả BOOT để vào download mode.
Mở http://s2-bldc-fan.local/ hoặc IP trong DHCP router. Entity Speed có thanh chỉnh kiểu đèn theo dự án gốc; Home Assistant không bắt buộc.
EC11 xoay tăng/giảm, nhấn bật/tắt. Đổi hai chân encoder_clk_pin/encoder_dt_pin nếu chiều ngược; thử encoder_resolution: "4" nếu mỗi khấc nhảy nhiều.
Chỉ dùng web/OTA trên LAN tin cậy. Không cấu hình mở cổng Internet.
Firmware dựng sẵn dùng Wi-Fi mẫu; muốn Wi-Fi đúng cần sửa secrets và build lại.
Factory dùng USB lần đầu (địa chỉ flash 0x0, chip esp32s2); OTA chỉ dùng khi đã có ESPHome OTA phù hợp.

## Kiểm chứng động cơ
Dải 100–320 Hz duty 50% là tham khảo driver gốc, CHƯA kiểm chứng cho G1147. Đo từ mạch điều khiển đã chạy được rồi sửa freq_min/freq_max.
Không lấy PWM 25 kHz của dòng Nidec khác áp vào bo này.
Tắt xung làm transistor tắt, CLK có thể lên 5 V. Chưa khẳng định động cơ dừng trong trạng thái đó; dùng ngắt nguồn 24 V để dừng chắc chắn khi thử. Cố định động cơ, chưa lắp cánh, dùng nguồn giới hạn dòng.
Fan Frequency chỉ là tần số lệnh phần mềm, không phải tốc độ FG/RPM đo được.

## Đo xung
Đồng hồ thang Hz: que đen GND, que đỏ GPIO4; bật điều khiển rồi đo tần số. Đo tiếp CLK sau transistor.
Oscilloscope: mass GND, đo GPIO4 khoảng 0–3,3 V; sau transistor khoảng 0–5 V nếu có pull-up đúng, cùng tần số, đảo pha, duty 50%.
Logic analyzer: GPIO4 mức 3,3 V; chỉ đo trực tiếp CLK 5 V nếu máy chịu 5 V, nếu không phải chuyển mức.
Đồng hồ chỉ thang DC không đo được Hz/duty: số khoảng 1,65 V hoặc 2,5 V chỉ có thể là trung bình xung, không xác nhận xung đúng.
Dùng nguồn DC cách ly; không kẹp mass oscilloscope vào sơ cấp nguồn điện lưới.
