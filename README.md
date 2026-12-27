# Wukong — Trăng Đỏ Hoa Quả Sơn

Game hành động 3D trên trình duyệt: Ngộ Không lấy kinh trở về thì Hoa Quả Sơn đã mất,
chỉ còn ngôi đền cũ. Đi tìm nguyên nhân qua Na Tra, Sa Tăng, Bạch Cốt Tinh, Nhị Lang Thần,
Bát Giới phản bội… rồi một mình đối mặt Phật Tổ và Đường Tăng trong ngục đá xích sắt.

## Chơi ngay (GitHub Pages)

Bật **Settings → Pages → Deploy from a branch → `main` / (root)**, rồi mở
`https://<tên-github>.github.io/<tên-repo>/`.

`index.html` ở thư mục gốc là file nạp nhỏ (5.265 byte): nó tải 9 file dữ liệu trong
`chunks/` (đường dẫn tương đối), ghép lại, giải nén gzip ngay trong trình duyệt, kiểm tra
checksum SHA-256 rồi mới vào game. Cách chia nhỏ này để mỗi lần đẩy lên GitHub không bị
lỗi **HTTP 413 (request body too large)** như khi đẩy một file 10,47 MB duy nhất.

> Lưu ý: mở trực tiếp `index.html` bằng `file://` sẽ không tải được các file trong
> `chunks/` (trình duyệt chặn `fetch` file local). Hãy chơi qua GitHub Pages hoặc một
> static server bất kỳ. Cần trình duyệt mới (Chrome/Edge/Safari) hỗ trợ
> `DecompressionStream`; trình duyệt cũ hơn sẽ tự nạp thư viện pako dự phòng từ CDN.
> Game thiết kế chơi chính trên PC, hỗ trợ độ phân giải tới 4K.

## Cấu trúc file

| File | Kích thước (byte) |
|---|---:|
| `index.html` (loader) | 5.265 |
| `chunks/part-01.txt` … `chunks/part-08.txt` | 1.200.000 mỗi file |
| `chunks/part-09.txt` | 752.672 |
| `.nojekyll` | 0 |
| `README.md` | file này |

Tổng dữ liệu game: bản gốc một-file 10.469.182 byte → gzip 7.764.502 byte →
base64 10.352.672 ký tự, chia thành 9 phần, mỗi phần ≤ 1,2 MB.

Checksum kiểm chứng:

- SHA-256 bản game gốc (sau khi ghép + giải nén):
  `b9c66147b943d58de10d985eff810ef00799dc11cd38aed6eeb8234757f340b3`
- SHA-256 dữ liệu gzip (trước khi mã hoá base64):
  `4d4ae29b6b016466accc6f6ab1231c8c648b1ddcd29131b0aa1bce3b3f090745`

Loader tự kiểm tra checksum đầu tiên trước khi chạy game; sai checksum là báo lỗi
và hiện nút thử tải lại, không chạy bản hỏng.

## Đẩy lên GitHub (tránh lỗi 413)

Đẩy theo từng đợt nhỏ, mỗi commit chỉ 2–3 file chunk (≈ 2,4–3,6 MB) để dưới giới hạn
body của API:

1. Commit 1: `index.html`, `.nojekyll`, `README.md`
2. Commit 2: `chunks/part-01.txt`, `chunks/part-02.txt`, `chunks/part-03.txt`
3. Commit 3: `chunks/part-04.txt`, `chunks/part-05.txt`, `chunks/part-06.txt`
4. Commit 4: `chunks/part-07.txt`, `chunks/part-08.txt`, `chunks/part-09.txt`

Đẩy đủ 9 phần rồi mới bật Pages / gửi link chơi, thiếu một phần loader sẽ báo rõ
file nào thiếu.

## Điều khiển (PC)

| Phím | Tác dụng |
|---|---|
| WASD | Di chuyển |
| Chuột trái | Đánh |
| Shift | Né / lướt mây |
| Space | Nhảy (đạp mây) |
| Q | Khóa mục tiêu |
| 1–4 | Pháp thuật |
| F | Tuyệt chiêu |
| E | Tương tác / qua thoại |
| T | Nâng cấp skill |
| Esc | Tạm dừng |

## Nội dung

- Cốt truyện 7 chương. Mở đầu là cinematic 2D vẽ tay trong game: Ngộ Không cưỡi
  Cân Đẩu Vân (lông trĩ, áo choàng bay) gặp Phật Tổ trên biển mây dưới trăng đỏ,
  hỏi sao đi cùng, Phật nói muốn tới Hoa Quả Sơn; về tới nơi nhà đã mất, chỉ còn
  ngôi đền — rồi mờ dần chuyển vào game 3D (E: câu tiếp, S: bỏ qua).
- Sách kỹ năng phát sáng trong HUD: bấm nút sách mở sách, lật 10 trang; bấm vào
  trang của một chiêu mới hiện cây nâng cấp của chiêu đó (2 biến thể rẽ nhánh +
  tinh thông, kèm giá linh khí). Đầu game chỉ mở Phân Thân, các chiêu còn lại hạ
  mini-boss mới mở từng trang (tượng Phật Tổ đá ở map Nhị Lang Thần giữ trang
  Gậy Như Ý), chiêu cuối tự thức tỉnh giữa trận Phật Tổ. Nâng cấp có hiệu ứng
  thật trong gameplay.
- Cây nâng cấp Bay / Gậy tre rèn dần thành Gậy Như Ý / Skill, node khóa–mở.
- HUD máu, mana, nộ, linh khí, thanh máu Boss; menu Chơi tiếp / Chương / Nâng cấp /
  Sách kỹ năng / Cài đặt.
- Map Hoa Quả Sơn rộng: chim, thác nước, hoa đào; map cuối là ngục đá tối xích sắt.
- 8 model nhân vật 3D (Ngộ Không, Nhị Lang Thần, Bát Giới, Phật Tổ, Sa Tăng,
  Đường Tăng, khỉ con, Ngộ Không kiếp sau) tô màu và diễn hoạt trong game.

## Kỹ thuật

- HTML/CSS/JavaScript thuần + Three.js, không build step.
- Toàn bộ game (tranh, icon, 8 model GLB, Three.js) đóng gói trong payload gzip +
  base64 chia 9 phần; loader ghép và giải nén trong trình duyệt, payload sau giải nén
  giống hệt bản một-file (đã kiểm chứng bằng SHA-256 ở trên).
- Ba model cảnh tùy chọn (cổng đền, đảo đá bay, ngục cuối) chưa có file GLB nên game
  dùng bản dựng procedural sẵn có trong code.
