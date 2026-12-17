# BẢNG KIỂM THỬ NGHIỆM THU HỆ THỐNG IoT BÃI ĐỖ XE THÔNG MINH

## 1. Thông tin chung

- **Đề tài:** Bãi đỗ xe thông minh — **Nhóm:** 15 — **Lớp học phần:** 172928
- **Phạm vi:** ESP32-S3 (2 nhân: Core 1 quét ngoại vi non-blocking, Core 0 xử lý Wi-Fi/HTTP), 3 cảm biến siêu âm HC-SR04 (gắn đại diện 3 vị trí `A1`, `A2`, `A3` trên tổng 16 ô `A1`–`D4` trong CSDL), 2 đầu đọc RFID RC522 (`IN` chân `SDA=47`, `OUT` chân `SDA=3`), camera OV7670, màn hình LCD1602 I2C, servo barrier SG90, buzzer, Backend FastAPI (YOLO + PaddleOCR), CSDL MySQL (`parking`) và Web Dashboard `Parkly` (React + WebSocket).
- **Mục đích:** Ghi nhận kết quả kiểm thử theo ba mức: Kiểm thử thành phần (Component/Unit Testing), Kiểm thử tích hợp (Integration Testing) và Kiểm thử điều kiện bất lợi (Adverse Condition Testing), làm cơ sở hoàn thiện Mục 5 báo cáo LaTeX (`sections/06-testing-results.tex`).

### Quy ước trạng thái

| Trạng thái | Ý nghĩa |
| :--- | :--- |
| `NOT RUN` | Chưa thực hiện kiểm thử. |
| `PASS` | Toàn bộ kết quả mong đợi của ca kiểm thử đều đạt. |
| `FAIL` | Có ít nhất một kết quả không đạt. |
| `BLOCKED` | Chưa thể kiểm thử do thiếu chức năng, thiết bị hoặc điều kiện. |
| `N/A` | Không áp dụng với phạm vi hệ thống đã thống nhất. |

> Cột **Kết quả thực tế** và **Trạng thái** được để ở mức ban đầu để nhóm cập nhật sau khi chạy kiểm thử thực tế. Không đánh dấu `PASS` nếu chưa có kết quả đo hoặc minh chứng.

---

## 2. Kiểm thử thành phần (Component/Unit Testing)

*Nguyên tắc triển khai:* Kiểm thử độc lập từng khối trước khi ghép toàn hệ thống. Với phần mềm (Backend/Frontend), tách logic nghiệp vụ khỏi CSDL, mô hình AI và mạng bằng dữ liệu giả lập (Mock) để chạy tự động qua `pytest` và `vitest`. Với firmware ESP32, nạp từng chương trình kiểm thử độc lập trong `driver_iot/*/examples/` và cấp đầu vào kiểm soát qua thước đo, thẻ mẫu và lệnh Serial Monitor.

| Mã KT | Kịch bản (Cách tiến hành & Đầu vào cụ thể) | Kết quả mong đợi | Kết quả thực tế | Trạng thái |
| :--- | :--- | :--- | :--- | :---: |
| **UT01** | **Cảm biến siêu âm HC-SR04 (đo khoảng cách, lọc nhiễu & ngưỡng).** Nạp `HCSR04/examples/02_SingleSpotDetect.ino` lên ESP32, mở Serial Monitor (`115200 baud`). Đặt vật cản theo thước kẻ ở các mốc: (1) `25 cm`; (2) quơ tay nhanh `< 0,3 s` trước cảm biến; (3) đặt cố định `10 cm` trong `> 0,5 s`; (4) kéo lùi ra `15,8 cm` (trong vùng trễ `15,0–16,5 cm`); (5) rút vật cản (`> 100 cm`); (6) rút dây chân `ECHO` khỏi mạch. | Serial in đúng: (1) `EMPTY` (`backend=0`); (2) không đổi trạng thái nhờ lọc trung vị 3 mẫu và debounce `400 ms`; (3) chuyển `OCCUPIED` (`backend=1`); (4) vẫn giữ `OCCUPIED` nhờ hysteresis `1,5 cm`; (5) chuyển lại `EMPTY` (kể cả khi `Timeout`/`OutOfRange`); (6) báo `err=NoResponse`, giữ nguyên trạng thái cũ, không tự đổi sang trống. | Chưa ghi nhận. | `NOT RUN` |
| **UT02** | **Đầu đọc RFID RC522 (chống quẹt đúp, giữ thẻ) & đếm số chỗ.** Nạp `RC522/examples/02_TapDebounceSerial.ino`, mở Serial Monitor (`115200 baud`) và thực hiện với 2 thẻ A, B: (1) quẹt Thẻ A bình thường; (2) giữ nguyên Thẻ A trên đầu đọc `5 s`; (3) nhấc ra quẹt lại Thẻ A trong `< 2 s`, sau đó đợi `> 2 s` quẹt lại; (4) quẹt Thẻ A rồi đưa ngay Thẻ B vào trong `< 0,3 s`; gõ `status` sau mỗi bước. Thử thêm logic đếm chỗ khi 3 ô `A1–A3` lần lượt đầy (`0/3`) rồi trống (`3/3`). | (1) In đúng 1 dòng `TAPPED UID=...`; (2) giữ thẻ `5 s` chỉ tính 1 lượt `taps`, không lặp sự kiện; (3) quẹt lại `< 2 s` bị chặn (`suppressed` tăng 1), sau `> 2 s` mới ghi nhận lượt mới; (4) đổi thẻ `< 0,3 s` bị chặn bởi `globalCooldownMs = 300 ms`; số chỗ khả dụng luôn nằm trong `[0..3]`, không âm và không vượt sức chứa. | Chưa ghi nhận. | `NOT RUN` |
| **UT03** | **Điều khiển LCD1602, Servo và Buzzer theo phản hồi giả lập.** Nạp `LCD1602/examples/03_ParkingGateUIDemo.ino` lên ESP32 (không cần Wi-Fi/Backend), mở Serial Monitor (`115200 baud`) và gõ lần lượt các lệnh giả lập: `a1 1`, `ok 59A-12345`, `err CARD_ID_EXISTS`, `err LICENSE_PLATE_NOT_RECOGNIZED`, `full`, `demo`; quan sát màn hình LCD1602 cùng servo SG90 và buzzer khi đấu nối. | Lệnh `a1 1` đổi màn hình thành `Trong: 2/3 cho` và cập nhật ký hiệu `A1`; `ok 59A-12345` hiện `MOI XE VAO! / BS: 59A-12345` (servo mở `90°`, giữ `5 s` rồi đóng `0°`, buzzer 2 bíp) rồi tự quay về màn hình chỗ trống; các lệnh `err ...` và `full` hiện đúng thông báo tiếng Việt không dấu theo bảng `kRejectionTable`, không mở barrier và không đổi số chỗ. | Chưa ghi nhận. | `NOT RUN` |
| **UT04** | **Logic nghiệp vụ Backend API (chạy tự động với Mock).** Chạy bộ kiểm thử `pytest` (dùng `unittest.mock` thay cho MySQL và YOLO/OCR, không cần bật Docker) gọi trực tiếp các hàm trong `service/`: (1) `LicensePlateService.validate()` với `"30a12345"` (8 ký tự), `"12345"` (5 ký tự), `"1234567890"` (10 ký tự); (2) `ParkingSpotService.update_state()` với `state = 0, 1, -1, 2`; (3) `ParkingSessionService` với các ca trùng thẻ, trùng biển số, thẻ không tồn tại, xe ra sai biển số; (4) FastAPI `TestClient` gửi `/sessions/in` thiếu `card_id` và body rỗng. | `pytest` báo `PASSED` toàn bộ: chuỗi `6–9` ký tự hợp lệ, ngoài khoảng trả `403 LICENSE_PLATE_NOT_RECOGNIZED`; `state` ngoài `0..1` trả `400 INVALID_SPOT_STATE`; trùng thẻ/biển số trả `409` (`CARD_ID_EXISTS` / `LICENSE_PLATE_EXISTS`); thẻ không tồn tại trả `404 CARD_NOT_FOUND`; sai biển số trả `403 LICENSE_PLATE_NOT_MATCH` (không xóa phiên); thiếu `card_id` trả `422`, body rỗng trả `404 BODY_NOT_FOUND`. | Chưa ghi nhận. | `NOT RUN` |
| **UT05** | **Tầng giao tiếp API & bộ lọc của Frontend (`Parkly`).** (1) Trong `server/frontend`, chạy lệnh `npx vitest run` để thực thi 4 ca kiểm thử tự động trong `src/api.test.ts` (mock `fetch`, không cần bật Backend); (2) Chạy `npm run dev`, mở tab **Lịch sử**, chọn `Từ thời gian` lớn hơn `Đến thời gian` (vd: `18:00` → `08:00` cùng ngày) rồi bấm **Áp dụng lọc**. | (1) Terminal in `4 passed` cho `getSessions`, `getSpots`, `getHistory` (kèm query `start/end/state`) và chuyển đổi URL sang `ws://localhost:5000/ws/...`; (2) Giao diện hiện thông báo *"Thời gian bắt đầu phải trước thời gian kết thúc."* và tab Network (F12) không gửi request `/history` lên server. | Chưa ghi nhận. | `NOT RUN` |

---

## 3. Kiểm thử tích hợp (Integration Testing)

*Phương pháp:* Chạy hệ thống đầy đủ (`docker compose up -d` cho Backend + MySQL, `npm run dev` cho Dashboard `Parkly`), kết hợp **thiết bị giả lập bằng chương trình** (script Python/cURL gửi ảnh JPEG biển số + `card_id` và trạng thái ô đỗ lặp lại nhiều lần) và **mô hình ESP32 thật** để kiểm chứng trọn đường đi bản tin: `Thiết bị → Backend API → MySQL → WebSocket → Dashboard & LCD1602`.

| Mã KT | Kịch bản (Cách tiến hành & Đầu vào cụ thể) | Kết quả mong đợi | Kết quả thực tế | Trạng thái |
| :--- | :--- | :--- | :--- | :---: |
| **IT01** | **Quy trình phương tiện vào bãi (End-to-End).** Đảm bảo bãi còn trống, mở trang **Tổng quan** trên `Parkly`. Quẹt RFID `IN` hợp lệ (hoặc dùng script giả lập gửi `POST /sessions/in?card_id=CARD01` kèm ảnh JPEG biển số rõ `30A-123.45`), sau đó đưa xe mô hình vào ô `A1`. Đối chiếu Serial ESP32, log Backend, bảng MySQL và giao diện Web/LCD. | OV7670 chụp ảnh JPEG hợp lệ; Backend chạy YOLO + OCR trả `200 SUCCESS`; bảng `parking_session` có 1 dòng `(CARD01, 30a12345)` và `parking_history` có 1 dòng `IN`; WebSocket `/ws/license_plate` hiển thị ngay ảnh, biển số `30A12345` và mã `SUCCESS` trên trang **Tổng quan**; barrier mở `90°` giữ `5 s` rồi đóng `0°`; buzzer phát 2 tiếng bíp ngắn; LCD1602 báo `MOI XE VAO!` và giảm 1 chỗ trống. | Chưa ghi nhận. | `NOT RUN` |
| **IT02** | **Bãi đầy và quy trình phương tiện ra bãi.** (1) Đặt 3 xe mô hình vào đủ 3 ô `A1`, `A2`, `A3` (`0/3` chỗ trống) rồi thử quẹt RFID `IN`; (2) Đưa xe từ `A1` ra cổng `OUT`, quẹt lại thẻ `CARD01` kèm chụp đúng biển số `30A-123.45` gửi `POST /sessions/out?card_id=CARD01`. | (1) Khi bãi đầy, hệ thống chặn lượt `IN` ngay từ đầu (barrier giữ đóng, LCD hiện `HET CHO TRONG!`); (2) Yêu cầu `OUT` vẫn xử lý bình thường: Backend khớp đúng biển số, xóa phiên `CARD01` khỏi `parking_session` và thêm 1 dòng `OUT` vào `parking_history`; barrier mở `90°`, buzzer phát 3 tiếng bíp; LCD và Dashboard cập nhật tăng chỗ trống chính xác. | Chưa ghi nhận. | `NOT RUN` |
| **IT03** | **Cập nhật trạng thái vị trí đỗ thời gian thực.** Mở trang **Vị trí đỗ** trên `Parkly`. Đặt rồi lấy xe mô hình tại từng ô `A1`, `A2`, `A3` (và chạy script giả lập gọi `POST /spots/A1/in` rồi `POST /spots/A1/out` lặp 10 chu kỳ). Kiểm tra song song bảng `parking_spot` trong MySQL, trang **Vị trí đỗ** và màn hình LCD1602. | Bảng `parking_spot` cập nhật đúng `0 → 1 → 0`; kênh `/ws/spots` đẩy `{id: "A1", state}` tức thời; thẻ `A1` trên Dashboard đổi `CÒN TRỐNG` ↔ `ĐÃ CÓ XE` cùng bộ đếm trống/có xe và giờ cập nhật gần nhất; màn hình LCD1602 đổi ký hiệu `A1/A2/A3` khớp thực tế. | Chưa ghi nhận. | `NOT RUN` |
| **IT04** | **Tích hợp 2 nhân ESP32-S3 và hoạt động đồng thời.** Chạy firmware ghép đầy đủ trên ESP32-S3: trong lúc đặt/lấy xe liên tục trên 3 ô `A1–A3`, đồng thời quẹt thẻ luân phiên trên 2 đầu đọc RC522 (`IN` `SDA=47`, `OUT` `SDA=3`), chụp ảnh OV7670, gửi HTTP trên Core 0 và cập nhật LCD1602/servo trên Core 1. | Hai RC522 phân biệt đúng chiều `IN`/`OUT`, không xung đột bus SPI hay nhiễu RF; 3 HC-SR04 quét cách nhau `60 ms` không giao thoa sóng; servo và tác vụ HTTP trên Core 0 không làm gián đoạn camera hoặc mất sự kiện RFID trên Core 1; dữ liệu chia sẻ (`SharedSpotSnapshot`, `g_rfidQueue`) đồng bộ đúng; ESP32 không treo hay reset watchdog. | Chưa ghi nhận. | `NOT RUN` |
| **IT05** | **Dashboard `Parkly` và tra cứu lịch sử có bộ lọc.** Dùng script giả lập tạo 6 lượt vào/ra có kiểm soát (4 lượt thành công gồm 2 `IN`, 2 `OUT` và 2 lượt lỗi) ở các mốc thời gian khác nhau. Kiểm tra lần lượt 4 trang **Tổng quan**, **Vị trí đỗ**, **Xe trong bãi**, **Lịch sử** (lọc theo `[start, end]` kết hợp 3 chế độ `Tất cả`, `Xe vào`, `Xe ra`). | Trang **Tổng quan** hiện ảnh + biển số + mã trạng thái đúng từng lượt; trang **Xe trong bãi** khớp 100% bảng `parking_session`; trang **Lịch sử** trả danh sách khớp hoàn toàn với câu truy vấn gốc trong `parking_history` cho cả 3 chế độ lọc `ALL`, `IN`, `OUT` và đúng khoảng `[start, end]`. | Chưa ghi nhận. | `NOT RUN` |
| **IT06** | **Toàn vẹn dữ liệu và chống tạo phiên trùng.** Dùng script giả lập gửi lặp lại `POST /sessions/in?card_id=CARD01` kèm ảnh biển số `30A-123.45` khi xe đang đỗ trong bãi (1 lần gửi tuần tự và 1 lần gửi 2 request song song bằng `ThreadPoolExecutor`). Truy vấn lại bảng `parking_session` và `parking_history`. | Chỉ duy nhất 1 phiên hợp lệ tồn tại trong `parking_session`; request trùng bị từ chối với HTTP `409` (`CARD_ID_EXISTS` hoặc `LICENSE_PLATE_EXISTS`); không phát sinh bản ghi `IN` thừa trong `parking_history`; mỗi lượt `OUT` thành công đều khớp đúng 1 lượt `IN` trước đó. | Chưa ghi nhận. | `NOT RUN` |
| **IT07** | **Độ trễ đầu-cuối và độ ổn định dài hạn.** Thực hiện tối thiểu 20 lượt vào/ra (kết hợp phần cứng và script giả lập) và để toàn hệ thống chạy liên tục 30 phút. Dùng đồng hồ bấm giờ / mốc log để đo: độ trễ cập nhật vị trí đỗ, độ trễ từ lúc quét thẻ đến mở barrier, độ trễ Backend `200` → servo, cảnh báo cục bộ và cập nhật Dashboard. | Cập nhật ô đỗ ≤ `2 s`; quét thẻ đến lệnh mở barrier ≤ `5 s`; Backend `SUCCESS` đến lệnh servo ≤ `500 ms`; cảnh báo LCD/buzzer ≤ `1 s`; cập nhật Dashboard ≤ `5 s`; suốt 30 phút không treo, không reset ESP32, PSRAM không tụt dần, không sai lệch trạng thái giữa thiết bị và CSDL. | Chưa ghi nhận. | `NOT RUN` |

---

## 4. Kiểm thử điều kiện bất lợi (Adverse Condition Testing)

| Mã KT | Kịch bản (Cách tiến hành & Đầu vào cụ thể) | Kết quả mong đợi | Kết quả thực tế | Trạng thái |
| :--- | :--- | :--- | :--- | :---: |
| **AT01** | **Mất kết nối Wi-Fi giữa chừng.** Tắt điểm phát Wi-Fi ngay trước và trong khi ESP32 gửi `POST /sessions/in` và cập nhật ô đỗ; trong lúc mất mạng tiếp tục đặt/lấy xe ở `A1`, `A2` và thử quẹt thẻ RFID `IN`; sau 15 giây bật lại Wi-Fi. | Core 1 vẫn quét cảm biến bình thường, ESP32 không treo; không tự mở barrier khi mất mạng, LCD/buzzer báo `LOI KET NOI!`; khi bật Wi-Fi, ESP32 tự kết nối lại trong ≤ `30 s`; Core 0 giữ cờ `dirtyMask` và gửi bù trạng thái mới nhất của `A1`, `A2` lên Backend mà không mở barrier nhầm hay tạo phiên vào/ra sai. | Chưa ghi nhận. | `NOT RUN` |
| **AT02** | **Mất Backend, mất MySQL hoặc đứt WebSocket.** (1) Chạy `docker compose stop iot-backend`, quẹt thẻ và đổi trạng thái ô đỗ rồi bật lại; (2) Chạy `docker compose stop iot-mysql`, gửi request tới API rồi bật lại; (3) Khi Dashboard đang mở, khởi động lại Backend và quan sát chỉ báo kết nối. | (1) ESP32 xử lý timeout (`10 s` phiên / `5 s` ô đỗ), báo `LOI SERVER!`, không mở barrier và tự đồng bộ lại khi Backend chạy lại (không tạo phiên trùng nếu gửi lại); (2) Khi MySQL tắt, API trả `500 SERVER_ERROR`, không sập uvicorn; (3) Dashboard chuyển badge sang `Offline`, tự kết nối lại WebSocket sau `3 s` (`Live connected`), Backend tự dọn kết nối chết. | Chưa ghi nhận. | `NOT RUN` |
| **AT03** | **Dữ liệu sai định dạng từ nguồn ngoài.** Dùng Postman/cURL gửi lần lượt 5 request lỗi tới `http://localhost:5000`: (1) `POST /sessions/in` thiếu `card_id`; (2) `POST /sessions/in?card_id=CARD01` body rỗng; (3) `POST /license_plate` kèm tệp text đổi đuôi `.jpg` (ảnh hỏng); (4) `POST /spots/A1/in` với ID lạ hoặc `state` ngoài `0..1`; (5) ngay sau đó gửi 1 request `GET /spots` và `POST /license_plate` hợp lệ. | Server từ chối đúng mã (`422`, `404 BODY_NOT_FOUND`, `500 SERVER_ERROR`, `400 INVALID_SPOT_STATE`); không ghi dữ liệu rác vào MySQL; tiến trình FastAPI không sập/treo; các request hợp lệ ở bước (5) vẫn trả `200 SUCCESS` bình thường. | Chưa ghi nhận. | `NOT RUN` |
| **AT04** | **Ảnh kém chất lượng, thiếu sáng hoặc không có biển số.** Chụp hoặc gửi 4 nhóm ảnh xấu tới `/sessions/in`: (1) ảnh tối thiếu sáng; (2) ảnh bị mờ nhòe / nghiêng lớn; (3) ảnh nền trống không có biển số; (4) khung hình RGB565 mô phỏng lệch pha PCLK 1 byte trên OV7670 (nếu dùng chế độ RGB565). | Với khung RGB565 lệch pha, hàm `analyzeAndRepairRgb565Phase()` phát hiện và sửa pha; khi YOLO/OCR không đọc được biển số hợp lệ (`6–9` ký tự), Backend trả `403 LICENSE_PLATE_NOT_RECOGNIZED`; barrier giữ đóng, buzzer cảnh báo, LCD hiện `KHONG DOC DUOC`, Dashboard hiển thị ảnh kèm mã lỗi đỏ và không tạo phiên rác. | Chưa ghi nhận. | `NOT RUN` |
| **AT05** | **Thao tác thẻ bất thường và xe ra sai biển số.** (1) Tại cổng `IN`, giữ nguyên thẻ `CARD01` trên đầu đọc `5 s` hoặc quẹt liên tiếp 3 lần trong `< 2 s`; (2) Cho xe biển số `30A-123.45` vào bằng thẻ `CARD01`, sau đó đưa ảnh biển số khác (`29B-999.99`) ra cổng `OUT` và quẹt thẻ `CARD01`. | (1) Đầu đọc chỉ phát 1 sự kiện `CardTapped`, các lần lặp trong `2000 ms` bị chặn, không gửi request thừa; (2) Cổng `OUT` trả `403 LICENSE_PLATE_NOT_MATCH`, barrier giữ đóng, buzzer cảnh báo, LCD báo từ chối và phiên `(CARD01, 30a12345)` trong `parking_session` vẫn được giữ nguyên. | Chưa ghi nhận. | `NOT RUN` |
| **AT06** | **Nhiễu cảm biến quanh ngưỡng và lỏng dây phần cứng.** (1) Đặt vật cản rung lắc qua lại quanh mốc `15–16,5 cm` trước HC-SR04 trong `10 s`; (2) Rút tạm dây `ECHO` HC-SR04, dây SPI RC522 hoặc dây I2C (`SDA/SCL`) của LCD1602 trong `5 s` rồi cắm lại khi mạch đang chạy. | (1) Không xảy ra nhấp nháy trạng thái (flapping) và không gửi HTTP rác nhờ lọc trung vị 3 mẫu + hysteresis `1,5 cm` + debounce `400 ms`; (2) ESP32 không treo, ghi nhận đúng mã lỗi (`NoResponse`, `HardwareFault`, `I2cNack/Timeout`); sau khi cắm dây lại, RC522 (sau `5` lỗi) và LCD1602 (sau `3` lỗi) tự gọi `reinit()` khôi phục hiển thị và đọc thẻ bình thường. | Chưa ghi nhận. | `NOT RUN` |

---

## 5. Các ngưỡng định lượng đề xuất

| Chỉ tiêu | Phương pháp đo | Ngưỡng nghiệm thu đề xuất | Kết quả đo thực tế |
| :--- | :--- | :--- | :--- |
| Nhận diện trạng thái vị trí | Thử 10 lần đặt/lấy xe trên mỗi vị trí (`A1`, `A2`, `A3`) | `30/30` lần đúng (`100%`) | |
| Xác thực thẻ RFID & chống lặp | Thử lượt hợp lệ, không hợp lệ và quẹt đúp `< 2 s` | `100%` đúng theo dữ liệu thử | |
| Nhận diện biển số (điều kiện chuẩn) | Thử 20 lượt chụp biển số rõ, đủ sáng | ≥ `90%` nhận diện đúng (`18/20`), `0%` chấp nhận sai biển số lúc ra | |
| Số chỗ khả dụng | Đối chiếu thực tế giữa cảm biến, LCD1602, MySQL và Dashboard | `0` sai lệch | |
| Cập nhật trạng thái vị trí | Đo từ khi cảm biến đổi trạng thái đến khi DB/Dashboard cập nhật | ≤ `2 giây` | |
| Phản hồi mở barrier | Đo từ lúc quét thẻ đến lúc servo nhận lệnh mở | ≤ `5 giây` | |
| Backend `SUCCESS` đến lệnh servo | Đo từ lúc ESP32 nhận HTTP `200` đến lúc kích servo | ≤ `500 ms` | |
| Thời gian giữ barrier | Đo thời gian barrier giữ ở góc mở `90°` | `5 giây ± 0,5 giây` | |
| Cảnh báo cục bộ (LCD/Buzzer) | Đo từ lúc phát hiện lỗi đến khi LCD hiển thị / còi kêu | ≤ `1 giây` | |
| Cập nhật Dashboard realtime | Đo từ khi Backend xử lý xong đến khi hiển thị qua WebSocket | ≤ `5 giây` | |
| Phục hồi kết nối Wi-Fi | Đo từ khi bật lại Wi-Fi đến khi ESP32 kết nối lại thành công | ≤ `30 giây` | |
| Phục hồi kết nối WebSocket | Đo từ khi bật lại Backend đến khi Dashboard hiện `Live connected` | ≤ `5 giây` (chu kỳ thử lại `3 giây`) | |
| Đồng bộ bù trạng thái ô đỗ | Đối chiếu trạng thái `A1–A3` trước/sau khi mất Wi-Fi | `0` vị trí bị lệch trạng thái cuối | |
| Phiên gửi xe trùng lặp | Kiểm tra bảng `parking_session` sau khi gửi lặp/đồng thời | `0` phiên trùng/sai | |
| Vận hành liên tục | Theo dõi Serial Log ESP32 và Docker/Uvicorn Log | `30 phút` không treo, không reset | |

> Các ngưỡng trên là mục tiêu nghiệm thu đề xuất cho đồ án sinh viên, không phải kết quả đo thực tế. Số liệu đo thực tế điền ở cột cuối để tổng hợp vào Mục 5.2 của báo cáo.

---

## 6. Quy tắc kết luận nghiệm thu

- **Đạt nghiệm thu:** Các ca kiểm thử bắt buộc trong phạm vi đều ở trạng thái `PASS`; không còn lỗi nghiêm trọng ảnh hưởng đến xác thực RFID, đối chiếu biển số, cấp quyền mở barrier, quản lý chỗ đỗ hoặc tính toàn vẹn dữ liệu.
- **Chưa đạt nghiệm thu:** Có ít nhất một ca bắt buộc ở trạng thái `FAIL` hoặc còn lỗi nghiêm trọng chưa được khắc phục.
- **Chưa đủ cơ sở kết luận:** Còn ca kiểm thử ở trạng thái `NOT RUN` hoặc `BLOCKED` mà chưa có phương án xử lý.
- **Không áp dụng (`N/A`):** Chỉ sử dụng khi hạng mục nằm ngoài phạm vi hệ thống đã thống nhất và cần ghi rõ lý do.

**Minh chứng nên lưu kèm:** Serial Log ESP32, log Backend (`app.log` / Docker logs), kết quả chạy `pytest` và `npx vitest run`, ảnh chụp dữ liệu MySQL (`parking_session`, `parking_history`, `parking_spot`), ảnh chụp Dashboard `Parkly` & LCD1602, kết quả Postman/cURL và video demo các lượt xe vào/ra.

---

## 7. Lưu ý kỹ thuật cần kiểm tra trước khi chạy test

1. **Khớp endpoint vị trí đỗ cho `IT03`:** Backend (`server/backend/router/parking_spot.py`) hiện dùng `POST /spots/{id}/in` và `POST /spots/{id}/out`, trong khi 2 file demo firmware (`03_MultiSpotBackendDemo.ino`, `03_Core1PeripheralsCore0Net.ino`) đang gọi `PATCH /spots/{id}` — cần đồng bộ trước khi chạy tích hợp với ESP32.
2. **Lỗi ngoặc `AND`/`OR` cho `IT05`:** Trong `server/backend/service/parking_history.py` (dòng 34), biểu thức `filter = filter & in_filter | out_filter` cần đổi thành `filter = filter & (in_filter | out_filter)` (hoặc không cần ghép `in_filter | out_filter` khi `state is None`), nếu không các bản ghi `OUT` ngoài khoảng `[start, end]` sẽ bị lọt vào kết quả lọc `Tất cả`.
3. **Ngưỡng tin cậy OCR cho `AT04`:** Trong `server/backend/recognition/ocr.py`, tham số `self._confident` (`0.8`) đã được đọc từ `config.yaml` nhưng chưa lọc `score >= self._confident` trước khi ghép ký tự.
