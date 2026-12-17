<div align="center">

# IZUMI Live2D Studio

**Studio tách lớp nhân vật AI, rig WebGL2, bắt mặt cục bộ 52-ARKit và Desktop Pet trong suốt đa nền tảng — không cần Live2D Cubism**

Chỉ từ một ảnh minh họa 2D, sử dụng **Google Gemini Nano Banana 3** để tự động tách thành 38 lớp RGBA sạch đẹp, điều khiển ở 60 FPS bằng engine tự viết **WebGL2 Stencil + lưới Bezier 4×4**, hỗ trợ bắt mặt thời gian thực **MediaPipe 52-ARKit** ngay trên trình duyệt, đồng bộ khẩu hình bằng micro/tệp âm thanh và chạy **Desktop Pet trong suốt không viền trên Windows / macOS**.

[**Dùng thử Live Demo**](https://nano-live2d-studio.nano-live2d-studio.workers.dev) · [**Tiếng Việt**](./README.md) · [**English**](./README.en.md)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Cloudflare%20Workers-f38020.svg)](https://nano-live2d-studio.nano-live2d-studio.workers.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-ea580c.svg)](./LICENSE)
[![WebGL2](https://img.shields.io/badge/Engine-WebGL2%2060FPS-10b981.svg)](#kiến-trúc-kỹ-thuật)
[![Desktop Pet](https://img.shields.io/badge/Desktop%20Pet-Windows%20%26%20macOS-2563eb.svg)](#hướng-dẫn-1-desktop-pet-trong-suốt-windows--macos)
[![Gemini API](https://img.shields.io/badge/AI-Gemini%20Nano%20Banana%203-f59e0b.svg)](#hướng-dẫn-3-tạo-và-tách-lớp-nhân-vật-bằng-nano-banana-3)

**Bản demo trực tuyến (upstream):** https://nano-live2d-studio.nano-live2d-studio.workers.dev

<br />

<img src="./docs/images/studio-hero-light.png" alt="IZUMI Live2D Studio giao diện sáng" width="100%" />

</div>

---

## Demo trực tuyến (không cần cài đặt)

> [!TIP]
> **Mở bản demo trực tuyến (upstream):** [https://nano-live2d-studio.nano-live2d-studio.workers.dev](https://nano-live2d-studio.nano-live2d-studio.workers.dev) (triển khai trên Cloudflare Workers)
>
> - **Mở là dùng ngay:** Trải nghiệm render WebGL2 60 FPS, 8 biểu cảm & chuyển động, **bắt mặt webcam 52-ARKit cục bộ 100%** (video không rời khỏi máy), đồng bộ khẩu hình micro, chỉnh khớp tóc, kéo-zoom khung hình và nhập/xuất `.psd` / `.zip`.
> - **Tách lớp AI trực tuyến (BYOK):** Nhấn **Khóa API** ở góc phải trên và dán Google Gemini API Key của bạn để tạo và tách 38 lớp bằng Nano Banana 3.
> - **Cần Desktop Pet trong suốt không viền?** Làm theo mục [Bắt đầu nhanh](#bắt-đầu-nhanh) bên dưới để chạy cục bộ `npm run dev` hoặc `npm run desktop:standalone` (cửa sổ Electron trong suốt cần chạy trên máy).

---

## Tính năng nổi bật

- **Tự động tách 38 lớp Live2D bằng AI (không cần cắt thủ công)**
  - Kết nối Google Gemini API chính thức (`gemini-nano-banana-3` + `gemini-4-hydrogen`), tự động vẽ bù phần bị che khuất (trán, chân cổ, vai áo) và tách riêng tóc mái, hai đuôi tóc, tóc mai, tóc dựng (ahoge), lòng trắng/mống mắt/đốm sáng, mi dưới đứng yên, đường mắt nhắm, các trạng thái miệng loại trừ lẫn nhau, thân và hai tay độc lập.
  - Hỗ trợ **Xem tách lớp 3D (Exploded View)** và **Chỉ hiện lớp (Solo)** để kiểm tra phần vẽ bù; xuất một chạm ra **`.psd` tách lớp chuẩn** hoặc gói chạy **`.zip`**.
- **Engine Live2D WebGL2 60 FPS (đầy đủ 16 kỹ thuật cốt lõi)**
  - **Bộ biến dạng cong 4×4 & tổng hợp 4 góc:** Biến thiên độ sâu ngũ quan kết hợp nội suy song tuyến tính `ax × ay`, kèm **bàn xoay 3×3 XY**, **điểm bám Keyform hình thoi**, hiển thị trực tiếp **Warp/Rotation Deformer** và **lưới ArtMesh cắt theo alpha**.
  - **Hàn khe nối (Glue) + Thứ tự vẽ động (Dynamic Z) + Mặt nạ cắt (Stencil):** Giữ kín vùng cằm-cổ, chân tóc-đỉnh đầu và vai áo khi xoay góc lớn; tự đảo thứ tự vẽ tai/tóc mai phía xa; hỗ trợ gán và đảo ngược Clipping Mask theo từng lớp.
  - **Vật lý con lắc đa đoạn & chuyển động chờ tự nhiên:** Mô phỏng tóc mái, đuôi tóc, tóc mai, tóc dựng, đốm sáng mắt nảy (eye-jelly) và hai tay theo quán tính; có sẵn 4 preset cảm giác vật lý và 3 nhịp chớp mắt tự nhiên.
- **Bắt mặt cục bộ 52-ARKit & đồng bộ khẩu hình 5 nguyên âm**
  - Chạy **MediaPipe Face Landmarker** 100% trong trình duyệt (52 trọng số ARKit + góc đầu 3D + độ nhấp nhô trục Y), tích hợp bộ lọc One-Euro độ trễ thấp và chế độ lưới điểm riêng tư — không tải video lên máy chủ.
  - Nhận diện khẩu hình 5 nguyên âm (**A / I / U / E / O**) theo thời gian thực từ **micro** hoặc **tệp âm thanh cục bộ (MP3/WAV)** kèm thanh phổ 12 dải tần và 9 biểu cảm loại trừ lẫn nhau.
- **Đồng bộ 1 camera xuyên tiến trình (Web Studio + Desktop Pet + OBS)**
  - Chỉ cần bật webcam/micro **một lần** trên giao diện web Studio, bus SSE cục bộ sẽ truyền thông số tư thế theo thời gian thực sang **Desktop Pet Electron (Windows / macOS)** và **OBS Browser Source**.
  - Tránh hoàn toàn lỗi xung đột camera DirectShow trên Windows và giảm đáng kể tải GPU/CPU.
- **Desktop Pet trong suốt không viền (Windows & macOS)**
  - Avatar trong suốt 100% nổi trên cùng PowerPoint, IDE, trình duyệt và phần mềm quay màn hình (OBS, QuickTime, Screen Studio).
  - Hỗ trợ kéo thả vị trí, cuộn chuột đổi kích thước, dõi theo con trỏ chuột toàn màn hình 30 Hz, menu khay hệ thống / thanh menu và phím tắt xuyên chuột toàn cục (`Ctrl+Shift+L` trên Windows / `⌘⇧L` trên macOS).
- **Tinh chỉnh tóc, kéo-zoom mượt mà & giao diện thuần tiếng Việt**
  - Nút **Chỉnh tóc** ở thanh dưới cho phép dịch **1 px** (`← ↑ ↓ →`), chỉnh lệch X/Y và tỉ lệ cục bộ cho từng lớp tóc, tự lưu và đồng bộ ngay sang Desktop Pet.
  - Giữ chuột trái kéo khung hình tự do, cuộn để phóng to/thu nhỏ, nhấp để căn giữa. Bản fork `IZUMI_LIVE2D` đã được Việt hóa toàn bộ giao diện và lược bỏ các ngôn ngữ khác để tập trung dùng tiếng Việt.

---

## Hình ảnh minh họa

<table>
  <tr>
    <td width="50%">
      <img src="./docs/images/studio-hero-dark.png" alt="Giao diện tối và thanh thông số 60 FPS" />
      <p align="center"><sub><b>Giao diện tối & thanh theo dõi thông số 60 FPS trực tiếp</b></sub></p>
    </td>
    <td width="50%">
      <img src="./docs/images/hair-adjust-and-rig.png" alt="Bảng chỉnh tóc" />
      <p align="center"><sub><b>Bảng Chỉnh tóc (dịch 1 px + đồng bộ trực tiếp sang Desktop Pet)</b></sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/images/expressions-showcase.jpg" alt="8 biểu cảm" />
      <p align="center"><sub><b>8 biểu cảm loại trừ lẫn nhau (không chồng miệng / không lỗi mắt)</b></sub></p>
    </td>
    <td width="50%">
      <img src="./docs/images/arms-sway-showcase.jpg" alt="Đung đưa hai tay theo nhịp thở" />
      <p align="center"><sub><b>Hai tay tách riêng đung đưa theo nhịp thở & quán tính nghiêng đầu</b></sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/images/desktop-pet-panel.png" alt="Bảng điều khiển Desktop Pet và OBS" />
      <p align="center"><sub><b>Desktop Pet trong suốt Windows / macOS, PiP trình duyệt & nguồn OBS</b></sub></p>
    </td>
    <td width="50%">
      <img src="./docs/images/character-library.png" alt="Thư viện nhân vật" />
      <p align="center"><sub><b>Thư viện nhân vật hỗ trợ ẩn/khôi phục mẫu & quản lý dự án riêng</b></sub></p>
    </td>
  </tr>
</table>

---

## Kiến trúc kỹ thuật

```mermaid
flowchart LR
  A["Ảnh nhân vật 2D"] --> B["Gemini Nano Banana 3 tách lớp<br/>+ Gemini 4 nhận diện điểm neo"]
  B --> C["Hậu xử lý điểm ảnh<br/>(Tách nền / Tách mi / Tách tay)"]
  C --> D["WebGL2 Stencil + lưới Bezier 4x4<br/>60 FPS + Vật lý con lắc"]
  E["1 Webcam (52-ARKit)<br/>+ Micro / Âm thanh"] --> D
  D --> F["Web Studio chính<br/>(Thông số trực tiếp + Chỉnh tóc)"]
  D -->|"/api/sync/push -> SSE /api/sync/stream"| G["Desktop Pet Electron<br/>Windows / macOS trong suốt"]
  D -->|"?overlay=1&bg=transparent"| H["OBS Studio Browser Source"]
```

---

## Bắt đầu nhanh

> **Muốn xem thử trước?** Mở thẳng bản demo trực tuyến (upstream): [https://nano-live2d-studio.nano-live2d-studio.workers.dev](https://nano-live2d-studio.nano-live2d-studio.workers.dev)

### Yêu cầu môi trường

- **Node.js 20+** (khuyên dùng Node.js 22 LTS trở lên)
- **npm 10+**
- (Tùy chọn) [Google AI Studio Gemini API Key](https://aistudio.google.com/apikey) — chỉ cần khi muốn **tạo hoặc tách lớp nhân vật mới** bằng AI; xem mẫu sẵn, nhập `.psd`/`.zip`, bắt mặt 52-ARKit, khẩu hình micro và Desktop Pet đều **chạy cục bộ miễn phí 100%, không cần API Key**.

### 1. Clone và cài phụ thuộc

```bash
git clone https://github.com/miyagitaisuki/IZUMI_LIVE2D.git
cd IZUMI_LIVE2D
npm install
```

### 2. Cấu hình API Key (tùy chọn)

Bạn có thể dán khóa trực tiếp ở nút **Khóa API** góc phải trên (lưu cục bộ `localStorage` của trình duyệt), hoặc sao chép `.env.example`:

```bash
cp .env.example .env
# Mở .env và điền GEMINI_API_KEY=khoa_cua_ban
```

### 3. Khởi chạy cục bộ (Windows / macOS / Linux)

```bash
npm run dev
```

Mở trình duyệt tại **http://localhost:5173**:
- Giao diện Web Studio: `http://localhost:5173`
- Backend cục bộ & bus đồng bộ bắt mặt xuyên tiến trình: `http://localhost:3001`

### 4. Triển khai bản web lên Cloudflare Workers (tùy chọn)

Dự án đã có sẵn `wrangler.jsonc` và `worker/index.ts`:

```bash
npm run build
npx wrangler deploy
```

---

## Hướng dẫn sử dụng

### Hướng dẫn 1: Desktop Pet trong suốt (Windows & macOS)

Cho nhân vật Live2D nổi trong suốt 100% trên màn hình và **dùng chung 1 camera/micro** với Web Studio.

#### Cách A: Mở từ Web Studio (khuyên dùng, tự động đồng bộ)
1. Chạy `npm run dev` và mở `http://localhost:5173`.
2. Ở thanh dưới, bật **Bắt mặt** để khởi động webcam / micro.
3. Nhấn **Cửa sổ nổi** ở góc phải trên → **Khởi chạy Desktop Pet**.
4. Cửa sổ Desktop Pet trong suốt sẽ nổi lên trên cùng và tự động đồng bộ trực tiếp từ Studio (`Đang đồng bộ` chuyển xanh lá).

#### Phím tắt & thao tác Desktop Pet
| Thao tác | Windows | macOS |
| :--- | :--- | :--- |
| Di chuyển nhân vật | Giữ chuột trái kéo trực tiếp | Giữ chuột trái kéo trực tiếp |
| Phóng to / thu nhỏ | Cuộn chuột trên nhân vật | Cuộn chuột / bàn di chuột |
| Đổi bên màn hình (Trái ⇄ Phải) | Nhấn **Đổi bên** hoặc `Ctrl + Shift + S` | Nhấn **Đổi bên** hoặc `⌘ + Shift + S` |
| Khóa / mở khóa xuyên chuột | `Ctrl + Shift + L` (hoặc menu khay) | `⌘ + Shift + L` (hoặc biểu tượng menu) |
| Hiện thanh thao tác nhanh | Di chuột vào đáy nhân vật | Di chuột vào đáy nhân vật |
| Menu khay hệ thống | Nhấp phải biểu tượng góc dưới phải | Nhấp biểu tượng trên thanh menu |

#### Cách B: Chạy độc lập ngoại tuyến
```bash
npm run desktop:standalone
```
Nếu Web Studio đang mở, Desktop Pet sẽ tự động đồng bộ; nếu chưa mở, nó tự chạy máy chủ tĩnh nội bộ để vẫn dõi theo chuột, thở và bắt mặt/micro độc lập.

#### Cách C: Đóng gói `.exe` (Windows) hoặc `.dmg` (macOS)
- **Windows** (xuất vào `release/`):
  ```bash
  npm run build:desktop:win
  ```
- **macOS** (xuất vào `release/`):
  ```bash
  npm run build:desktop:mac
  ```
- **Đóng gói tự động qua GitHub Actions:** Sao chép [`docs/release-desktop.yml.example`](./docs/release-desktop.yml.example) sang `.github/workflows/release-desktop.yml`, sau đó đẩy tag phiên bản (ví dụ `git tag v1.0.0 && git push origin v1.0.0`) để tự build Windows `.exe` và macOS `.dmg`.

---

### Hướng dẫn 2: Đưa nguồn trong suốt vào OBS Studio

1. Chạy Studio (`npm run dev`), bật **Bắt mặt** hoặc **Micro** nếu cần.
2. Nhấn **Cửa sổ nổi** → **Chép URL OBS** (dạng `http://localhost:5173/?overlay=1&bg=transparent`).
3. Trong OBS Studio, thêm **Browser Source**, dán URL, đặt kích thước `864 × 1152`. Nền trong suốt gốc, không cần bộ lọc phông xanh.

---

### Hướng dẫn 3: Tạo và tách lớp nhân vật bằng Nano Banana 3

1. Nhấn **Khóa API** ở góc phải trên và điền Google Gemini API Key chính thức (cần **Paid Tier** có bật thanh toán để dùng `gemini-nano-banana-3`).
2. Nhấn nút **Tách lớp** màu cam ở góc trái trên.
3. Tải lên ảnh nhân vật **chính diện, cân đối, nền trơn** (hoặc nhập mô tả để tạo ảnh mới).
4. Chọn **Rig chi tiết đầy đủ (24+ lớp · Tốt nhất cho bắt mặt)** rồi bắt đầu tách lớp. Các lớp RGBA sẽ xuất hiện theo thời gian thực và tự động căn chỉnh điểm neo.
5. Sau khi tải lên sân khấu, bạn có thể vào **Xuất / Nhập** để lưu **`.psd` tách lớp** hoặc **gói rig `.zip`**.

---

### Hướng dẫn 4: Chỉnh tóc để khử khe lệch nhỏ

1. Nhấn **Chỉnh tóc** trên thanh dưới.
2. Chọn lớp tóc cần chỉnh (`Đuôi tóc (T)`, `Đuôi tóc (P)`, `Tóc mái trước`, `Tóc mai (T)`, `Tóc mai (P)`, `Tóc dựng`, ...).
3. Dùng nút mũi tên **1 px** (`← ↑ ↓ →`) hoặc thanh trượt **X / Y / Tỉ lệ cục bộ** để khớp kín.
4. Mọi thay đổi tự động lưu trong trình duyệt và đồng bộ ngay sang Desktop Pet.

---

### Hướng dẫn 5: Ẩn / khôi phục nhân vật mẫu

1. Nhấn **Thư viện** ở góc trái trên.
2. Nhấn biểu tượng xóa ở nhân vật mẫu để ẩn khỏi thanh chọn nhanh và thư viện (nhân vật tự tạo sẽ bị xóa vĩnh viễn).
3. Muốn lấy lại nhân vật mẫu, nhấn **Khôi phục đã ẩn** ở đầu Thư viện.
4. Nếu muốn thay hẳn tệp mẫu trong bản fork, xóa hoặc thay thế thư mục `public/presets/re7-pro` và `public/presets/re7-girl`.

---

## Cấu trúc thư mục

```text
IZUMI_LIVE2D/
├── desktop/                     # Desktop Pet Electron trong suốt (Windows / macOS)
│   ├── main.cjs                 # Cửa sổ trong suốt, menu khay hệ thống, con trỏ toàn cục, server tĩnh
│   └── preload.cjs              # Cầu nối IPC an toàn & phím tắt đa nền tảng
├── docs/images/                 # Ảnh minh họa cho README
├── public/presets/              # Mô hình mẫu tùy chọn (re7-pro, re7-girl)
├── server/
│   ├── index.ts                 # Express API, SSE stream tách lớp, bus đồng bộ bắt mặt xuyên tiến trình
│   └── nanoBanana.ts            # Pipeline Google Gemini v1beta (NB3 + Gemini 4)
├── src/
│   ├── components/
│   │   ├── Live2DStage.tsx      # Vòng lặp WebGL2 60FPS, thở/chờ tự nhiên, PiP & kéo Desktop Pet
│   │   ├── RightInspector.tsx   # Thanh thông số 60FPS, danh sách lớp & công tắc vật lý
│   │   ├── HairAdjustPopover.tsx# Cửa sổ chỉnh tóc (dịch 1px X/Y & tỉ lệ cục bộ)
│   │   ├── MocapPod.tsx         # Bảng bắt mặt webcam + lưới điểm riêng tư 468 điểm
│   │   ├── HistoryDrawer.tsx    # Thư viện nhân vật (ẩn/khôi phục mẫu & quản lý dự án)
│   │   ├── CreatorModal.tsx     # Trình tạo & tách lớp nhân vật bằng AI
│   │   └── ApiSettingsModal.tsx # Cài đặt Gemini API (BYOK)
│   ├── engine/
│   │   ├── webgl2Renderer.ts    # WebGL2 Stencil/Bezier, rig tay/tóc/mắt/miệng
│   │   ├── physics.ts           # Vật lý con lắc đa đoạn (tóc, tay, đốm sáng mắt)
│   │   ├── partPostProcessor.ts # Giữ nét gốc, tách vi lớp mi & miệng
│   │   └── presets.ts           # 9 biểu cảm & 5 chuyển động mẫu
│   ├── mocap/
│   │   ├── faceTracker.ts       # MediaPipe 52-ARKit + bộ lọc One-Euro + theo dõi trục Y mũi
│   │   └── audioLipSync.ts      # Đồng bộ khẩu hình âm thanh thời gian thực (Web Audio)
│   ├── i18n.tsx                 # Cấu hình giao diện thuần tiếng Việt (chỉ giữ locale 'vi')
│   ├── vi.ts                    # Từ điển Việt hóa toàn bộ chuỗi giao diện
│   └── utils/rigArchive.ts      # Nhập/xuất PSD tách lớp & gói ZIP (ag-psd + JSZip)
├── worker/
│   └── index.ts                 # Cloudflare Workers router & proxy BYOK Gemini API
├── wrangler.jsonc               # Cấu hình triển khai Cloudflare Workers
└── docs/release-desktop.yml.example # Mẫu GitHub Actions build Windows .exe & macOS .dmg
```

---

## Câu hỏi thường gặp

**Hỏi: Không có Gemini API Key có chạy được không?**
Có. Xem nhân vật mẫu, nhập `.psd` / `.zip`, bắt mặt webcam 52-ARKit, đồng bộ khẩu hình micro và Desktop Pet Windows / macOS đều chạy cục bộ 100%, không cần API Key.

**Hỏi: Mở song song Web Studio và Desktop Pet có bị xung đột camera không?**
Không. Bạn chỉ cần bật bắt mặt/micro một lần ở Web Studio, dữ liệu sẽ truyền qua SSE cục bộ sang Desktop Pet và OBS Browser Source nên không bị chiếm quyền camera hai lần.

**Hỏi: Khi đã khóa xuyên chuột, không nhấn được vào Desktop Pet thì mở lại thế nào?**
Nhấn phím tắt toàn cục: Windows / Linux `Ctrl + Shift + L`, macOS `⌘ + Shift + L`; hoặc nhấp phải biểu tượng **IZUMI Live2D** dưới khay hệ thống / thanh menu và chọn **Mở khóa kéo chuột**.

---

## Giấy phép

Dự án phát hành theo giấy phép [MIT License](./LICENSE).
