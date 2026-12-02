# Tài Xỉu – Vui Xuân

Game giải trí ngày Tết cho 2 người: **1 nhà cái** và **1 con bạc**. Màn hình chính chạy trên máy tính, người chơi vào bàn bằng cách quét mã QR. Game chạy ngay trong trình duyệt, không cần cài app.

Máy tính và điện thoại **không cần dùng chung mạng**. Ví dụ máy tính dùng wifi nhà, một điện thoại dùng 4G Viettel, điện thoại kia dùng wifi quán cà phê, cả ba vẫn vào chung một bàn và thấy kết quả cùng lúc.

---

## 1. Bộ mã nguồn gồm những gì

```
tai-xiu-tet/
├── index.html        Trang chính (dùng chung cho máy tính và điện thoại)
├── css/
│   └── style.css     Giao diện: màu sắc, bố cục, hiệu ứng
├── js/
│   └── game.js       Toàn bộ logic: luật chơi, kết nối, màn hình, âm thanh
├── assets/
│   ├── tai.png       Chữ 大 (Tài)
│   └── xiu.png       Chữ 小 (Xỉu)
└── README.md         Tài liệu này
```

Cùng một trang `index.html` sẽ hiện hai giao diện khác nhau:

| Cách mở | Hiện ra |
|---|---|
| `…/index.html` (không có tham số) | **Màn hình chính** trên máy tính: mã QR và bàn chơi |
| `…/index.html?room=<mã bàn>` (mở bằng cách quét QR) | **Màn hình điện thoại** của người chơi |

Game dùng các thư viện và dịch vụ miễn phí, trình duyệt tự tải từ internet nên bạn không phải cài gì:
- **MQTT.js 5.10.1** cùng **máy chủ trung gian MQTT công cộng**: chuyển tin nhắn qua lại giữa máy tính và điện thoại. Vì mọi máy đều đi ra internet để gặp nhau ở máy chủ này, các máy ở mạng khác nhau vẫn chơi chung được. Máy chủ chính là `broker.emqx.io`; nếu máy chủ này không vào được, game tự chuyển sang `broker.hivemq.com` rồi `test.mosquitto.org`.
- **qrcode-generator 1.4.4**: tạo mã QR.
- **Google Fonts** (Lobster, Be Vietnam Pro): phông chữ.

---

## 2. Yêu cầu

- Một **máy tính** có trình duyệt Chrome, Edge, Firefox hoặc Safari bản mới làm màn hình chính.
- **Hai điện thoại** có camera quét QR và trình duyệt.
- Mỗi máy chỉ cần **có internet** (wifi hoặc 4G/5G đều được). Các máy **không cần chung mạng**.

---

## 3. Cài đặt lên GitHub Pages (khuyên dùng)

GitHub Pages miễn phí, có sẵn HTTPS, và chạy ổn trên mọi điện thoại.

1. Đăng nhập [github.com](https://github.com). Chưa có tài khoản thì đăng ký miễn phí.
2. Bấm **New repository** và đặt tên, ví dụ `tai-xiu-tet`. Chọn **Public** rồi bấm **Create repository**.
3. Trong repository vừa tạo, bấm **Add file → Upload files**. Kéo thả **toàn bộ nội dung bên trong** thư mục `tai-xiu-tet`, gồm `index.html` cùng các thư mục `css`, `js`, `assets`.
   > `index.html` phải nằm ngay ở thư mục gốc của repository, không được nằm trong một thư mục con.
4. Bấm **Commit changes**.
5. Vào **Settings → Pages**. Ở mục **Build and deployment**, chọn:
   - Source: **Deploy from a branch**
   - Branch: **main**, thư mục **/ (root)**

   Sau đó bấm **Save**.
6. Chờ khoảng 1–2 phút rồi tải lại trang Settings → Pages. Bạn sẽ thấy link dạng:
   `https://<tên-tài-khoản>.github.io/tai-xiu-tet/`

Bạn chỉ cần làm việc này một lần. Từ lần sau, mở link là chơi được.

### Nếu bạn đã tải bản cũ lên trước đó
1. Vào repository, bấm **Add file → Upload files** rồi kéo thả lại toàn bộ file của bản mới. GitHub sẽ tự ghi đè các file trùng tên.
2. Bấm **Commit changes** và chờ 1–2 phút.
3. Trên máy tính, mở lại link game và nhấn **Ctrl + F5** (macOS: **Cmd + Shift + R**) để trình duyệt tải bản mới.

Bản cũ có file `index.html` dùng PeerJS. Bản này đã thay toàn bộ, nên chỉ cần ghi đè, không phải xóa gì.

---

## 4. Cách chơi

### Chuẩn bị
1. Mở link game trên **máy tính** và nên bật toàn màn hình (phím **F11**). Màn hình sẽ hiện mã QR.
2. **Bấm chuột một lần** vào màn hình máy tính để bật âm thanh, vì trình duyệt không cho tự phát tiếng khi chưa có thao tác nào.
3. Mỗi người mở camera điện thoại và quét mã QR.
4. Trên điện thoại, mỗi người chọn **Nhà cái** hoặc **Con bạc**. Mỗi vai chỉ có 1 người, ai chọn trước được trước. Cả hai bắt đầu với **100.000 đ**.
5. Đủ 2 người thì game tự bắt đầu sau vài giây.

### Một ván chơi
1. **Con bạc** (15 giây): chọn **Tài** hoặc **Xỉu**, chỉnh tiền cược bằng nút **−/+** rồi bấm **Đặt cược**.
2. **Nhà cái** (15 giây): chọn **Tài** hoặc **Xỉu** rồi bấm **PLAY** để tung xúc xắc.
3. Màn hình chính và hai điện thoại cùng hiện kết quả:
   - Người thắng thấy **hoa mai rơi**.
   - Người thua gặp **chú công an thổi còi**.
4. Sau 3 giây, ván mới tự bắt đầu.

Hai người không thấy lựa chọn của nhau cho đến khi mở bát.

**Hết giờ mà chưa bấm:**
- Nếu đã chọn Tài/Xỉu nhưng chưa bấm xác nhận, máy dùng đúng lựa chọn đó.
- Nếu chưa chọn gì, máy chọn ngẫu nhiên. Tiền cược giữ như ván trước (ván đầu là 10.000 đ).

### Luật
- 3 xúc xắc. Tổng **4–10 là Xỉu**, tổng **11–17 là Tài**.
- **Bộ ba** (ba con giống nhau): nhà cái ăn, con bạc mất tiền cược.
- Con bạc và nhà cái **chọn giống nhau**: không ai trả ai.
- **Chọn khác nhau**: bên đoán sai trả cho bên đoán đúng đúng bằng số tiền cược.
- Tiền cược từ **10.000** đến **1.000.000**, mỗi bước 10.000, và không được vượt quá số dư.
- Nếu nhà cái không đủ tiền trả, nhà cái trả hết số còn lại.
- Khi một người **hết tiền** thì bàn dừng. Bấm **Chơi lại** trên điện thoại: cả hai về 100.000 đ và chọn lại vai trò.

### Các nút trên màn hình máy tính
- **Âm thanh**: bật hoặc tắt tiếng.
- **Bàn mới**: chỉ hiện lúc chờ người hoặc khi hết vốn. Nút này tạo bàn mới với mã QR mới. Dùng khi có người bỏ đi giữa chừng và bàn bị kẹt.

### Lỡ tải lại trang hoặc rớt mạng
- **Điện thoại:** tự vào lại đúng vai và đúng số dư.
- **Máy tính:** ván đang chơi được giữ nguyên. Điện thoại sẽ tự nối lại sau vài giây.

---

## 5. Chạy thử trên máy (không dùng GitHub)

Bạn có thể chạy game ngay trên máy tính để thử. Cách này chỉ dùng được khi điện thoại **cùng wifi** với máy tính, vì điện thoại phải mở được trang web từ máy tính. Muốn chơi khác mạng thì dùng GitHub Pages như mục 3.

1. Cài [Python](https://www.python.org/downloads/) nếu máy chưa có.
2. Mở **Terminal** (macOS) hoặc **Command Prompt** (Windows) tại thư mục `tai-xiu-tet` rồi chạy:
   ```
   python -m http.server 8000
   ```
3. Tìm địa chỉ IP của máy tính trong mạng wifi:
   - Windows: chạy `ipconfig`, xem dòng **IPv4 Address**.
   - macOS: vào System Settings → Wi-Fi → Details.

   Địa chỉ thường có dạng `192.168.1.25`.
4. Trên máy tính, mở `http://192.168.1.25:8000`, thay bằng IP thật của máy bạn.
   > **Không mở bằng `localhost`**. Mã QR được tạo từ địa chỉ đang mở, nên nếu mở bằng `localhost` thì điện thoại sẽ không vào được.
5. Quét mã QR bằng điện thoại như bình thường.

Lưu ý: **không mở trực tiếp file `index.html` bằng cách nhấp đúp**, vì địa chỉ `file://…` không dùng được cho điện thoại.

---

## 6. Tùy chỉnh

Các con số của game nằm ở đầu file `js/game.js`:

```js
const CFG = { MIN: 10000, MAX: 1000000, STEP: 10000, START: 100000,
              TURN: 15000, ROLL: 2200, SHOW: 3000, READY: 2500 };
```

| Tên | Ý nghĩa | Mặc định |
|---|---|---|
| `MIN` / `MAX` | Mức cược nhỏ nhất / lớn nhất | 10.000 / 1.000.000 |
| `STEP` | Bước tăng giảm của nút −/+ | 10.000 |
| `START` | Vốn ban đầu | 100.000 |
| `TURN` | Thời gian mỗi lượt (mili giây) | 15000 = 15 giây |
| `ROLL` | Thời gian lắc xúc xắc | 2200 |
| `SHOW` | Thời gian xem kết quả trước ván mới | 3000 = 3 giây |

Màu sắc nằm ở đầu file `css/style.css`, trong phần `:root { --red: …; --gold: …; }`.

Máy chủ trung gian nằm ở dòng `const BROKERS = [...]` trong `js/game.js`. Máy chủ đầu tiên là máy chính, các máy sau là dự phòng.

Muốn đổi hai chữ Tài/Xỉu thì thay file `assets/tai.png` và `assets/xiu.png`, giữ nguyên tên file.

---

## 7. Gặp sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Máy tính báo "Không tải được thư viện" | Máy tính chưa có internet. Kiểm tra mạng rồi tải lại trang. |
| Máy tính đứng mãi ở "Đang mở bàn chơi…" | Mạng đang chặn máy chủ trung gian. Game sẽ tự thử máy chủ dự phòng sau khoảng 10 giây; nếu vẫn không được, đổi mạng khác (ví dụ phát 4G từ điện thoại). |
| Điện thoại báo "Chưa thấy bàn chơi" | Màn hình máy tính phải đang mở và có internet. Quét lại mã QR đang hiện trên máy tính. |
| Điện thoại báo "Bàn đã đủ người" | Bàn đã có đủ nhà cái và con bạc. Nếu là bàn bị kẹt, bấm **Bàn mới** trên máy tính rồi quét lại. |
| Điện thoại báo "Bàn đã đóng" | Máy tính vừa tạo bàn mới. Quét lại mã QR mới. |
| Không có tiếng | Bấm chuột một lần vào màn hình máy tính và kiểm tra nút **Âm thanh**. |
| Quét QR xong nhưng không vào được bàn | Một số wifi công ty hoặc trường học chặn máy chủ trung gian. Thử tắt wifi trên điện thoại và dùng 4G. |
| Bấm nút trên điện thoại mà màn hình máy tính phản ứng chậm | Tin nhắn phải đi qua máy chủ trung gian, nên thường trễ khoảng 0,1–0,5 giây. Mạng yếu thì chậm hơn một chút. |

---

## 8. Quyền riêng tư, an toàn và bản quyền

- Game không thu thập tên, email hay bất kỳ thông tin cá nhân nào. Điện thoại chỉ lưu một mã ngẫu nhiên để vào lại bàn khi bị rớt mạng.
- Máy chủ trung gian là **máy chủ công cộng miễn phí**. Tin nhắn chỉ chứa diễn biến ván chơi (Tài/Xỉu, số tiền ảo, kết quả xúc xắc) và mã bàn ngẫu nhiên. Về kỹ thuật, người khác nếu biết mã bàn có thể xem hoặc làm nhiễu ván chơi. Với một game giải trí dùng tiền ảo thì điều này chấp nhận được.
- Muốn tự chủ hoàn toàn, bạn có thể dùng máy chủ MQTT riêng, ví dụ gói miễn phí của HiveMQ Cloud hoặc EMQX Cloud. Thay địa chỉ trong dòng `const BROKERS = [...]` ở đầu file `js/game.js` bằng địa chỉ `wss://…` của bạn.
- Âm thanh được tạo trực tiếp bằng code (Web Audio), không dùng file âm thanh có bản quyền.
- Hình hoa mai, hoa đào, xúc xắc và chú công an đều được vẽ bằng code (SVG/CSS).
- Hai hình chữ 大/小 do chủ game cung cấp.
- Phông chữ Lobster và Be Vietnam Pro dùng giấy phép mở SIL Open Font License.
