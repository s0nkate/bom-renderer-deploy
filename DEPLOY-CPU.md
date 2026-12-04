# Deploy BOM Renderer: VPS không GPU

Candidate **v2026.12.04.2** — **PENDING_VM_VALIDATION**.
Repo và release đều PRIVATE. Bản này dành riêng Linux CPU: Unity graphical Player render bằng
Mesa llvmpipe trên Xvfb và encode H.264 bằng OpenH264. Không phải Dedicated Server.

## Máy phù hợp và giới hạn

- Ubuntu 22.04/24.04 x86_64, glibc >= 2.35; đủ CPU/RAM và disk để chạy Unity + ba software encoders.
- Không cần NVIDIA, CUDA hoặc thiết bị âm thanh vật lý. Audio vẫn lấy từ game, không dùng microphone VPS.
- Setup cài Mesa/Xvfb, xác minh OpenGL >= 4.3 và llvmpipe thật, không giả phiên bản OpenGL.
- FFI SOFTWARE prebuilt riêng có policy ABI1, simulcast ABI2 và software simulcast capability v1.
- Không dùng nhầm native/profile GPU. Đây là software mode được chọn rõ ràng, không phải fallback của bản GPU.
- Render và encode đều dùng CPU: **1080p60 là target, chưa bảo đảm VPS không GPU đạt 60 FPS**.
  Không có benchmark CPU production trong lần đóng gói này.

## Token và cấu hình

Tạo GitHub **fine-grained PAT**, resource owner `s0nkate`, chỉ repo `bom-renderer-deploy`:
**Contents: Read-only**, **Metadata: Read-only**. Không cấp write, workflow, admin hoặc quyền repo source.
Mở PuTTY/SSH vào VPS và chạy lệnh. Nhập PAT tại prompt ẩn, không đưa vào history, URL hoặc chat.
Lần đầu nhập renderer token Backend ở prompt ẩn riêng. Installer giữ credential hiện có khi redeploy.

Lệnh đặt `BOM_RENDERER_ID=cpu1`; VPS khác dùng `cpu2` với lệnh handover tương ứng.
Không chạy cùng một ID trên hai máy. Legacy ID trống chỉ dành luồng single-renderer.
Room `bom-arena-live`; identity `unity-bom-arena-live-cpu1`; video `battle-camera`; audio `battle-audio`.
Role YOU/OTHER do Backend quyết định, standby vẫn render và publish.

## Cài bằng một lệnh

<!-- PINNED-COMMAND -->
Lệnh có SHA256 được điền sau khi archive private được kiểm tra xong.
<!-- /PINNED-COMMAND -->

Lệnh pin bootstrap commit/SHA256 và release archive SHA256; tải qua authenticated GitHub REST API.
Không cần gh, source clone, WinSCP, build native hay Unity Editor trên VPS.
APT chờ lock an toàn tối đa 900 giây. Setup tạo Xvfb có XAUTHORITY riêng, audio và kiểm tra SOFTWARE FFI.
Giữ `SDL_IM_MODULE=none XMODIFIERS=@im=none`. Không thêm `-nographics`.
Service systemd hoặc supervisor detached giữ renderer chạy khi ngắt SSH;
container cần startup hook của provider cho reboot. Installer không cài NVIDIA driver/CUDA cho bản CPU.

## Profile và nghiệm thu

| Layer | Kích thước | FPS target | Bitrate target |
|---|---|---:|---:|
| High | 1920×1080 | 60 | 6500 kbps |
| Medium | 1280×720 | 60 | 2500 kbps |
| Low | 854×480 | 60 | 1000 kbps |

Target bitrate chịu congestion control. FPS phụ thuộc CPU quota, tốc độ mỗi core, scene và tải encoder.
Đừng dùng tổng %CPU để kết luận có đủ throughput.

```bash
sudo bash /workspace/bom-renderer/check-status.sh --wait 120
sudo bash /workspace/bom-renderer/restart-game.sh
sudo tail -F /workspace/bom-renderer/logs/Player.log
python3 /workspace/bom-renderer/Tools/BomRenderer/collect-vfx-performance.py --renderer-dir /workspace/bom-renderer --seconds 60 --out /tmp/bom-cpu-60s
```

Mở FE khi đo. Cần `llvmpipe`, `EncoderBackendSoftware`, OpenH264, `hardwareEncoding=false`
và ba RID thật với kích thước 1920×1080 / 1280×720 / 854×480, encoded/sent counters tăng.
Kiểm tra render/capture/FFI/encode/outbound FPS độc lập với FPS decode/render của trình duyệt.
Không diễn giải status CPU healthy thành NVIDIA NVENC validation.

## Redeploy và rollback

Chạy lại lệnh pinned của đúng bản CPU; ID/token và config private được giữ.
Release/state nằm ở `/workspace/bom-renderer.releases` và `/workspace/bom-renderer.shared`.
Transaction tự phục hồi release trước khi activation thất bại. Nếu hiệu năng kém sau khi đã chạy,
chạy lệnh pinned của **CPU release trước** với cùng ID. Lần đầu chưa có bản trước thì stop bằng
`sudo bash /workspace/bom-renderer/stop-game.sh` để giữ log kiểm tra.
Không đổi plugin lẻ hoặc trộn profile GPU. Xem `release.json` trong `.shared` để biết current/previous.

Local compiled/ABI checks khác với chạy thật. CPU render, audio, LiveKit, ba layer,
combat liên tục và decoded FPS vẫn **PENDING_VM_VALIDATION**.
