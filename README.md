# AnguLite

**Bộ công cụ desktop cho dân làm online.** 28 tool, trong đó 23 tool miễn phí và không cần
đăng ký. Windows & macOS.

*A desktop toolbox for macOS and Windows: 28 tools, 23 of them free with no account. The
other 5 unlock once, for $5 or $10. English site: [angulite.app](https://angulite.app).*

---

## ⚠️ Đang dùng v0.4.0? Đọc mục này trước

**Nếu bạn dùng v0.4.0 trên Windows: hãy cập nhật ngay, và đừng chạy Deep Clean nữa cho tới
khi cập nhật xong.** Bản đó có một lỗi nghiêm trọng: mục dọn "Application Caches" nhận nhầm
`%LOCALAPPDATA%`, thư mục chứa phần mềm đã cài, là thư mục cache, nên một lượt dọn sâu có
thể xoá vĩnh viễn file của chương trình bạn đang dùng. Chúng tôi đã **gỡ file tải Windows
của v0.4.0 xuống ngày 28/08/2026**, đúng ngày phát hiện lỗi, nhưng máy đã cài rồi thì vẫn
còn lỗi cho tới khi bạn cập nhật. v0.6.0 đã sửa: một thư mục phải tự nhận là cache thì mới
bị quét.

**Lần này bạn phải tải tay một lần, trên cả Mac lẫn Windows.** Chúng tôi đã thay khoá ký bản
cập nhật vì lý do bảo mật. v0.4.0 kiểm tra chữ ký bằng khoá cũ nằm sẵn bên trong nó, nên nó
có thể thấy bản mới nhưng sẽ **từ chối** cài. Tải v0.6.0 ở bảng dưới và cài đè lên là xong;
profile, cài đặt và tool đã mở khoá giữ nguyên. Từ v0.6.0 trở đi, cập nhật lại chạy ngay
trong app.

*On 0.4.0? Download this version once by hand and install it over the old one: the key that
signs updates was replaced. On Windows, do not run Deep Clean before you update.*

---

## ⬇️ Tải về / Download — v0.6.0

| Hệ điều hành | File | Dung lượng |
|---|---|---|
| **Windows 10/11** (64-bit) | [`AnguLite_0.6.0_x64-setup.exe`](https://github.com/anguless-com/angulite-releases/releases/latest/download/AnguLite_0.6.0_x64-setup.exe) | 17.4 MB |
| **macOS** (Apple Silicon — chip M) | [`AnguLite_0.6.0_aarch64.dmg`](https://github.com/anguless-com/angulite-releases/releases/latest/download/AnguLite_0.6.0_aarch64.dmg) | 20.6 MB |
| **macOS** (Intel) | [`AnguLite_0.6.0_x64.dmg`](https://github.com/anguless-com/angulite-releases/releases/latest/download/AnguLite_0.6.0_x64.dmg) | 23.5 MB |

> Không chắc máy Mac nào? → Apple menu →  About This Mac. Thấy "Apple M…" thì tải bản
> Apple Silicon, thấy "Intel" thì tải bản Intel. Cần macOS 10.15 Catalina trở lên.

### 🔒 Kiểm tra file (khuyến khích) / Verify your download

**SHA256** — so sánh với file bạn vừa tải để chắc chắn không bị sửa đổi:

```
8a05fdd9b9bea9c4261b559a132f79ebe238bc5c6abe651be4b2bac541069728  AnguLite_0.6.0_x64-setup.exe
028e82f636c4ae857f164b9dcd407b44e46b18653a45ce7a82aaebf3f719fc93  AnguLite_0.6.0_aarch64.dmg
a588ca7916d51fed9ccd77d0e1ac36a3f1b3aa32cc02a3874054a3488814cf99  AnguLite_0.6.0_x64.dmg
```

Cách kiểm: `shasum -a 256 <file>` trên macOS, `certutil -hashfile <file> SHA256` trên Windows.

**Chữ ký số / Code signing.** Hai file `.dmg` được **ký bằng Apple Developer ID và đã
notarize** — bạn mở bằng một cú double-click bình thường, không gặp cảnh báo Gatekeeper,
và có thể tự kiểm bằng `spctl -a -vvv -t open --context context:primary-signature <file>`
(kết quả phải là `accepted / Notarized Developer ID`). File `.exe` cho Windows **chưa mua
chứng chỉ ký số**, nên SmartScreen có thể cảnh báo ở lần chạy đầu — bấm **More info → Run
anyway**. Đây là lý do trang này công bố SHA256: để bạn không phải tin lời chúng tôi.

**Quét virus / Virus scan** — 01/01/2027, đúng ba file ở bảng trên:

| File | Kết quả |
|---|---|
| `AnguLite_0.6.0_x64-setup.exe` | [0/70, sạch](https://www.virustotal.com/gui/file/8a05fdd9b9bea9c4261b559a132f79ebe238bc5c6abe651be4b2bac541069728) |
| `AnguLite_0.6.0_aarch64.dmg` | [1/61, chỉ Microsoft gắn cờ](https://www.virustotal.com/gui/file/028e82f636c4ae857f164b9dcd407b44e46b18653a45ce7a82aaebf3f719fc93) |
| `AnguLite_0.6.0_x64.dmg` | [0/62, sạch](https://www.virustotal.com/gui/file/a588ca7916d51fed9ccd77d0e1ac36a3f1b3aa32cc02a3874054a3488814cf99) |

> Link trỏ theo mã SHA256, nên nó luôn ứng với **đúng** file bạn tải — không phải một bản
> build khác.

File `.exe` của v0.4.0 từng bị 3 trên 71 phần mềm diệt virus gắn cờ, trong đó có Microsoft Defender. Tính năng
gây ra cảnh báo đó đã được gỡ bỏ. File `.exe` của v0.6.0 không bị phần mềm nào gắn cờ.

Với file cho Mac chip Apple, Microsoft ghi `Trojan:Script/Wacatac.B!ml`. Đuôi `!ml` nghĩa là mô hình máy học của họ
đoán, không phải nhận ra một mã độc cụ thể. 60 phần mềm còn lại không thấy gì, bản cho Mac Intel dựng từ cùng mã nguồn
thì sạch, và Apple đã quét rồi notarize cả hai file.

Chúng tôi **sẽ không** bảo bạn tắt phần mềm diệt virus hay thêm ngoại lệ để chạy file này.
Đó đúng là câu mà kẻ phát tán mã độc hay nói, và bạn không có lý do gì để tin chúng tôi hơn
tin Defender. Nếu thấy không yên tâm: hãy tự đối chiếu SHA256 với link VirusTotal ở trên rồi
tự quyết định.

<details>
<summary>Cách kiểm tra / How to check</summary>

**Windows (PowerShell):**
```powershell
Get-FileHash .\AnguLite_0.6.0_x64-setup.exe -Algorithm SHA256
```

**macOS (Terminal):**
```bash
shasum -a 256 AnguLite_0.6.0_aarch64.dmg
```

Chuỗi in ra phải trùng khớp với ở trên. Nếu khác → xoá file và tải lại từ đúng trang này.
</details>

---

## 📦 Cài đặt / Installation

### Windows — về cảnh báo SmartScreen

Khi mở file cài đặt, Windows sẽ hiện bảng xanh **"Windows protected your PC — Unknown Publisher"**.

**Đây là bình thường và không có nghĩa là file có virus.** Windows cảnh báo với *mọi* ứng dụng
chưa được ký số (code signing certificate). Chứng chỉ đó tốn khoảng $100–400/năm và AnguLite
chưa mua — khi app có người dùng thật, đây là khoản đầu tư đầu tiên.

Để cài: bấm **More info** → **Run anyway**.

Không yên tâm? Kiểm tra SHA256 ở trên trước khi cài.

### macOS — mở bình thường, không phải lách

Từ v0.4.0 trở đi, cả hai file `.dmg` đều **đã ký Apple Developer ID và notarize**: mở file, kéo
**AnguLite** vào **Applications**, rồi mở nó từ thư mục đó. Không có cảnh báo Gatekeeper nào, và
bạn không phải làm bất cứ thao tác lách nào.

Muốn tự kiểm trước khi cài, chạy trong Terminal:

```bash
spctl -a -vvv -t open --context context:primary-signature AnguLite_0.6.0_aarch64.dmg
```

Kết quả phải có `accepted` và `source=Notarized Developer ID`.

> Nếu bạn đang dùng bản **0.3.4 trở về trước** và gặp cảnh báo *"cannot be opened"* hoặc
> *"is damaged"*: những bản đó chưa notarize phần `.dmg`. Cách xử lý là cài bản 0.6.0 ở
> trên, không cần lách nữa.

---

## 🧰 Có gì bên trong / What's inside

### Miễn phí — 23 tool, vĩnh viễn, không cần tài khoản

| Tool | Làm gì |
|---|---|
| **Browser Profiles** | Quét & mở nhanh mọi profile Chrome / Edge / Brave đang có trên máy |
| **System Cleaner** | Dọn temp, cache, log — mỗi mục nói rõ nó là gì và xoá đi thì mất gì |
| **Duplicate Finder** | Tìm file trùng nhau **theo nội dung**, không phải theo tên; xoá vào Thùng rác |
| **File Organizer** | Dồn một thư mục bừa bộn vào các nhóm, xem trước rồi mới chuyển |
| **Batch Rename** | Đổi tên file hàng loạt: find & replace, đánh số, đổi đuôi |
| **Text from Picture** | Lấy chữ ra khỏi ảnh chụp màn hình — ảnh **không rời khỏi máy**, chạy được cả khi mất mạng |
| **Watermark & Photo Info** | Xem ảnh của bạn đang tiết lộ gì (nơi chụp, thiết bị), xoá đi, hoặc đóng dấu lên |
| **Authenticator Codes** | Mã đăng nhập 2 lớp ngay trên máy; khoá bí mật cất trong kho mật khẩu của hệ điều hành |
| **Archive** | Nhìn vào trong file nén trước khi giải, **sửa được tên file bị lỗi font** |
| **PDF Tools** | Gộp, tách, nén, PDF ↔ ảnh, và **bôi đen chữ thật sự mất** chứ không phải phủ hộp đen lên |
| **Image Tools** | Resize, đổi định dạng, nén, xoá metadata GPS, ảnh → Base64 |
| **QR Code** | Tạo QR từ text/URL, QR WiFi, QR danh thiếp, đọc QR từ ảnh |
| **Text Tools** | Đếm từ, đổi hoa/thường, so sánh 2 văn bản, lọc trùng, sắp xếp |
| **Password Generator** | Mật khẩu ngẫu nhiên & passphrase dễ nhớ |
| **Color Picker** | Lấy màu bất kỳ trên màn hình, đổi HEX / RGB / HSL |
| **Clipboard History** | Lịch sử copy, tìm kiếm, ghim mục hay dùng |
| **Quick Notes** | Ghi chú Markdown, tự động lưu |
| **Port Manager** | Xem port nào đang bị chiếm, lọc riêng chỗ xung đột, dừng nhiều port một lượt |
| **Fingerprint Checker** | Để chính trình duyệt tự đo và chỉ ra mâu thuẫn khiến tài khoản bị đánh dấu |
| **Proxy Checker** | Kiểm tới 10.000 proxy, chạy từ máy bạn, danh sách không rời khỏi máy |
| **Dev Tools** | JSON / Base64 / JWT / hash / timestamp — mấy thứ hay phải dán lên web lạ |
| **App Uninstaller** *(chỉ macOS)* | Gỡ app sạch sẽ, dò file sót 10 tầng, chừa 27 app hệ thống |
| **Startup Manager** *(chỉ Windows)* | Xem và tắt những thứ tự khởi động cùng máy |

### Trả phí — mua đứt một lần, không thuê bao

Ba tool đầu có phần miễn phí dùng được ngay, không cần tài khoản. Mở khoá là **vĩnh viễn**.

| Tool | Giá | Miễn phí | Mở khoá thêm |
|---|---|---|---|
| **Voice to Text** | $10 | 10 phút đầu của mọi bản ghi, ra chữ | Bản ghi dài bao nhiêu cũng được, xuất phụ đề (SRT, VTT) và Word |
| **Product Photos** | $5 | Đổi cỡ ảnh theo sàn, không giới hạn số ảnh; tách nền 3 ảnh mỗi lượt | Tách nền cả lô |
| **Agent Profiles** *(chỉ macOS)* | $5 | Claude Code, Codex, pi, Antigravity, Gemini CLI với tài khoản mặc định, bao nhiêu tab cũng được | Thêm tài khoản của chính bạn cho Claude Code, Codex và pi, chạy song song |
| **System Cleaner Pro** | $5 | — | Kiểm tra rác theo lịch (ngày/tuần/tháng) và cảnh báo khi vượt ngưỡng. Nó chỉ báo cáo; xoá gì vẫn do bạn quyết |
| **Windows Optimizer** *(chỉ Windows)* | $5 | — | Tinh chỉnh quyền riêng tư và hiệu năng Windows, thay đổi nào cũng hoàn lại được |

Voice to Text và Product Photos chạy ngay trên máy bạn. Lần đầu dùng, mỗi tool tải model của
nó một lần (khoảng 570 MB và 180 MB).

**Voice to Text nhanh nhất trên Mac chip Apple**, chỉ mất vài giây. Trên Windows và Mac Intel, hãy tính
thời gian chờ gần bằng độ dài bản ghi, máy cũ thì lâu hơn vài lần. Máy cần bộ xử lý có AVX2 (hầu hết
máy từ năm 2013 trở đi đều có). Hãy thử 10 phút miễn phí trên máy của bạn trước khi mua.

---

## 🔐 Quyền riêng tư / Privacy

- **File của bạn được xử lý trên máy bạn.** PDF, ảnh, bản ghi âm, ghi chú, clipboard: không
  tải lên đâu cả.
- **Không cần đăng nhập** để dùng tool miễn phí. Tài khoản chỉ cần khi mua tool trả phí.
- **Không bán dữ liệu, không theo dõi hành vi, không quảng cáo của bên thứ ba.** Trong app có
  một thẻ giới thiệu AnguLogin, sản phẩm khác của chúng tôi.
- App kết nối mạng khi: kiểm tra bản cập nhật, tải model lần đầu, bạn dùng trợ lý AI (bằng
  khoá của chính bạn), Proxy Checker, kiểm tra mật khẩu bị lộ, và khi đăng nhập hoặc mua
  tool. Chi tiết: [angulite.app/privacy](https://angulite.app/privacy).

---

## 🖼️ Ảnh màn hình / Screenshots

**Trang Tools — 28 tool, mở thẳng không cần cài từng cái**
*The Tools page: open any of them in one click.*

![Trang Tools của AnguLite](docs/screenshots/01-store.png)

**Text Tools — đếm từ, đổi chữ hoa/thường, so sánh, sắp xếp**
*Text Tools — word count, case conversion, diff and sorting, updating as you type.*

![Text Tools](docs/screenshots/02-text-tools.png)

**QR Code — tạo mã QR từ link, WiFi, danh thiếp**
*QR Code — generate codes from a link, WiFi credentials or a contact card.*

![QR Code](docs/screenshots/04-qr-code.png)

**Color Picker — đổi HEX/RGB/HSL và kiểm tra độ tương phản**
*Color Picker — convert between formats and check text contrast.*

![Color Picker](docs/screenshots/05-color-picker.png)

---

## ❓ Câu hỏi thường gặp / FAQ

<details>
<summary><b>App có virus không? Sao Windows lại cảnh báo?</b></summary>

Không. Cảnh báo đó xuất hiện vì app **chưa được ký số**, không phải vì phát hiện mã độc —
Windows SmartScreen cảnh báo với mọi ứng dụng lạ chưa mua chứng chỉ. Bạn có thể tự kiểm chứng
bằng SHA256 ở trên và link VirusTotal.
</details>

<details>
<summary><b>Có thu thập dữ liệu của tôi không?</b></summary>

Không. File của bạn được xử lý trên máy bạn, không gửi đi đâu. Những lúc app cần Internet được
liệt kê ở mục Quyền riêng tư phía trên.
</details>

<details>
<summary><b>Free thật hay dùng vài lần rồi đòi tiền?</b></summary>

Free thật, vĩnh viễn, không giới hạn số lần dùng, không watermark. Chỉ 5 tool là trả phí,
**$5 hoặc $10, mua đứt một lần**, không thuê bao. Ba trong số đó có phần miễn phí.
</details>

<details>
<summary><b>Mua tool trả phí thanh toán thế nào?</b></summary>

Qua Lemon Squeezy (thẻ quốc tế). Bạn nạp ví trong app ($5, $10 hoặc $20) rồi dùng số dư mở
khoá tool. Số dư không hết hạn, và hoàn tiền được trong 14 ngày:
[chính sách hoàn tiền](https://angulite.app/refund).
</details>

<details>
<summary><b>Cập nhật thế nào?</b></summary>

App tự kiểm tra bản mới và báo trong app. Bạn bấm đồng ý thì nó mới tải và cài —
không bao giờ tự động cài sau lưng bạn.
</details>

---

## Changelog

### v0.6.0 — 01/01/2027 — Voice to Text, Product Photos và Agent Profiles

v0.5.0 đã dựng nhưng chưa từng phát hành, nên mọi thay đổi của nó nằm trong bản này.

**Tool mới có phần miễn phí**
- **Voice to Text** ($10) — chọn bản ghi âm hoặc video, AnguLite viết lại lời nói kèm mốc thời
  gian từng dòng. Chạy trên máy bạn, không tải gì lên.
- **Product Photos** ($5) — ảnh chụp điện thoại thành ảnh bán hàng: tách nền, căn giữa, đúng cỡ
  Amazon, Shopify, eBay, Etsy, Shopee.
- **Agent Profiles** ($5, chỉ macOS) — Claude Code, Codex, pi, Antigravity và Gemini CLI trong
  các tab, có chia ô, tìm kiếm và mở lại sau khi khởi động lại app.

**Sửa và cải thiện**
- **QR Code** tạo được mã trở lại và chép được hình mã. Ở v0.4.0, bấm tạo mã chỉ hiện báo lỗi.
- **PDF Tools:** đổi ảnh thành PDF chạy được (v0.4.0 báo lỗi), và đổi chữ thành PDF viết được tiếng Việt.
- **Mac:** Password Generator xoá mật khẩu đã chép sau 30 giây như đã hứa, Clipboard History tự lưu được
  khi mở màn hình của nó, và Convert to WebP ra đúng file WebP. Ba chỗ này ở v0.4.0 không chạy trên Mac.
- **Browser Profiles:** proxy có tên đăng nhập và mật khẩu nay chạy được, và đổi được tên
  profile.
- **Mac:** bấm biểu tượng ở Dock mở lại cửa sổ. App nay cần macOS 10.15 trở lên.
- **Bảo mật:** bản vá cho PDF bôi đen, Archive, Clipboard History, System Cleaner và Proxy
  Checker, cùng 6 thư viện mà app dùng.
- **File nhật ký** (tối đa 2 MB) nằm trên máy bạn, không gửi đi đâu, để bạn đính kèm khi báo lỗi.

**⚠️ Sửa lỗi nghiêm trọng trên Windows**
- Mục dọn "Application Caches" từng nhận nhầm `%LOCALAPPDATA%` — thư mục chứa phần mềm đã
  cài — là thư mục cache, nên một lượt Deep Clean có thể **xoá vĩnh viễn file của chương
  trình bạn đang dùng**. Chuyện này đã xảy ra thật trên máy của chúng tôi ngày 28/08/2026.
  File tải Windows của v0.4.0 đã bị gỡ xuống ngay hôm đó. Nay một thư mục phải **tự nhận là
  cache** thì mới bị quét: trên đúng cái máy gặp sự cố, số file được đề nghị xoá giảm từ
  89.177 xuống 1.421, và cả 1.421 đều đúng là cache.

**Tool mới, miễn phí**
- **File Organizer** — dồn một thư mục bừa bộn vào các nhóm, xem trước rồi mới chuyển, và
  hoàn tác được.
- **Text from Picture** — lấy chữ ra khỏi ảnh chụp màn hình hoặc ảnh chụp. **Ảnh không rời
  khỏi máy**, không cần mạng, và không làm file cài nặng thêm chút nào vì nó dùng bộ nhận
  dạng chữ mà macOS và Windows đã có sẵn.
- **Authenticator Codes** — mã đăng nhập 2 lớp ngay trên máy, cạnh tài khoản dùng nó. Khoá
  bí mật cất trong **kho mật khẩu của chính hệ điều hành**, không bao giờ nằm trong file
  AnguLite tự ghi. Nó cũng báo nếu đồng hồ máy bạn sai — nguyên nhân phổ biến nhất khiến mã
  bị từ chối.
- **Watermark & Photo Info** — ảnh điện thoại có thể mang theo **nơi chụp**, thiết bị và
  thời điểm. Xem nó nói gì bằng lời dễ hiểu, xoá đi hàng loạt, hoặc đóng dấu của bạn lên.
  Bản gốc không bị đụng tới.
- **Duplicate Finder** — tìm file trùng **theo nội dung**, không phải theo tên và dung
  lượng (đó là cách file sai bị xoá nhầm). Một nhóm không bao giờ bị xoá mất bản cuối cùng,
  và thứ bị xoá đi vào Thùng rác.
- **Archive** — nhìn vào trong file nén trước khi giải, và **sửa được tên file bị lỗi font**
  từ máy Hàn/Nhật/Trung: đổi bảng mã rồi xem danh sách tự đúng lại.

**PDF Tools: 6 chế độ thành 9**
- **Nén** và cho bạn biết nó đã đánh đổi những gì — trước khi bạn lưu, không phải sau khi
  đã gửi đi.
- **Xuất ra ảnh**, mỗi trang một file.
- **Bôi đen** — hầu hết công cụ chỉ vẽ một hộp đen đè lên chữ, chữ vẫn nằm dưới và bôi đen
  copy ra được. Cái này **xoá chữ đi**, rồi tự đọc lại file mình vừa tạo; còn sót một chữ
  là nó từ chối lưu.

**Đã gỡ bỏ — Snippets và AI Text Actions**
- Hai tool này bị **rút hẳn**, khỏi app và khỏi bảng giá. Chưa ai mua nên không có gì phải
  hoàn tiền. Lý do: phần chạy trên Windows của chúng chính là thứ Windows Defender báo là
  `Trojan:Win32/Wacatac.B!ml`. Để gõ tắt chèn chữ vào ứng dụng bạn đang mở, một bộ gõ tắt
  buộc phải theo dõi clipboard, tìm cửa sổ và bắn phím vào đó — **đúng những gì một
  keylogger làm**, và không máy quét nào phân biệt được từ bên ngoài. Chúng tôi không muốn
  phát hành một file mà Windows sẽ xoá.
- **Clipboard History không bị ảnh hưởng và vẫn miễn phí.**

**Dễ dùng hơn ở chỗ quan trọng nhất**
- **Xoá profile trình duyệt giờ nói rõ nó xoá cái gì** — một profile là mật khẩu đã lưu,
  cookie, bookmark và lịch sử của cả một danh tính duyệt web. Xoá nhiều thì nó **liệt kê
  tên ra**, và bắt bạn xác nhận là đã hiểu.
- **System Cleaner không còn tự tích sẵn mọi thứ.** Temp, cache và log được tích vì chúng
  tự sinh lại không tốn gì; cache lập trình, Docker và AI thì **không**, vì dựng lại tốn
  thời gian và băng thông của bạn. Mỗi mục nói rõ nó là gì và xoá đi thì mất gì, tổng rác
  giờ có mẫu số (dung lượng ổ còn trống), và **mỗi lần dọn đều ghi lại đã xoá những gì**.
- **Port Manager** — sắp xếp, lọc riêng chỗ xung đột, chọn nhiều port dừng một lượt, copy
  được PID ra. Nút "Force stop" chuyển vào menu của từng dòng: thao tác lấy lại được thì
  một cú bấm, thao tác không lấy lại được thì tốn thêm một cú có chủ ý.
- **Ví tiền**: mỗi giao dịch hiện luôn số dư còn lại sau nó.
- **Đọc dễ hơn**: cỡ chữ nhỏ nhất được nâng lên sàn, 12 chỗ chữ mờ khó đọc đã được **đo
  thật** trên app đang chạy rồi sửa, và toàn bộ 32 màn hình dùng được bằng bàn phím.

### v0.4.0 — 2026-08-18 — Nói cho nó biết bạn cần gì, thay vì đi tìm đúng cái icon

**Tool mới, miễn phí**
- **Fingerprint Checker** — mở một profile của bạn ra và để chính trình duyệt tự đo, rồi
  chỉ ra những mâu thuẫn khiến tài khoản bị đánh dấu: đồng hồ một nước còn kết nối một nước
  khác, ngôn ngữ lệch, WebRTC lộ địa chỉ mà proxy đáng lẽ phải giấu. Không có gì được tải lên.
- **Proxy Checker** — dán tới 10.000 proxy, mọi lượt kiểm chạy từ máy bạn, danh sách không
  rời khỏi máy. Proxy chết nói rõ lý do, proxy sống báo tốc độ, IP thoát, quốc gia và mức
  độ che giấu. Đọc được đủ các định dạng mà list thường được bán.
- **Startup Manager** (Windows) — xem và tắt những thứ tự khởi động cùng máy.

**Mua đứt $5**
- **Snippets** — gõ tắt ra đoạn văn bản dài, chèn thẳng vào ứng dụng đang mở, con trỏ dừng
  đúng chỗ bạn đánh dấu.
- **AI Text Actions** — bôi đen chữ ở bất kỳ đâu rồi bảo AI viết lại, tóm tắt, dịch; dùng
  khoá AI của chính bạn nên không qua máy chủ nào của chúng tôi.

**Khác**
- Màn hình chính giờ nhận câu lệnh bằng lời thay vì bắt bạn đi tìm đúng cái icon.
- Dùng được AnguLite từ Claude Desktop và các ứng dụng AI khác.
- **macOS: bản `.dmg` nay đã ký Apple Developer ID và notarize** — mở bằng một cú
  double-click, không còn phải lách qua cảnh báo Gatekeeper.

### v0.3.4 — 2026-07-17 — Money-safety & license hardening

**Bảo mật**
- Trình dọn ổ đĩa trên Windows không còn có thể bị lừa để chạy lệnh với quyền Administrator.
- Tool đã mua bị khoá theo tài khoản — đăng nhập tài khoản khác sẽ không dùng ké được.

**Sửa lỗi**
- Hoàn tiền một phần không còn rút cạn ví: chỉ đảo đúng phần đã hoàn.
- Nạp tiền ở khu vực có thuế/phí cộng thêm nay được cộng đúng số tiền đã chọn.
- Hết cảnh báo "Payment not detected" sai sau khi nạp thành công.

**Thay đổi**
- Số lượt cài mỗi tool được tính ở phía máy chủ nên hiển thị chính xác.

### v0.3.3 — 2026-07-16
- Tool miễn phí dành riêng cho một hệ điều hành không còn hiện nút cài trên máy sai hệ điều hành
  (App Uninstaller chỉ dành cho macOS).

### v0.3.2 — 2026-07-16
- Icon AnguLite mới, cửa hàng tool nhận biết hệ điều hành.

---

## Cần antidetect browser thật sự?

Tool **Browser Profiles** trong AnguLite quản lý các profile trình duyệt **sẵn có** trên máy bạn.
Nếu bạn cần fingerprint riêng cho từng profile, proxy tách biệt và quản lý nhiều tài khoản ở quy mô
lớn, đó là việc của **[AnguLogin](https://angulogin.com)**.

---

<sub>AnguLite được xây bằng Tauri 2 (Rust) và Angular. Đây là repo phát hành; mã nguồn ở repo riêng.</sub>
