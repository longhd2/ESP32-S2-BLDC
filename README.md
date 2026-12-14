# ESP32-S2 BLDC + EC11

Điều khiển bo BLDC có sẵn bằng xung CLK, dùng LOLIN ESP32-S2 Mini và EC11.

- GPIO4: CLK qua transistor đệm; GPIO5/6: EC11 A/B; GPIO7: nút nhấn.
- EC11 module cấp 3,3 V. Động cơ ảnh tham khảo cấp 24 V riêng.
- Điều khiển bằng EC11, web nội bộ hoặc Home Assistant.
- Đã build thành công ESPHome 2026.11.3; chưa kiểm tra trên động cơ thật.
- Dải 100–320 Hz lấy từ dự án gốc, chưa xác nhận với G1147. Cần xác minh FR/BR và trạng thái dừng.

## Bắt đầu

Đọc [hướng dẫn đấu dây, đo xung và nạp](devices/s2-fan/README.vi.md).

```sh
python -m pip install -r requirements.txt
cp common/secrets_example.yaml common/secrets.yaml
# Sửa Wi-Fi trong common/secrets.yaml
esphome run devices/s2-fan/s2-fan.yaml
```

[Firmware dựng sẵn](firmware/) dùng thông tin Wi-Fi mẫu, chỉ phục vụ thử EC11/xung khi chưa nối động cơ. Build lại với Wi-Fi của anh để dùng web/OTA.

Nguồn tham khảo: [ngoviet/esp32-esphome-bldc-smart-fan](https://github.com/ngoviet/esp32-esphome-bldc-smart-fan), commit `dbb1b336315d6738c44342621df75771f0ec34fa`. Giữ giấy phép MIT của tác giả trong [LICENSE](LICENSE).
