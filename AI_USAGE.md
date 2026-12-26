# Lịch sử

### Nguyễn Tuấn Anh - 20237293

### 1. Phân tích tài liệu yêu cầu và đề xuất kiến trúc ứng dụng

- **Thời gian** — 19/11/2026.
- **Người sử dụng** — Nguyễn Tuấn Anh (`11hnatgn`).
- **Công cụ/mô hình** — Antigravity và MinGW-w64 GCC 12.1.0.
- **Mục đích** — Đọc hiểu tài liệu yêu cầu đồ án ứng dụng brute force mật khẩu (C + OpenMP + GUI), kiểm tra môi trường sẵn có trên máy và đề xuất kiến trúc mã nguồn trước khi triển khai.
- **Prompt hoặc tóm tắt prompt** — “dựa trên file này, đọc hiểu và trình bày ý tưởng code app cho app brute force này cho tôi trong folder này. chưa làm gì vội, đọc hiểu và nêu những gì đã nắm được”.
- **Kết quả** — Tóm tắt yêu cầu cốt lõi (C, OpenMP, GUI Win32/GTK, MD5/SHA1 qua OpenSSL, kỹ thuật Index Mapping, 4 chế độ chạy và Benchmark, 4 khu vực giao diện). Xác định môi trường có sẵn MinGW-w64 GCC 12.1.0 (hỗ trợ OpenMP, Win32 API) nhưng chưa cài GTK/OpenSSL. Đề xuất kiến trúc tách bạch UI (`ui.c`, `worker.c`) và Core Logic (`brute_force.c`, `hash_utils.c`) để thuận tiện phân chia công việc trên Git.
- **Phần đã sử dụng** — Toàn bộ phương án kiến trúc tách thư mục `include/`, `src/`, `Makefile` và cơ chế chạy OpenMP trên worker thread riêng kết hợp so sánh hash theo mảng byte thô.
- **Chỉnh sửa của nhóm** — Tuấn Anh yêu cầu dừng ở bước phân tích trước khi tạo tệp, sau đó chốt phương án dựng khung chạy hoàn chỉnh bằng Win32 API thuần và giữ cấu trúc tách logic để Quang Anh dễ kiểm tra, chỉnh sửa.
- **Kiểm chứng** — Đối chiếu danh sách chức năng, tham số và 4 khu vực giao diện với tài liệu 9 trang của đề bài.
- **Commit/issue liên quan** — Trao đổi thiết kế trong chat; làm cơ sở cho commit `4ddc4fc`.

### 2. Xây dựng khung mã nguồn hoàn chỉnh cho ứng dụng Brute Force

- **Thời gian** — 19/11/2026.
- **Người sử dụng** — Nguyễn Tuấn Anh (`11hnatgn`).
- **Công cụ/mô hình** — Antigravity, GCC MinGW-w64 12.1.0, GNU Make, OpenMP và Win32 API.
- **Mục đích** — Dựng khung mã nguồn đầy đủ và chạy được ngay (giao diện Win32 thuần, luồng nền worker, phần lõi brute force OpenMP và bộ kiểm thử lõi) kèm ghi chú bàn giao phần thuật toán.
- **Prompt hoặc tóm tắt prompt** — Xác nhận 3 yêu cầu: dựng khung chạy hoàn chỉnh nhưng ghi chú rõ là khung để Quang Anh kiểm tra và chỉnh sửa; thiết lập sẵn để build chạy nhanh gọn; dùng giao diện Win32 thuần trước.
- **Kết quả** — Tạo đầy đủ cấu trúc dự án gồm `Makefile`, `README.md`, `.gitignore`, các header (`config.h`, `brute_force.h`, `hash_utils.h`, `worker.h`, `ui.h`), mã nguồn (`brute_force.c`, `hash_utils.c`, `worker.c`, `ui.c`, `main.c`), tài nguyên Windows Visual Styles (`app.manifest`, `app.rc`) và tệp kiểm thử `tests/test_core.c`. Hỗ trợ cả cờ `USE_OPENSSL=1` lẫn fallback MD5/SHA1 thuần C để chạy thử ngay.
- **Phần đã sử dụng** — Toàn bộ khung mã nguồn, cấu trúc build và giao diện 4 khu vực (Input Configuration, OpenMP Configuration, Execution & Result, Performance Benchmark).
- **Chỉnh sửa của nhóm** — Tuấn Anh chốt phương án dùng Win32 API thuần và cơ chế fallback hash ban đầu để chạy thử ngay trước khi Quang Anh tích hợp OpenSSL ở các commit sau.
- **Kiểm chứng** — Biên dịch sạch 0 cảnh báo với `-Wall -Wextra -O2 -fopenmp` ra `build/bruteforce_app.exe`. Chạy `mingw32-make test` (mật khẩu `"zzza"`, 4 luồng) đạt toàn bộ kiểm thử MD5/SHA1, Index Mapping (`index=19 -> "cab"`) và 4 chế độ OpenMP (`Sequential: 0.0570s`, `Static: 0.0170s`, `Dynamic: 0.0140s`, `Guided: 0.0160s`).
- **Commit/issue liên quan** — `4ddc4fc` — Add initial OpenMP password brute force app framework to tanh branch (merge vào `main` qua PR #1 `31594e1`).

### 3. Tìm nguyên nhân và sửa lỗi crash khi nhấn Start

- **Thời gian** — 19/11/2026.
- **Người sử dụng** — Nguyễn Tuấn Anh (`11hnatgn`).
- **Công cụ/mô hình** — Antigravity, GDB, GCC MinGW-w64 12.1.0, GNU Make và Win32 API.
- **Mục đích** — Xác định nguyên nhân ứng dụng bị văng ngay khi nhấn nút Start và khắc phục triệt để lỗi runtime.
- **Prompt hoặc tóm tắt prompt** — “tại sao ấn chạy xong app bị crash luôn vậy, chỉ ra lỗi và hướng sửa cho tôi”.
- **Kết quả** — Xác định nguyên nhân gây lỗi `0xC0000374` (`STATUS_HEAP_CORRUPTION`) gồm: lỗi `GCC PR105836` trong `libgomp` của GCC 12.1.0 MinGW-w64 (cấp phát bằng `_aligned_malloc()` nhưng giải phóng bằng `free()`) và xung đột DLL trên `PATH` kéo nhầm `libwinpthread-1.dll` cũ từ thư mục Anaconda. Tạo `src/gomp_mingw_fix.c` bọc cặp `gomp_aligned_alloc`/`gomp_aligned_free` thống nhất dùng `malloc()`/`free()`, đồng thời cập nhật `Makefile` liên kết tĩnh `libgomp` và `libwinpthread` với cờ `--wrap`.
- **Phần đã sử dụng** — Tệp `src/gomp_mingw_fix.c` và cấu hình linker tĩnh trong `Makefile` cho bản build trên MinGW GCC 12.1.0 (sau này Quang Anh kiểm tra và gỡ bỏ trên GCC 16.2.0 UCRT ở commit `a8a751b`).
- **Chỉnh sửa của nhóm** — Tuấn Anh chạy thử trực tiếp ứng dụng GUI, phát hiện lỗi crash thực tế và báo lại để gỡ lỗi.
- **Kiểm chứng** — Chạy trực tiếp `build/bruteforce_app.exe`, bấm Start 2 lần liên tiếp ở chế độ `Run All Modes (Benchmark)` đều trả về `Found!` (`abc`) và thoát sạch (`ExitCode = 0`). Chạy thêm 6 lượt worker liên tiếp thay đổi số luồng (`4 → 1 → 8 → 2 → 6 → 4`), toàn bộ đều đạt và không crash.
- **Commit/issue liên quan** — `4ddc4fc` (merge qua PR #1 `31594e1`).

### 4. Gỡ dòng chú thích công thức tính trên giao diện Benchmark

- **Thời gian** — 19/11/2026.
- **Người sử dụng** — Nguyễn Tuấn Anh (`11hnatgn`).
- **Công cụ/mô hình** — Antigravity, GCC MinGW-w64 12.1.0, GNU Make và Win32 API.
- **Mục đích** — Làm gọn khu vực hiển thị bảng Performance Benchmark bằng cách bỏ dòng chú thích công thức Speedup và Efficiency.
- **Prompt hoặc tóm tắt prompt** — “ok bây giờ ở giao diện thì xoá mấy cái chú thích công thức tính đi nhé, phần này không cần đâu”.
- **Kết quả** — Xóa dòng chú thích công thức trong khu vực Performance Benchmark ở `src/ui.c`, cân chỉnh lại kích thước bảng cho gọn khung và biên dịch lại tệp thực thi.
- **Phần đã sử dụng** — Phần cập nhật bố cục bảng Benchmark trong `src/ui.c`.
- **Chỉnh sửa của nhóm** — Tuấn Anh trực tiếp kiểm tra giao diện và quyết định lược bỏ thành phần hiển thị không cần thiết.
- **Kiểm chứng** — Biên dịch lại `build/bruteforce_app.exe` thành công và kiểm tra trực tiếp trên cửa sổ ứng dụng.
- **Commit/issue liên quan** — `4ddc4fc` (merge qua PR #1 `31594e1`).

### 5. Bổ sung chế độ Auto Threads và đồ thị trực quan hóa hiệu năng

- **Thời gian** — 19/11/2026.
- **Người sử dụng** — Nguyễn Tuấn Anh (`11hnatgn`).
- **Công cụ/mô hình** — Antigravity, GCC MinGW-w64 12.1.0, GNU Make, OpenMP và Win32 GDI.
- **Mục đích** — Cho phép ứng dụng tự động chọn số luồng tối ưu hoặc chỉnh thủ công, đồng thời bổ sung biểu đồ đường trực quan hóa hiệu năng của 4 phương pháp.
- **Prompt hoặc tóm tắt prompt** — Yêu cầu bổ sung chế độ `Auto` cho `Number of Threads` (có thể để tự động hoặc tự kéo thủ công) và vẽ đồ thị đường tốc độ tăng trưởng của 4 phương pháp để trực quan hóa.
- **Kết quả** — Thêm checkbox `Auto` trong `src/ui.c` và hàm `brute_recommend_threads()` trong `src/brute_force.c` (đọc số nhân vật lý qua `GetLogicalProcessorInformationEx` kết hợp tổng không gian tìm kiếm). Xây dựng module biểu đồ Win32 GDI double-buffered trong `include/chart.h` và `src/chart.c` kèm lấy mẫu thời gian thực trong `src/brute_force.c`, hỗ trợ 2 chế độ: `Growth Curve (Attempts / Time)` và `Speedup & Efficiency Trend`.
- **Phần đã sử dụng** — Toàn bộ tính năng `Auto Threads`, module `chart.h`/`chart.c`, cơ chế lấy mẫu dữ liệu đồ thị và cập nhật giao diện trong `src/ui.c`.
- **Chỉnh sửa của nhóm** — Tuấn Anh đề xuất cả hai tính năng mở rộng cho ứng dụng. Ở các bước sau, Quang Anh tiếp tục điều chỉnh ngưỡng hàm `brute_recommend_threads()` và bố cục vùng biểu đồ.
- **Kiểm chứng** — Biên dịch lại `build/bruteforce_app.exe` đạt 0 cảnh báo và kiểm thử thực tế hai chế độ `Auto`/thủ công (trên máy 10 nhân vật lý / 16 luồng logic) cùng khả năng vẽ đồ thị với hash mẫu 4 ký tự (`zzza`).
- **Commit/issue liên quan** — `4ddc4fc` (merge qua PR #1 `31594e1`).

### 6. Liên kết Git cục bộ với GitHub và đẩy mã nguồn lên nhánh `tanh`

- **Thời gian** — 21/11/2026.
- **Người sử dụng** — Nguyễn Tuấn Anh (`11hnatgn`).
- **Công cụ/mô hình** — Antigravity, Git và GitHub.
- **Mục đích** — Khởi tạo Git cho thư mục mã nguồn cục bộ, đồng bộ với repository chung của nhóm và đẩy toàn bộ mã nguồn lên duy nhất nhánh `tanh` mà không ảnh hưởng nhánh `main`.
- **Prompt hoặc tóm tắt prompt** — Yêu cầu thực hiện lần lượt các bước `git init`, thêm remote `origin` tới `https://github.com/qanhta2710/parallel-programming.git`, `git fetch`, đồng bộ nhánh `tanh`, rà soát `.gitignore`, commit và push duy nhất lên nhánh `tanh`.
- **Kết quả** — Khởi tạo nhánh `tanh`, gắn remote `origin`, đồng bộ gốc nhánh với `origin/tanh` (`fb9866a`), gộp `.gitignore` chuẩn C bỏ qua tệp build/thực thi/IDE cache trong khi giữ nguyên `README.md` và mã nguồn cục bộ. Stage, commit 19 tệp vào commit `4ddc4fc` và push thành công lên `origin/tanh`.
- **Phần đã sử dụng** — Cấu hình Git, tệp `.gitignore` đã gộp và toàn bộ 19 tệp mã nguồn/cấu hình được đẩy lên nhánh `tanh`.
- **Chỉnh sửa của nhóm** — Tuấn Anh đặt quy trình thao tác cụ thể và yêu cầu bảo toàn nhánh `main` cũng như toàn bộ tệp cục bộ; sau đó tạo PR #1 để merge vào `main`.
- **Kiểm chứng** — Kiểm tra trạng thái nhánh trên GitHub xác nhận `refs/heads/main` giữ nguyên ở `fb9866a`, `refs/heads/tanh` ở `4ddc4fc`, và `git status` cục bộ sạch.
- **Commit/issue liên quan** — `4ddc4fc` — Add initial OpenMP password brute force app framework to tanh branch; merge qua PR #1 (`31594e1`).

### 7. Giải thích lỗi `libgomp` và chi tiết thuật toán brute force song song

- **Thời gian** — 22/11/2026.
- **Người sử dụng** — Nguyễn Tuấn Anh (`11hnatgn`).
- **Công cụ/mô hình** — Antigravity.
- **Mục đích** — Làm rõ nguyên nhân sinh ra `src/gomp_mingw_fix.c` để giải đáp thắc mắc của thành viên cùng nhóm, đồng thời hệ thống lại chi tiết thuật toán để hiểu sâu và phục vụ trình bày.
- **Prompt hoặc tóm tắt prompt** — Hỏi 3 nội dung kèm ảnh trao đổi với bạn cùng nhóm: lúc compile có bị lỗi không; mục đích sinh ra tệp `gomp_mingw_fix.c` có phải do lỗi GCC không; và giải thích chi tiết thuật toán trong mã nguồn.
- **Kết quả** — Làm rõ mã nguồn biên dịch không lỗi mà gặp lỗi runtime `0xC0000374` do bug `GCC PR105836` của `libgomp` trên GCC 12.1.0 MinGW-w64, giải thích cơ chế `--wrap` của `gomp_mingw_fix.c`, và trình bày chi tiết 5 phần cốt lõi của thuật toán (tiền xử lý hash sang byte, kỹ thuật Index Mapping, cấu trúc 2 vòng lặp, 4 chế độ OpenMP cùng công thức Benchmark, và 3 tối ưu: dừng sớm bằng atomic, gom `local_attempts` theo khối `4096`, chạy worker thread kết hợp lấy mẫu đồ thị trên luồng `0`).
- **Phần đã sử dụng** — Nội dung giải thích dùng để trao đổi kỹ thuật với Quang Anh về tệp `gomp_mingw_fix.c` và chuẩn bị phần trình bày đồ án.
- **Chỉnh sửa của nhóm** — Tuấn Anh chủ động đối chiếu thắc mắc từ thành viên nhóm với mã nguồn đã viết để thống nhất hiểu biết chung trước khi Quang Anh rà soát và chỉnh sửa phần lõi.
- **Kiểm chứng** — Đối chiếu trực tiếp các giải thích với mã nguồn thực tế trong `src/gomp_mingw_fix.c`, `Makefile`, `src/brute_force.c`, `src/hash_utils.c` và `src/worker.c`.
- **Commit/issue liên quan** — Trao đổi trong chat trên mã nguồn của commit `4ddc4fc`.

### Tạ Quang Anh - 20237296

### 1. Tích hợp OpenSSL vào build và bỏ phần hash tự cài đặt

- **Thời gian** — 23/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, PowerShell, GNU Make, GCC MinGW-w64 và `objdump`.
- **Mục đích** — Build bằng OpenSSL x64 đi kèm dự án và dùng API thư viện để tính MD5, SHA1.
- **Prompt hoặc tóm tắt prompt** — “Sửa makefile để tự động build với OpenSSL được tích hợp ngay trong project dự án (libs\openssl)”. Sau đó yêu cầu bỏ phần tự hash và chỉ dùng hàm có sẵn của OpenSSL.
- **Kết quả** — Makefile liên kết `libcrypto.dll.a` và tự sao chép `libcrypto-4-x64.dll` cạnh file chạy. Bản tĩnh thử nghiệm gặp lỗi liên kết do khác biệt giữa hai runtime C. Phần hash thuần C và tùy chọn `USE_OPENSSL` được gỡ ở lượt sau.
- **Phần đã sử dụng** — Build với thư viện trong `libs/openssl`, điều chỉnh `.gitignore` cho hai tệp nhị phân cần thiết và gọi trực tiếp `MD5()` hoặc `SHA1()` trong `hash_compute()`.
- **Chỉnh sửa của nhóm** — Quang Anh cung cấp gói OpenSSL trong workspace và yêu cầu chuyển từ cấu hình có phương án dự phòng sang chỉ dùng OpenSSL.
- **Kiểm chứng** — Build bằng `mingw32-make -j4`, dùng `objdump -p` kiểm tra file chạy import DLL, so sánh checksum của DLL đã chép và chạy bộ kiểm thử lõi lấy từ bản lưu trong Git. Các test MD5, SHA1, ánh xạ chỉ số và bốn chế độ chạy đều đạt trong lượt kiểm tra.
- **Commit/issue liên quan** — `a8a751b` — Using hashing function from OpenSSL Library and remove workaround fix.

### 2. Rà workaround MinGW và giải thích mã hash

- **Thời gian** — 23/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, GCC MinGW-w64 16.2.0 x64 UCRT, `nm`, `objdump` và tài liệu Microsoft.
- **Mục đích** — Xác định workaround `gomp_mingw_fix.c` còn cần trên toolchain của dự án hay không và hiểu các hàm trong `hash_utils.c`.
- **Prompt hoặc tóm tắt prompt** — Kiểm tra lỗi mà workaround xử lý. Nếu build hiện tại chạy ổn, xóa tệp và các tham chiếu đến hàm. Giải thích các hàm hash và xác định UI chọn MD5 hay SHA1 bằng cách nào.
- **Kết quả** — Build và chạy OpenMP thành công khi bỏ wrapper. Phần giải thích xác định thuật toán lấy từ nút chọn trên UI, còn 32 hoặc 40 ký tự hex dùng để kiểm tra đầu vào theo lựa chọn đó. [Tài liệu Microsoft về giải phóng vùng nhớ căn chỉnh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-malloc?view=msvc-170)
- **Phần đã sử dụng** — Xóa `src/gomp_mingw_fix.c`, các cờ linker `--wrap=gomp_aligned_alloc/free` và tham chiếu build. Kết quả rà soát hash được dùng để hiểu luồng xử lý đầu vào.
- **Chỉnh sửa của nhóm** — Quang Anh đặt điều kiện phải kiểm chứng trên GCC đang dùng trước khi xóa workaround.
- **Kiểm chứng** — Build ứng dụng, kiểm tra các symbol wrapper đã biến mất và chạy năm lượt worker Win32 qua cả bốn chế độ. Bộ test lõi từ Git cũng đạt. Kết quả về workaround áp dụng cho toolchain đã kiểm tra.
- **Commit/issue liên quan** — `a8a751b`; phần giải thích thuật toán là trao đổi trong chat.

### 3. Điều chỉnh ngưỡng Auto Threads

- **Thời gian** — 25/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, GCC MinGW-w64, OpenMP và chương trình kiểm thử C tạm.
- **Mục đích** — Giải thích cách tính không gian tìm kiếm và áp dụng ngưỡng luồng do nhóm đặt.
- **Prompt hoặc tóm tắt prompt** — Xác minh Auto Threads có dựa vào độ dài mật khẩu hay không. Đổi ngưỡng số luồng thành 1, 2, 4 và `max_threads - 2` tại các mốc 2.000, 20.000 và 100.000 ứng viên.
- **Kết quả** — `brute_recommend_threads()` tính tổng số ứng viên theo Charset và Max Length. Với số ứng viên từ 100.000 trở lên, hàm lấy giá trị từ `omp_get_max_threads()` trừ 2. Số luồng trả về nằm trong khoảng từ 1 đến giới hạn OpenMP.
- **Phần đã sử dụng** — Các ngưỡng mới trong `src/brute_force.c` và phần mô tả hàm trong header.
- **Chỉnh sửa của nhóm** — Quang Anh chọn các ngưỡng. Bản đã commit dùng biến `logical` cho giá trị trả về từ `omp_get_max_threads()`.
- **Kiểm chứng** — Build thành công. Chương trình kiểm thử gọi hàm tại các giá trị ngay dưới và đúng ngưỡng, với giới hạn OpenMP từ 1 đến 3 luồng và với không gian tìm kiếm gây tràn số.
- **Commit/issue liên quan** — `f714743` — remove UI elements and change auto threads.

### 4. Bỏ dòng Hash Backend trên giao diện

- **Thời gian** — 25/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, GCC MinGW-w64, `rg` và `strings`.
- **Mục đích** — Gỡ thông tin tên thư viện hash khỏi vùng kết quả.
- **Prompt hoặc tóm tắt prompt** — “Loại bỏ cái hiển thị Hash Backend”.
- **Kết quả** — Xóa dòng khỏi bảng điều khiển, gỡ nhánh lấy tên backend và tính số dòng từ kích thước mảng.
- **Phần đã sử dụng** — Bố cục năm dòng trong vùng kết quả ở `src/ui.c`.
- **Chỉnh sửa của nhóm** — Trong workspace lúc bắt đầu lượt này, `IDC_VAL_HASH_BACKEND` và `hash_backend_name()` đã được gỡ. Codex xử lý các tham chiếu còn lại.
- **Kiểm chứng** — `mingw32-make -j4` thành công. Dùng `rg` kiểm tra tham chiếu trong mã và `strings` xác nhận file chạy đã bỏ nhãn `Hash Backend` đồng thời vẫn chứa `Current Length`.
- **Commit/issue liên quan** — `f714743`.

### 5. Đối chiếu chế độ Static với thiết kế

- **Thời gian** — 25–27/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, GCC/OpenMP, chương trình kiểm thử tạm và đặc tả OpenMP.
- **Mục đích** — Kiểm tra thứ tự duyệt độ dài, cách chia chỉ số và việc dừng khi tìm thấy hoặc khi người dùng bấm Stop.
- **Prompt hoặc tóm tắt prompt** — Kiểm tra vòng ngoài chạy tuần tự theo độ dài, vòng `idx` chạy song song, phần dư dồn vào luồng cuối và các luồng đồng bộ khi dừng.
- **Kết quả** — Vòng độ dài chạy tuần tự và `schedule(static)` chia `idx` giữa các luồng. Với 456.976 ứng viên và 12 luồng, GCC cấp 38.082 lượt cho mỗi luồng trong bốn luồng đầu và 38.081 lượt cho mỗi luồng trong tám luồng còn lại. Cách chia phần dư khác thiết kế dồn vào luồng cuối. [Đặc tả OpenMP về lịch chia vòng lặp](https://www.openmp.org/spec-html/5.1/openmpsu48.html)
- **Phần đã sử dụng** — Kết quả đối chiếu lịch Static và phát hiện về cờ dừng làm đầu vào cho lượt sửa đồng bộ.
- **Chỉnh sửa của nhóm** — Quang Anh cung cấp quy tắc chia phần dư để đối chiếu. Commit sau giữ `schedule(static)` và thay đổi phần đồng bộ.
- **Kiểm chứng** — Ghi số ứng viên mỗi luồng xử lý. Dùng hàm hash giả lập để tái hiện trường hợp tìm thấy và Stop ở `L = 4`, rồi xác nhận cả hai trường hợp dừng trước `L = 5`.
- **Commit/issue liên quan** — Lượt rà soát trong chat. Thay đổi đồng bộ tiếp theo nằm trong `2327a40`.

### 6. Sửa truy cập đồng thời giữa UI, worker và OpenMP

- **Thời gian** — 25–27/11/2026. Commit ghi ngày 27/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, GCC MinGW-w64, OpenMP, Win32 và đặc tả OpenMP về atomic.
- **Mục đích** — Sửa các đường đọc ghi dùng chung có nguy cơ data race.
- **Prompt hoặc tóm tắt prompt** — “Kiểm tra khả năng xuất hiện lỗi data race và sửa”.
- **Kết quả** — Cờ tìm thấy, cờ Stop và dữ liệu tiến độ chuyển sang C11 atomic. Vùng `critical` bảo vệ việc ghi kết quả. Luồng UI quản lý trạng thái chạy và handle của worker cho tới khi dọn xong lượt chạy. [Đặc tả OpenMP về atomic](https://www.openmp.org/spec-html/5.1/openmpsu105.html)
- **Phần đã sử dụng** — Thay đổi trong `include/config.h`, `include/worker.h`, `src/brute_force.c`, `src/worker.c` và `src/ui.c`.
- **Chỉnh sửa của nhóm** — Quang Anh yêu cầu sửa đồng bộ sau khi xem kết quả rà Static. Chỉnh sửa thủ công riêng cho các thao tác atomic chưa được ghi trong chat.
- **Kiểm chứng** — Build thành công. Kiểm thử tạm đạt 20 lượt chạy bình thường, 20 lượt Stop giữa chừng, 4 lượt nhiều luồng cùng báo khớp và kiểm tra khởi động lại worker. Toolchain MinGW được dùng thiếu runtime ThreadSanitizer.
- **Commit/issue liên quan** — `2327a40` — Fix potential race condition.

### 7. Kiểm tra tham số và hành vi của Dynamic, Guided

- **Thời gian** — 27/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, GCC/OpenMP, chương trình đo phân chia công việc tạm và đặc tả OpenMP.
- **Mục đích** — Xác minh `threads` và `chunk` thực sự được dùng, đồng thời phân biệt kích thước chunk cố định của Dynamic với chặn dưới của Guided.
- **Prompt hoặc tóm tắt prompt** — Vì sao IDE báo `threads` và `chunk` chưa được dùng? Dynamic có cấp chunk mới sau khi luồng làm xong chunk cũ không? Guided có giảm kích thước chunk dần đến chặn dưới không?
- **Kết quả** — GCC nhận hai biến qua chỉ thị OpenMP khi có `-fopenmp`. Dynamic cấp chunk theo `Chunk Size`, riêng phần cuối có thể ngắn hơn. Guided giảm kích thước theo phần việc chưa được cấp, với chặn dưới là `Chunk Size` trừ chunk cuối. [Đặc tả OpenMP về Dynamic và Guided](https://www.openmp.org/spec-html/5.1/openmpsu48.html)
- **Phần đã sử dụng** — Kết quả đối chiếu hành vi của hai chế độ và cách giải thích cảnh báo IDE.
- **Chỉnh sửa của nhóm** — Quang Anh cung cấp hành vi kỳ vọng. Lượt này tập trung kiểm tra các lịch chia đã có.
- **Kiểm chứng** — So sánh GCC có và thiếu `-fopenmp`. Với 456.976 ứng viên, Dynamic có 457 chunk khi nhập 1.000 và 676 chunk bằng nhau khi nhập 676. Guided với 4 luồng và chặn dưới 1.000 cấp 21 chunk, bắt đầu bằng 114.244, 85.683, 64.263 và kết thúc bằng ba chunk 1.000 cùng một chunk 433. Các số liệu là kết quả quan sát trên GCC trong lần kiểm tra.
- **Commit/issue liên quan** — Rà soát trong chat trên mã sau `2327a40`.

### 8. Rà lại các tình huống phụ thuộc thứ tự sự kiện

- **Thời gian** — 27/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, GCC/OpenMP và chương trình kiểm thử Win32 tạm.
- **Mục đích** — Kiểm tra rủi ro còn lại sau khi đổi các biến chia sẻ sang atomic.
- **Prompt hoặc tóm tắt prompt** — “kiểm tra xem còn nguy cơ race condition không”.
- **Kết quả** — Rà mã Guided chưa phát hiện data race mới trong vòng lặp. Đã tái hiện timer ghi đè `Stopping...` thành `Running (Guided)...` và một phép hash đang chạy có thể trả kết quả `Found` sau khi người dùng bấm Stop. Rà mã cũng cho thấy UI có thể đọc lẫn trường tiến độ của hai mode Benchmark trong một lần cập nhật.
- **Phần đã sử dụng** — Ghi nhận các hành vi biên và phân biệt lỗi thứ tự sự kiện với data race khi truy cập bộ nhớ.
- **Chỉnh sửa của nhóm** — Trạng thái trong nhật ký này là phát hiện qua rà soát. Hội thoại chưa ghi nhận bản sửa cho các tình huống UI đó.
- **Kiểm chứng** — Dùng hash giả lập để giữ một lượt Guided đang chạy, gửi Stop, kích hoạt timer rồi cho lượt hash hoàn thành. Đối chiếu điều kiện ưu tiên `Found` và từng thao tác đọc atomic của UI.
- **Commit/issue liên quan** — Rà soát sau `2327a40`. Chưa xác nhận commit hoặc issue riêng.

### 9. Phóng to cửa sổ và đưa biểu đồ xuống một vùng rộng

- **Thời gian** — 27/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, GCC MinGW-w64 và chương trình kiểm thử hình học cửa sổ Win32.
- **Mục đích** — Cho phép phóng to, khôi phục và kéo giãn cửa sổ. Đặt biểu đồ bên dưới cả hai cột.
- **Prompt hoặc tóm tắt prompt** — “Chỉnh UI thêm chức năng phóng to và đưa cái biểu đồ xuống hẳn dưới thành một vùng riêng rộng”.
- **Kết quả** — Cửa sổ có chức năng đổi kích thước chuẩn Win32. Bố cục thu gọn các điều khiển phía trên và cho vùng biểu đồ giãn theo kích thước cửa sổ.
- **Phần đã sử dụng** — Bố cục điều khiển mới, xử lý `WM_SIZE` và giới hạn kích thước tối thiểu.
- **Chỉnh sửa của nhóm** — Quang Anh yêu cầu dành vùng toàn chiều ngang cho biểu đồ và phản hồi bằng ảnh sau khi sử dụng giao diện.
- **Kiểm chứng** — Build thành công. Kiểm tra vị trí và kích thước control ở 850 × 600, 960 × 720, 1280 × 840 và khi phóng to. Phép kiểm tra ban đầu đo hình học, nên chưa phát hiện lỗi nền trong ảnh người dùng gửi sau đó.
- **Commit/issue liên quan** — `4a526bc` — Change UI. Commit này ghi cả bố cục và sửa lỗi vẽ ở mục kế tiếp.

### 10. Sửa sọc xám trắng khi thay đổi kích thước

- **Thời gian** — 27/11/2026.
- **Người sử dụng** — Tạ Quang Anh (`qanhta2710`).
- **Công cụ/mô hình** — OpenAI Codex, hai ảnh do người dùng cung cấp, Win32 GDI và tài liệu Microsoft Learn.
- **Mục đích** — Sửa nền không đồng nhất và vệt ở mép biểu đồ sau khi phóng to hoặc thu lại.
- **Prompt hoặc tóm tắt prompt** — “Giao diện đang bị sọc xám và sọc trắng như này”, kèm ảnh ở hai kích thước cửa sổ.
- **Kết quả** — Chuyển viền các khung sang lớp nền cửa sổ, đồng nhất màu nền nhãn và yêu cầu vẽ lại cả cửa sổ lẫn các control khi đổi kích thước. [Tài liệu Microsoft về vẽ lại cửa sổ khi đổi kích thước](https://learn.microsoft.com/en-us/windows/win32/gdi/resized-windows)
- **Phần đã sử dụng** — Các thay đổi xử lý vẽ nền và resize trong `src/ui.c`.
- **Chỉnh sửa của nhóm** — Quang Anh cung cấp ảnh phản hồi. Commit `5532ba5` sau đó rút gọn chú thích đầu `src/ui.c`.
- **Kiểm chứng** — Build thành công. Kiểm thử Win32 so sánh các điểm màu nền trong cùng khung khi mở rộng, thu về kích thước ban đầu, thu đến kích thước tối thiểu và ở trạng thái phóng to.
- **Commit/issue liên quan** — `4a526bc` và commit dọn chú thích `5532ba5`.

## Tuyên bố

Nhóm chịu trách nhiệm về tính đúng đắn, bản quyền, số liệu thực nghiệm và mọi nội dung đã nộp.
