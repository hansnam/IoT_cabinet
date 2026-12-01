# Hệ Thống IoT Giám Sát Nhiệt Độ, Độ Ẩm Và Điều Khiển Thông Gió Tủ Mạng (`IoT Cabinet`)

> **Báo cáo đồ án:** [Bản PDF](<docs/HỆ THỐNG IOT GIÁM SÁT NHIỆT ĐỘ, ĐỘ ẨM VÀ ĐIỀU KHIỂN MẠNG.pdf>) · [Bản Word](<docs/HỆ THỐNG IOT GIÁM SÁT NHIỆT ĐỘ, ĐỘ ẨM VÀ ĐIỀU KHIỂN MẠNG.docx>)

Hệ thống giám sát nhiệt độ, độ ẩm, cảnh báo sự cố và điều khiển quạt thông gió cho tủ thiết bị mạng (Scope P0). Hệ thống được xây dựng theo kiến trúc **4 tầng hướng sự kiện**: thiết bị biên **ESP32** xử lý an toàn tại chỗ, **Eclipse Mosquitto** quản lý kết nối MQTT + Dynamic Security, **Django REST API + MQTT Worker + PostgreSQL** xử lý nghiệp vụ/bảo mật/Outbox, và **React + Vite + Recharts** hiển thị dashboard vận hành trực quan.

---

## 1. Kiến Trúc & Công Nghệ Cốt Lõi

| Tầng | Công nghệ sử dụng | Chức năng chính |
|---|---|---|
| **Thiết bị biên (Edge)** | **ESP32-WROOM-32** (PlatformIO & Arduino IDE), **DHT22**, Relay 5V, LED chỉ thị | Đọc cảm biến (`2.1s`), điều khiển `AUTO` theo **Hysteresis**, `MANUAL` có TTL (`10–300s`), fail-safe `FAULT` (ép quạt ON khi lỗi cảm biến 3 lần liên tiếp), lưu cấu hình Flash **NVS**, xác thực **SHA-256**, chống lặp `ackCache[20]`, **LWT**. |
| **MQTT Broker** | **Eclipse Mosquitto 2.0.18** + **Dynamic Security Plugin** | Giao tiếp 2 chiều qua `cabinet/v3/devices/{device_id}/...` (QoS 1, Retain `/status`, LWT `OFFLINE`), tắt anonymous, quản trị client & ACL từng tủ qua `$CONTROL/dynamic-security/v1`. |
| **Backend & Worker** | **Django 5.2**, **DRF**, **PostgreSQL 16**, `paho-mqtt 1.6.1`, `argon2-cffi`, `cryptography` | REST API, **Transactional Outbox** + Retry (`3s`/`6s`) + Timeout (`15s`) + `APPLIED_LATE`, chống trùng telemetry (`UniqueConstraint(device, msg_id)`), đánh giá cảnh báo Hysteresis, mã hóa credential Broker bằng **Fernet** + hot-reload worker, xuất CSV UTF-8 BOM chống Formula Injection. |
| **Bảo mật & IAM** | **Argon2id**, **AuthSession** (15 phút), **CSRF**, PostgreSQL Advisory Lock, **AuditLog** | Rate limit HMAC-SHA256 chống brute-force, **RBAC 3 vai trò** (`ADMIN`, `OPERATOR`, `VIEWER`) kết hợp phân quyền từng tủ (`DeviceAccess`: `VIEW`/`OPERATE`), bảo vệ Last-Admin, nhật ký kiểm toán bất biến. |
| **Giao diện Web** | **React 19**, **Vite 8**, **React Router 7**, **Recharts 3** | Tổng quan giám sát, Danh sách & Quản lý vòng đời tủ, Chi tiết tủ (Điều khiển, Cấu hình, Biểu đồ Recharts & Xuất CSV, Quản trị MQTT từng tủ), Cảnh báo, Lịch sử lệnh, Quản trị User/Scope, Cấu hình Broker MQTT. |

---

## 2. Cấu Trúc Thư Mục Dự Án

```text
├── .env.example                 # Mẫu cấu hình, sao chép vào backend/.env khi cài đặt
├── backend/                     # Django Backend API, Models, Migrations, Tests & MQTT Worker
│   ├── config/                  # settings.py, test_settings.py, urls.py, wsgi.py
│   ├── apps/
│   │   ├── core/                # Middleware X-Request-ID/Security Headers, Error Envelope, Health Checks
│   │   ├── accounts/            # Custom User (UUID), Argon2id, AuthSession 15p, Rate Limit, RBAC, User Management
│   │   ├── audit/               # AuditLog & AuditService (Allowlist metadata)
│   │   ├── devices/             # Device, DeviceAccess, DeviceConfig, BrokerConnection, DynSec, MQTT Worker
│   │   ├── telemetry/           # Telemetry time-series (UniqueConstraint msg_id), Stats & Export CSV an toàn
│   │   ├── commands/            # Command, OutboxMessage & shared dispatch_outbox guard
│   │   └── alerts/              # Alert lifecycle (OPEN -> ACKNOWLEDGED -> RESOLVED)
│   ├── manage.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/                    # React 19 + Vite Web Dashboard
│   ├── src/
│   │   ├── SessionApp.jsx       # Cổng đăng nhập, phiên làm việc & đổi mật khẩu bắt buộc
│   │   ├── App.jsx              # Định tuyến React Router & polling trạng thái toàn cục
│   │   ├── api.js               # Fetch wrapper tự động xử lý CSRF & Session cookie
│   │   ├── components/          # AppLayout.jsx, Pagination.jsx
│   │   └── pages/               # Overview, Devices, DeviceDetail, Alerts, Commands, Accounts, MqttSettings, Profile
│   ├── vite.config.js           # Proxy /api, /admin, /static -> http://127.0.0.1:8000
│   └── package.json
├── firmware/                    # Mã nguồn ESP32-WROOM-32 (V1.4 / schema_version=3)
│   ├── scr/main.cpp             # Bản PlatformIO
│   ├── esp32_cabinet/           # Bản Arduino IDE (.ino + config.h)
│   ├── include/config.example.h # Mẫu cấu hình Wi-Fi, MQTT & GPIO pinout
│   ├── platformio.ini
│   └── diagram.json             # Sơ đồ mạch mô phỏng Wokwi
├── hardware/                    # Danh sách linh kiện, sơ đồ đấu nối và ảnh nguyên mẫu
├── deployment/                  # Docker Compose (Postgres, Mosquitto, Adminer) & cấu hình Dynamic Security
├── docs/                        # Báo cáo PDF/Word
├── database/                    # Lược đồ SQL lịch sử; migrations hiện hành ở backend/
├── Description/                 # Đặc tả ban đầu của dự án
└── tests/                       # Bộ test hợp đồng & bảo mật tham khảo giai đoạn thiết kế ban đầu
```

> **Lưu ý:** Schema database của hệ thống hiện hành được quản lý hoàn toàn qua **Django migrations** trong `backend/apps/*/migrations/`. Không dùng file SQL cũ trong `database/` để khởi tạo database Django.

---

## 3. Yêu Cầu Môi Trường & Cài Đặt

Hướng dẫn dưới đây dùng **Windows PowerShell**, chạy từ thư mục gốc dự án.

- **Python:** 3.11+ (đã kiểm tra trên Python 3.14) và các gói trong `backend/requirements.txt`
- **Node.js & npm:** Node 20+ tương thích `frontend/package.json`
- **PostgreSQL:** PostgreSQL 16 (chạy trực tiếp trên Windows hoặc qua Docker Compose)
- **MQTT Broker:** Eclipse Mosquitto 2.0.18 bật plugin Dynamic Security (khuyến nghị chạy qua Docker Compose có sẵn trong `deployment/`)

### Bước 1: Thiết lập Python venv & gói Frontend

*(Nếu dự án đã có sẵn `backend\venv`, bạn có thể dùng trực tiếp; nếu cài mới trên máy sạch, tạo `backend\venv` hoặc `.venv` tương ứng).*

```powershell
# Tạo môi trường ảo Python trong backend\venv (nếu chưa có)
python -m venv backend\venv
.\backend\venv\Scripts\python.exe -m pip install -r backend\requirements.txt

# Cài đặt dependencies cho Frontend (dùng npm.cmd để tránh lỗi Execution Policy trên PowerShell)
npm.cmd --prefix frontend ci
```

### Bước 2: Tạo file cấu hình `backend/.env`

Chỉ copy khi chưa có `backend/.env` để không ghi đè cấu hình đang dùng:

```powershell
if (!(Test-Path backend\.env)) {
    Copy-Item .env.example backend\.env
}
```

Sinh các khóa bảo mật ngẫu nhiên để điền vào `backend/.env`:

```powershell
# Chạy 2 lần để lấy DJANGO_SECRET_KEY và AUTH_LOG_HMAC_KEY khác nhau
.\backend\venv\Scripts\python.exe -c "import secrets; print(secrets.token_urlsafe(64))"

# Sinh khóa Fernet cố định để mã hóa mật khẩu MQTT Broker trong DB (MQTT_CONFIG_ENCRYPTION_KEY)
.\backend\venv\Scripts\python.exe -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

> [!IMPORTANT]
> Giữ nguyên giá trị `MQTT_CONFIG_ENCRYPTION_KEY` sau khi đã lưu cấu hình Broker trên web; mất hoặc đổi khóa này sẽ không giải mã được mật khẩu đã lưu trong bảng `BrokerConnection`. Không commit file `.env` thật lên Git.

---

## 4. Khởi Tạo Cơ Sở Dữ Liệu & MQTT Broker

### 4.1. Khởi động PostgreSQL & Migrate

Chọn **một** trong hai cách (không chạy song song hai PostgreSQL trên cùng cổng `5432`):

- **Cách A — PostgreSQL cài sẵn trên Windows:** Bật service PostgreSQL và tạo database `iot_cabinet_django`.
- **Cách B — Docker Desktop:**
  ```powershell
  docker compose -f deployment/docker-compose.yml up -d postgres
  ```

Chạy migration, khởi tạo 3 vai trò (`ADMIN`, `OPERATOR`, `VIEWER`) và tạo tài khoản quản trị đầu tiên:

```powershell
.\backend\venv\Scripts\python.exe backend\manage.py migrate
.\backend\venv\Scripts\python.exe backend\manage.py seed_roles
.\backend\venv\Scripts\python.exe backend\manage.py bootstrap_admin --username admin
```

*(Tùy chọn tạo dữ liệu tủ mẫu phục vụ phát triển trên DB trống: `.\backend\venv\Scripts\python.exe backend\manage.py seed_iot_data`)*

### 4.2. Khởi động Mosquitto Broker (hỗ trợ Dynamic Security)

```powershell
docker compose -f deployment/docker-compose.yml up -d mosquitto
docker compose -f deployment/docker-compose.yml logs --tail 40 mosquitto
```

- Tài khoản mặc định phục vụ demo được khai báo trong `deployment/mosquitto/config/dynamic-security.json`; điền thông tin đăng nhập tương ứng vào `backend/.env` (hoặc cấu hình trực tiếp trên trang **Cấu hình Broker MQTT** `/mqtt-settings`).
- Khi chạy ESP32 / Wokwi từ thiết bị khác trong mạng LAN, đặt `MQTT_HOST` trong firmware trỏ tới **IPv4 LAN** của máy chạy Mosquitto (`ipconfig`) và mở tường lửa cổng `1883`.

---

## 5. Khởi Chạy Hệ Thống (3 Tiến Trình)

Mở **3 cửa sổ PowerShell** tại thư mục gốc dự án:

**Terminal 1 — Django REST API (`http://127.0.0.1:8000`):**
```powershell
.\backend\venv\Scripts\python.exe backend\manage.py runserver
```

**Terminal 2 — React Web Dashboard (`http://localhost:5173`):**
```powershell
npm.cmd --prefix frontend run dev
```

**Terminal 3 — MQTT Worker (nhận telemetry/status/acks, đánh giá cảnh báo & gửi outbox):**
```powershell
.\backend\venv\Scripts\python.exe backend\manage.py run_mqtt_worker
```

Truy cập trình duyệt tại **`http://localhost:5173/`**:
- Giao diện chính: Đăng nhập (`admin` hoặc tài khoản được tạo), Tổng quan, Danh sách & Chi tiết tủ (Điều khiển, Cấu hình ngưỡng, Biểu đồ Recharts, Xuất CSV, Quản lý MQTT từng tủ), Cảnh báo, Lịch sử lệnh, Tài khoản & Phân quyền, Cấu hình Broker.
- Trang quản trị phụ Django Admin: **`http://localhost:5173/admin/`**.

---

## 6. Nạp Firmware ESP32 (PlatformIO / Arduino IDE)

1. Đấu nối mạch theo [hardware/BOM_AND_PINOUT.md](hardware/BOM_AND_PINOUT.md):
   - `DHT22 DATA` $\rightarrow$ `GPIO23` (kéo lên `10 kΩ` lên `3V3`)
   - `Relay 5V IN` $\rightarrow$ `GPIO18` (`HIGH = ON`, `LOW = OFF`)
   - `LED xanh MQTT` $\rightarrow$ `GPIO19`, `LED đỏ FAULT` $\rightarrow$ `GPIO25` (mỗi LED nối tiếp `330 Ω`)
2. Cấu hình thông số Wi-Fi & MQTT (`DEVICE_ID`, `MQTT_HOST`, `MQTT_USERNAME`, `MQTT_PASSWORD` được cấp qua trang MQTT của tủ):
   - **Arduino IDE:** Mở `firmware/esp32_cabinet/esp32_cabinet.ino` và chỉnh `firmware/esp32_cabinet/config.h`.
   - **PlatformIO:** Copy `firmware/include/config.example.h` thành `firmware/include/config.h` và chạy `pio run -t upload`.

---

## 7. Kiểm Tra, Kiểm Thử Tự Động & Lệnh Quản Trị Hữu Ích

```powershell
# Kiểm tra cấu hình Django & đồng bộ migration
.\backend\venv\Scripts\python.exe backend\manage.py check
.\backend\venv\Scripts\python.exe backend\manage.py makemigrations --check --dry-run
.\backend\venv\Scripts\python.exe backend\manage.py migrate --check

# Chạy toàn bộ bộ kiểm thử tự động Backend (dùng DB test riêng iot_cabinet_django_test)
.\backend\venv\Scripts\python.exe backend\manage.py test apps --settings=config.test_settings --noinput

# Kiểm tra lint & build Frontend
npm.cmd --prefix frontend run lint
npm.cmd --prefix frontend run build
```

Các lệnh quản trị CLI bổ sung trong `backend/manage.py`:
- `manage_device_mqtt <device_id> provision|enable|disable`: Cấp phát / bật / khóa client MQTT qua `$CONTROL/dynamic-security/v1`.
- `resync_device_config <device_id>`: Đẩy lại bản cấu hình `DeviceConfig(applied=True)` gần nhất xuống ESP32.
- `changepassword <username>`: Đặt lại mật khẩu tài khoản khi quên mật khẩu admin.

---

## 8. Thành Viên Thực Hiện

| Thành viên | Mã sinh viên | Vai trò phụ trách chính |
|---|---|---|
| **Nguyễn Hoàng Long** | `B23DCCN504` | **TV1:** Phần cứng, mạch mô phỏng Wokwi & Firmware ESP32 |
| **Trần Hán Nam** | `B23DCCN590` | **TV2:** Backend IoT Pipeline, MQTT Worker, Outbox, Telemetry/Alerts & CSDL |
| **Đàm Tiến Thành** | `B23DCCN764` | **TV3:** Bảo mật IAM, RBAC/Device Scope, AuditLog, Broker UI & Mosquitto Dynamic Security |
| **Nguyễn Ngọc Vinh** | `B23DCCN935` | **TV4:** Giao diện Web Dashboard (React + Vite) & tích hợp API |
