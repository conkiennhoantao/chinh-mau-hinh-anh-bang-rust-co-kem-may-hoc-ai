A7C Color Lab — Rust Native 1.1
Ứng dụng chỉnh màu ảnh desktop viết bằng Rust. Giao diện native bằng eframe/egui; xử lý pixel, AI và LUT chạy bằng Rust. Không dùng HTML, JavaScript, WebAssembly hoặc trình duyệt nhúng.
Điểm nâng cấp ở 1.1
- Preview bất đồng bộ: xử lý màu và AI chạy trên worker riêng; giao diện không phải chờ worker hoàn thành mới vẽ frame tiếp theo. Các yêu cầu preview cũ được bỏ qua khi đã có yêu cầu mới hơn.
- Mở ảnh bất đồng bộ: giải mã JPEG/PNG và đọc EXIF Orientation ở worker; UI chỉ tạo thumbnail/texture khi nhận ảnh đã giải mã.
- Xuất JPEG nền: xuất một ảnh hoặc hàng loạt ảnh ở worker riêng, có tiến trình và nút hủy giữa các ảnh.
- Không deep-clone mô hình AI: mô hình dùng Arc, được chia sẻ giữa UI, preview worker và export worker.
- Giảm chi phí vòng lặp pixel: tham số BTreeMap được unpack một lần vào ResolvedParams; bỏ format!/tra cứu map trên từng pixel; bỏ HSL, grading, curve và blur khi các nhóm đó không được dùng; buffer kết quả cấp phát mới thay vì clone ảnh nguồn.
- Nâng chất lượng màu: curve nội suy float; exposure và white balance chuyển qua linear light; histogram 256 bin dùng cho percentile; scale hạt theo kích thước ảnh; glow dùng hai lượt blur.
- AI/LUT: sửa giới hạn Oklab để giữ vùng lam đậm; làm mượt LUT kể cả biên; Ridge dùng Cholesky; MLP dùng cosine learning-rate decay; gradient mini-batch dùng mảng stack; apply_lut_protected chạy song song.
- Ảnh xuất: AI LUT được bake ở 33³; preview tiếp tục dùng 17³ để nhẹ hơn.
- Lưu trạng thái: preset cá nhân và danh sách yêu thích lưu trong thư mục dữ liệu ứng dụng thay vì phụ thuộc thư mục PowerShell hiện tại.
- Phím tắt và giao diện: Ctrl+Z / Ctrl+Y / Ctrl+Shift+Z không chiếm phím khi đang nhập văn bản; thông báo hết hạn theo thời gian thực; chế độ 100% có thanh cuộn.
- EXIF Orientation: tự xoay/lật ảnh theo metadata khi mở JPEG.
- Giới hạn CPU: Rayon mặc định dùng tối đa 8 luồng và cố gắng để lại một luồng logic cho hệ thống/UI.
Tính năng chính
- Mở nhiều ảnh JPEG / PNG, kéo thả ảnh vào cửa sổ, xem thumbnail và chọn nhiều ảnh.
- Xem ảnh gốc khi giữ nút so sánh; hoàn tác, làm lại, đặt lại và xem 100%.
- Chỉnh Exposure, Contrast, Highlights, Shadows, Blacks, Whites, Temperature, Tint, Saturation, Vibrance, Dehaze, Color Grading, Fade, Grain, Vignette, Clarity, Sharpen, Glow và Color Isolation.
- Chỉnh 8 dải HSL, 4 đường cong RGB / R / G / B, bật tắt nhóm thông số và điều chỉnh cường độ preset.
- 81 preset tích hợp; lưu, cập nhật, đổi tên, xóa preset riêng; nhập / xuất preset JSON; sao chép thông số và áp cho nhiều ảnh.
- Phân tích ảnh: histogram, độ sáng, tương phản, cân bằng RGB, saturation, vùng tối / cháy sáng; gợi ý preset.
- AI Color trong Oklab: một cặp ảnh dùng Polynomial Ridge bậc 3; từ hai cặp ảnh dùng Context MLP 13-16-16-3. Có validation, early stopping, giữ trọng số tốt nhất, lưu / nạp mô hình JSON.
- Tạo LUT nội bộ, nội suy tetrahedral và xuất 3D LUT .cube 33³.
- Xuất JPEG theo chất lượng lựa chọn và xuất hàng loạt ảnh đã chọn.
Yêu cầu
- Windows 10/11 64-bit.
- Rust toolchain stable (khuyến nghị Rust 1.85 trở lên), cài từ https://rustup.rs/.
- Nếu Cargo yêu cầu linker C/C++, cài Visual Studio Build Tools với workload Desktop development with C++.
Chạy ứng dụng
Mở PowerShell tại thư mục chứa Cargo.toml:
cargo run --release
Hoặc chạy run_windows.bat.
Giới hạn số luồng CPU
Mặc định ứng dụng sử dụng tối đa 8 luồng Rayon và để dành một luồng logic nếu có thể. Để giới hạn còn 4 luồng trong phiên PowerShell hiện tại:
$env:A7C_CPU_THREADS = "4"
cargo run --release
Có thể đổi 4 thành 1, 2, 3, v.v. Giới hạn này áp dụng cho các đoạn xử lý song song dùng Rayon, không phải tổng số thread của toàn bộ ứng dụng.
Font tiếng Việt
Ứng dụng nạp font hệ thống, không đóng gói font bản quyền vào project. Ưu tiên Segoe UI → Arial → Tahoma trên Windows; có đường dẫn dự phòng Noto Sans / DejaVu Sans trên Linux và Arial trên macOS. Nếu máy thiếu các font này, egui dùng font mặc định.
Đóng gói EXE
cargo build --release
File thực thi nằm tại:
target\release\a7c-color-lab.exe
Hoặc chạy build_windows.bat.
Huấn luyện AI
1. Mở hai ảnh có cùng nội dung và cùng crop (một ảnh gốc, một ảnh đã chỉnh màu), hoặc mở ảnh gốc rồi chọn ảnh đích từ máy.
2. Chọn ảnh Nguồn và Đích, sau đó bấm Thêm cặp ảnh.
3. Với một cặp, ứng dụng dùng Polynomial Ridge bậc 3. Từ hai cặp trở lên, ứng dụng dùng Context MLP.
4. Bấm Huấn luyện AI. Có thể dừng huấn luyện; mô hình tốt nhất được giữ sau khi hoàn tất.
5. Điều chỉnh Cường độ AI, lưu mô hình JSON hoặc xuất LUT .cube 33³.
Khi có dưới 4 cặp, báo cáo validation được ghi rõ là pixel-split validation; các pixel validation được tách từ cùng ảnh nên không tương đương kiểm định trên bộ ảnh độc lập. Từ 4 cặp, validation được tách theo ảnh.

Khuyến nghị các cặp ảnh nên có cùng chủ thể / crop và cùng không gian màu đầu vào. Nếu hai ảnh khác bố cục hoặc căn chỉnh, mô hình có thể học sai chuyển đổi.
Dữ liệu người dùng
- user_presets.json và app_state.json lưu trong thư mục dữ liệu ứng dụng do directories::ProjectDirs cung cấp; không phụ thuộc thư mục PowerShell hiện tại.
- Mô hình AI và LUT được lưu tại vị trí do người dùng chọn.
- Ảnh không được tải lên mạng; ứng dụng xử lý ảnh cục bộ.
Ghi chú về hiệu năng và giới hạn
- Preview sử dụng ảnh thu nhỏ tối đa 1600 px cạnh dài và LUT 17³; ảnh JPEG xuất dùng ảnh gốc và LUT 33³. Vì vậy preview có thể khác nhẹ so với ảnh xuất cuối cùng.
- Worker preview bỏ qua yêu cầu lỗi thời khi có thao tác mới hơn. Công việc pixel hiện tại không bị ngắt giữa chừng, nhưng kết quả cũ sẽ không được đưa lên giao diện.
- Giải mã ảnh, preview và xuất JPEG chạy nền. Một số thao tác ít dùng như tạo cặp huấn luyện từ ảnh đang mở, phân tích/gợi ý preset và xuất LUT .cube vẫn có phần xử lý đồng bộ.
- Giới hạn 50 MP chỉ đưa ra cảnh báo; ảnh lớn vẫn có thể cần nhiều RAM, đặc biệt khi bật Clarity, Sharpen hoặc Glow.
- Chưa có số đo benchmark trên nhiều cấu hình máy. Không cam kết mức tăng tốc cố định như 10× hay 50×; hiệu năng thực tế tùy CPU, độ phân giải và nhóm hiệu ứng đang bật.
Ghi chú về độ tương đương với HTML gốc
HTML ban đầu chứa một WebAssembly đã biên dịch nhưng không kèm mã nguồn engine xử lý pixel ban đầu. Project này viết lại engine bằng Rust dựa trên các thông số, giao diện và luồng chức năng có trong HTML. Chức năng và các nhánh thuật toán được giữ theo cấu trúc gốc, nhưng kết quả màu không được đảm bảo giống từng pixel với bản HTML/WASM.

Trạng thái kiểm thử: project được cập nhật trong môi trường không có cargo / rustc, nên chưa thể chạy cargo check, cargo test hoặc build EXE tại đây. Cần kiểm tra build trên máy Windows bằng cargo run --release; nếu Cargo báo lỗi, log đầu tiên sẽ là căn cứ để chỉnh tiếp.
