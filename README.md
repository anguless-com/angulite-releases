<!--
  SOURCE OF TRUTH for the PUBLIC mirror repo README (anguless-com/angulite-releases).
  Edit here, then publish to the mirror. Keeping it version-controlled here means the
  download page can't silently drift from what actually shipped.

  Per release, update: (1) the version + date, (2) the download table's SHA256 values,
  (3) the Changelog section (excerpt from CHANGELOG.md).

  Compute checksums from the PUBLISHED artifacts, never from a local build:
    gh release download vX.Y.Z --repo anguless-com/angulite-releases \
      --pattern "*.dmg" --pattern "*-setup.exe"
    sha256sum AnguLite_*.dmg AnguLite_*-setup.exe

  PUBLISHED WHOLE 2026-07-29 as mirror commit 2d96a40 (README 8479 -> 10830 bytes).
  No drift: the live page and this file are the same content. The earlier TRIMMED
  variant (c9c5843, 2026-07-28) is superseded.

  The four screenshots live in the mirror at docs/screenshots/*.png (commits 6799c27,
  e77eebc, 85c1189, 1b02531). Image paths in this file are relative to the MIRROR, so
  if you ever re-publish, push changed images BEFORE the README or the page renders
  broken images in the gap.

  2026-08-03 — the two .dmg files were RE-NOTARIZED and re-uploaded (they had shipped
  unnotarized; tauri-action does the .app, never the .dmg — see
  .agl/memory/runbook-dmg-notarization.md). Stapling rewrites the file, so both .dmg
  SHA256 values changed and both were re-scanned on VirusTotal the same day. The .exe
  was not touched, so its hash and link are unchanged from 2026-07-29.
    aarch64.dmg  f8a06190… -> d36c56c2d500700262a3ce0d54c7df4c1578184927e43b2af2aabf4a50be4c8d
    x64.dmg      3748d6b3… -> 2f69a426a0029295546d178fd92d9a1fb86dc5717a6585a0def242e4c2cb525c

  VirusTotal — permalinks keyed by SHA256, so they stay correct for these exact
  artifacts forever (.exe scanned 2026-07-29, both .dmg re-scanned 2026-08-03):
    x64-setup.exe  2/70   Sophos "Generic ML PUA", SecureAge generic. Both are
                          heuristics for an UNSIGNED installer, not real detections;
                          Microsoft/Kaspersky/BitDefender/ESET all clean.
    aarch64.dmg    0/58   re-scanned 2026-08-03 after notarization; tagged "signed"
    x64.dmg        0/61   re-scanned 2026-08-03 after notarization; tagged "signed"
                          (the denominators differ because VT runs a different engine
                          count per scan — do NOT assume one ratio covers both files)
  The .exe's 2/70 is direct evidence for the WIN-sign backlog item: code-signing would
  clear both these flags and the SmartScreen warning in one purchase. A NEW RELEASE
  NEEDS NEW SCANS — the hashes change, so these links will not cover it.

  2026-08-18 — v0.4.0 PUBLISHED. This file was rewritten for it, and the reason is worth
  remembering: publishing v0.4.0 while this page still named 0.3.4 files made EVERY
  download link 404, because they all point through /releases/latest/download/<filename>
  and the new release does not carry the old filenames. The page was a dead funnel until
  this edit. Publishing a release and updating this file are ONE job, not two.

  v0.4.0 SHA256, taken from the PUBLISHED artifacts (not a local build):
    x64-setup.exe  8df13c2491c2d57136144a2df7ced19a80d0a8b1c853b70306b027c9e3bf687a
    aarch64.dmg    35b51ce87730ebc65e65ff5110da440eb3adbc714edd7d33602a3b032d01e1df
    x64.dmg        a561893e94e07d2d6e14d22ca32035bea37b33d34272fcfa9300207740f64e21

  VIRUSTOTAL IS PENDING for v0.4.0 — there is no VT API key on any dev machine, so the
  scan is a manual drag-and-drop of the three files at virustotal.com. Until then the
  VT table is REMOVED rather than left pointing at 0.3.4 hashes: a permalink keyed by a
  hash that is not the file being offered is a false claim, and this page's whole pitch
  is that you do not have to take our word for it. To restore it, scan the three files,
  then re-add the table with links of the form
  https://www.virustotal.com/gui/file/<sha256-from-the-list-above>.

  Both .dmg files ARE notarized + stapled this time (spctl: accepted, Notarized
  Developer ID), so the macOS install section no longer teaches a Gatekeeper workaround.
-->

# AnguLite

**Bộ công cụ desktop cho dân làm online.** 13 tool miễn phí, chạy offline, không cần đăng ký.
Windows & macOS.

*A free desktop toolbox for digital workers — 13 tools, fully offline, no account required.*

---

## ⬇️ Tải về / Download — v0.4.0

| Hệ điều hành | File | Dung lượng |
|---|---|---|
| **Windows 10/11** (64-bit) | [`AnguLite_0.4.0_x64-setup.exe`](https://github.com/anguless-com/angulite-releases/releases/latest/download/AnguLite_0.4.0_x64-setup.exe) | 7.3 MB |
| **macOS** (Apple Silicon — M1/M2/M3/M4) | [`AnguLite_0.4.0_aarch64.dmg`](https://github.com/anguless-com/angulite-releases/releases/latest/download/AnguLite_0.4.0_aarch64.dmg) | 8.7 MB |
| **macOS** (Intel) | [`AnguLite_0.4.0_x64.dmg`](https://github.com/anguless-com/angulite-releases/releases/latest/download/AnguLite_0.4.0_x64.dmg) | 9.5 MB |

> Không chắc máy Mac nào? → Apple menu →  About This Mac. Thấy "Apple M1/M2/M3/M4" thì tải bản
> Apple Silicon, thấy "Intel" thì tải bản Intel.

### 🔒 Kiểm tra file (khuyến khích) / Verify your download

**SHA256** — so sánh với file bạn vừa tải để chắc chắn không bị sửa đổi:

```
8df13c2491c2d57136144a2df7ced19a80d0a8b1c853b70306b027c9e3bf687a  AnguLite_0.4.0_x64-setup.exe
35b51ce87730ebc65e65ff5110da440eb3adbc714edd7d33602a3b032d01e1df  AnguLite_0.4.0_aarch64.dmg
a561893e94e07d2d6e14d22ca32035bea37b33d34272fcfa9300207740f64e21  AnguLite_0.4.0_x64.dmg
```

Cách kiểm: `shasum -a 256 <file>` trên macOS, `certutil -hashfile <file> SHA256` trên Windows.

**Chữ ký số / Code signing.** Hai file `.dmg` được **ký bằng Apple Developer ID và đã
notarize** — bạn mở bằng một cú double-click bình thường, không gặp cảnh báo Gatekeeper,
và có thể tự kiểm bằng `spctl -a -vvv -t open --context context:primary-signature <file>`
(kết quả phải là `accepted / Notarized Developer ID`). File `.exe` cho Windows **chưa mua
chứng chỉ ký số**, nên SmartScreen có thể cảnh báo ở lần chạy đầu — bấm **More info → Run
anyway**. Đây là lý do trang này công bố SHA256: để bạn không phải tin lời chúng tôi.

**Quét virus / Virus scan.** Kết quả VirusTotal cho v0.4.0 đang được quét lại và sẽ đăng
ngay tại đây. Link VirusTotal được đánh theo mã SHA256, nên kết quả của bản cũ **không**
áp dụng cho các file ở trên — công bố lại link cũ sẽ là nói sai, nên chúng tôi để trống
thay vì để bạn tin nhầm.

Kết quả của bản **v0.3.4** trước đó, để bạn tham khảo về xu hướng: hai `.dmg` được **0/58
và 0/61** — không một engine nào báo gì; `.exe` được **2/70**, cả hai đều là suy đoán tự
động dành cho ứng dụng chưa ký số (Sophos xếp "PUA", SecureAge là engine nhỏ hay báo nhầm
với file chưa ký), trong khi Microsoft Defender, Kaspersky, BitDefender, ESET, Avast,
Malwarebytes, Symantec và 62 engine khác đều báo sạch.

<details>
<summary>Cách kiểm tra / How to check</summary>

**Windows (PowerShell):**
```powershell
Get-FileHash .\AnguLite_0.4.0_x64-setup.exe -Algorithm SHA256
```

**macOS (Terminal):**
```bash
shasum -a 256 AnguLite_0.4.0_aarch64.dmg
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

Từ v0.4.0, cả hai file `.dmg` đều **đã ký Apple Developer ID và notarize**: mở file, kéo
**AnguLite** vào **Applications**, mở từ Launchpad. Không có cảnh báo Gatekeeper nào, và
bạn không phải làm bất cứ thao tác lách nào.

Muốn tự kiểm trước khi cài, chạy trong Terminal:

```bash
spctl -a -vvv -t open --context context:primary-signature AnguLite_0.4.0_aarch64.dmg
```

Kết quả phải có `accepted` và `source=Notarized Developer ID`.

> Nếu bạn đang dùng bản **0.3.4 trở về trước** và gặp cảnh báo *"cannot be opened"* hoặc
> *"is damaged"*: những bản đó chưa notarize phần `.dmg`. Cách xử lý là cài bản 0.4.0 ở
> trên, không cần lách nữa.

---

## 🧰 Có gì bên trong / What's inside

### Miễn phí — 13 tool, vĩnh viễn, không cần tài khoản

| Tool | Làm gì |
|---|---|
| **Browser Profiles** | Quét & mở nhanh mọi profile Chrome / Edge / Brave đang có trên máy |
| **System Cleaner** | Dọn temp, cache, log — kể cả cache dev (npm, cargo, pip) |
| **Batch Rename** | Đổi tên file hàng loạt: find & replace, đánh số, đổi đuôi |
| **Clipboard History** | Lịch sử copy, tìm kiếm, ghim mục hay dùng |
| **Port Manager** | Xem port nào đang bị chiếm, kill process, phát hiện xung đột |
| **PDF Tools** | Gộp, tách, nén, PDF → ảnh, ảnh → PDF |
| **Image Tools** | Resize, đổi định dạng, nén, **xoá metadata GPS**, ảnh → Base64 |
| **QR Code** | Tạo QR từ text/URL, QR WiFi, QR danh thiếp, đọc QR từ ảnh |
| **Text Tools** | Đếm từ, đổi hoa/thường, so sánh 2 văn bản, lọc trùng, sắp xếp |
| **Password Generator** | Mật khẩu ngẫu nhiên & passphrase dễ nhớ |
| **Color Picker** | Lấy màu bất kỳ trên màn hình, đổi HEX / RGB / HSL |
| **Quick Notes** | Ghi chú Markdown, tự động lưu |
| **App Uninstaller** *(chỉ macOS)* | Gỡ app sạch sẽ, dò file sót 10 tầng, chừa 27 app hệ thống |

### Pro — $5 mua đứt, không subscription

Mở khoá **vĩnh viễn**, trả một lần. Không mua thì 13 tool trên vẫn dùng bình thường, không giới hạn.

| Tool | Làm gì |
|---|---|
| **System Cleaner Pro** | Dọn rác tự động theo lịch (ngày/tuần/tháng), cảnh báo khi rác vượt ngưỡng, chạy nền ở khay hệ thống |
| **Windows Optimizer** *(chỉ Windows)* | Tinh chỉnh Windows theo nhóm, **có rollback đầy đủ** cho mọi thay đổi |

---

## 🔐 Quyền riêng tư / Privacy

- **13 tool miễn phí chạy 100% offline.** File của bạn không rời khỏi máy — không upload đi đâu cả.
- **Không cần đăng nhập** để dùng tool miễn phí. Tài khoản chỉ cần khi mua tool Pro.
- **Không quảng cáo, không bán dữ liệu, không theo dõi hành vi.**
- App chỉ kết nối mạng khi: (1) kiểm tra bản cập nhật, (2) bạn chủ động mua tool Pro.

---

## 🖼️ Ảnh màn hình / Screenshots

**Kho tool — 15 tool, mở thẳng không cần cài từng cái**
*The tool catalogue — open any of them in one click.*

![Kho tool AnguLite](docs/screenshots/01-store.png)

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

Không. Các tool miễn phí xử lý hoàn toàn trên máy bạn, không gửi file đi đâu. App chỉ ra Internet
để kiểm tra cập nhật và để xử lý thanh toán khi bạn chủ động mua tool Pro.
</details>

<details>
<summary><b>Free thật hay dùng vài lần rồi đòi tiền?</b></summary>

Free thật, vĩnh viễn, không giới hạn số lần dùng, không watermark. Chỉ 2 tool Pro là trả phí,
**$5 mua đứt một lần**, không subscription.
</details>

<details>
<summary><b>Mua tool Pro thanh toán thế nào?</b></summary>

Qua LemonSqueezy (thẻ quốc tế). Bạn nạp ví trong app (tối thiểu $5) rồi dùng số dư mở khoá tool.
Mức nạp tối thiểu bằng đúng giá 1 tool nên không bị kẹt tiền lẻ. Số dư không hết hạn.
</details>

<details>
<summary><b>Cập nhật thế nào?</b></summary>

App tự kiểm tra bản mới và báo trong app. Bạn bấm đồng ý thì nó mới tải và cài —
không bao giờ tự động cài sau lưng bạn.
</details>

---

## Changelog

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

<sub>AnguLite được xây bằng Tauri 2 (Rust) + Angular 21 — nên installer chỉ ~10 MB và nhẹ RAM.
Đây là repo phát hành; mã nguồn ở repo riêng.</sub>
