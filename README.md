# 🌐 MOD DỊCH TỰ ĐỘNG REAL-TIME CHO GAME REN'PY (v3.9 CLEAN-SCAN)

- **Tác giả:** Con vẹt admin AVN HUB (Agentsonic)
- **Phiên bản:** v3.9 (Thêm nút Roll Back hỗ trợ cập nhật bản dịch thủ công + Giữ hiệu ứng quét màn hình + Dịch đa luồng gom câu + Ép font `segoeui.ttf` ở tầng Engine).
- **Hỗ trợ:** Game sử dụng **Ren'Py 8.x (Python 3)** — PC (Windows/Linux/Mac) và Android (JoiPlay), kể cả game đã đóng gói mã hóa `.rpa`.

---

## 📦 Cấu trúc gói Mod

```text
AVN_HUB_RenPy_AutoTranslator_VI_v3.9_CLEAN_SCAN.zip
├── HUONG_DAN_CAI_DAT.md
└── game/
    └── translator.rpy
```

---

## 🚀 Hướng dẫn cài đặt

1. **Giải nén** file `.zip`.
2. Copy thư mục `game` và Merge trực tiếp vào thư mục gốc của game (nơi chứa file `.exe`).
3. Đặt font `segoeui.ttf` vào `game/fonts/segoeui.ttf` (nếu game chưa có sẵn font hỗ trợ tiếng Việt).
4. Xóa các file biên dịch cũ như `translator.rpyc`, `auto_translator.rpyc` và `traceback.txt` (nếu có).
5. Mở game và trải nghiệm. Thiết bị cần kết nối Internet để sử dụng tính năng dịch tự động.

---

## ⚡ Tính năng chính của bản v3.9

* **Nút Roll Back hỗ trợ cập nhật bản dịch thủ công:**
  - Bổ sung nút Roll Back nổi trên giao diện game.
  - Khi một đoạn thoại chưa kịp hiển thị tiếng Việt, người chơi có thể nhấn nút Roll Back rồi nhấn lại vào màn hình để cập nhật đoạn thoại.
  - Giúp xử lý những trường hợp bản dịch chưa kịp hoàn tất hoặc chưa được cập nhật lên giao diện.
  - Sử dụng cơ chế Rollback tiêu chuẩn của Ren'Py.

* **Không chèn nút ẩn/hiện giao diện:** Tránh xung đột với phím và nút ảo `H` của JoiPlay cũng như các màn hình game.

* **Hiệu ứng quét màn hình khi cập nhật:** Vệt quét kết hợp hiệu ứng nháy nhẹ xuất hiện khi có đợt bản dịch mới. Có thể bật/tắt thông qua `REFRESH_FX_ENABLED`.

* **Dịch đa luồng & gom câu:** Sử dụng 6 luồng nền, gom tối đa 8 câu mỗi đợt, giúp quá trình dịch diễn ra mượt mà hơn. Dữ liệu cache được lưu tại `game/auto_trans_cache.json`.

* **Ép font tiếng Việt ở tầng Engine:** Can thiệp trực tiếp vào `renpy.text.font.get_font` để ưu tiên sử dụng `segoeui.ttf`, hạn chế tình trạng lỗi font và hiển thị ô vuông.

---

**Lưu ý:** Tính năng Roll Back là phương án hỗ trợ cập nhật lại đoạn thoại, không phải cơ chế dịch tức thời. Nếu bản dịch chưa hoàn tất, người chơi có thể cần chờ thêm một chút trước khi thử lại.

---

Chúc anh em trải nghiệm game vui vẻ!

**— Con vẹt admin AVN HUB (Agentsonic)**
