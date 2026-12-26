# Password Brute Force App (C + OpenMP + Win32 API)

Ứng dụng brute force mật khẩu băm (MD5 / SHA-1) đa luồng sử dụng **C**, **OpenMP** và giao diện **Win32 API** trên Windows.

---

## 1. Cấu trúc thư mục

```text
parallel-programming/
├── Makefile                    # Biên dịch dự án bằng MinGW-w64 (mingw32-make)
├── README.md                   # Tài liệu cấu trúc, dependencies, build và sử dụng
├── include/
│   ├── config.h                # Struct cấu hình, kết quả, trạng thái, benchmark, trace đồ thị
│   ├── hash_utils.h            # Interface tính MD5 / SHA-1 và chuyển đổi Hex <-> Bytes
│   ├── brute_force.h           # API thuật toán Brute Force OpenMP và tự động chọn số luồng
│   ├── worker.h                # Worker thread nền (tránh treo giao diện khi chạy)
│   ├── chart.h                 # Control vẽ đồ thị Win32 GDI (Growth Curve & Speedup/Efficiency)
│   └── ui.h                    # Control IDs và entry point giao diện Win32
├── src/
│   ├── main.c                  # Điểm vào WinMain
│   ├── ui.c                    # Giao diện Win32 (5 khu vực: Input, OpenMP, Result, Benchmark, Chart)
│   ├── chart.c                 # Vẽ đồ thị đường GDI double-buffered cho 4 chế độ
│   ├── worker.c                # Điều phối chạy 1 chế độ hoặc Benchmark cả 4 chế độ
│   ├── hash_utils.c            # Tính MD5 / SHA-1 bằng OpenSSL và chuyển đổi Hex <-> Bytes
│   └── brute_force.c           # Index Mapping, 4 chế độ chạy OpenMP và Auto Threads
├── resources/
│   ├── app.manifest            # Bật Windows Visual Styles (Common Controls v6)
│   └── app.rc                  # Resource nhúng manifest
└── libs/
    └── openssl/                # Thư viện OpenSSL x64 đi kèm (include, lib, bin/libcrypto-4-x64.dll)
```

---

## 2. Dependencies

- **Hệ điều hành:** Windows (x64)
- **Trình biên dịch & công cụ build:** MinGW-w64 (x64) gồm `gcc` (hỗ trợ C11 và OpenMP `-fopenmp`), `windres` và `mingw32-make`
- **Thư viện hệ thống (tích hợp sẵn trong MinGW-w64):**
  - Win32 API: `comctl32`, `gdi32`, `user32`
  - OpenMP & Pthreads: `libgomp`, `libwinpthread` (được link tĩnh qua `Makefile`)
- **Thư viện băm mật mã:** OpenSSL (`md5.h`, `sha.h`, `libcrypto.dll.a`, `libcrypto-4-x64.dll`) — đã đi kèm sẵn trong `libs/openssl/`

---

## 3. Hướng dẫn Build

Mở terminal tại thư mục gốc của dự án và chạy:

```powershell
# Biên dịch ứng dụng
mingw32-make

# Biên dịch và chạy ứng dụng
mingw32-make run

# Xóa toàn bộ thư mục build
mingw32-make clean
```

*(Có thể chỉ định thư mục OpenSSL khác bằng `mingw32-make OPENSSL_DIR=<đường_dẫn>`.)*

---

## 4. Hướng dẫn Sử dụng

Sau khi khởi chạy `build/bruteforce_app.exe`, thao tác theo các khu vực trên giao diện:

1. **Input Configuration (Cấu hình đầu vào):**
   - Chọn thuật toán băm: **MD5 (32 hex)** hoặc **SHA1 (40 hex)**.
   - Nhập tập ký tự **Charset** (mặc định `a-z`).
   - Nhập chuỗi **Target Hash (Hex)** cần dò.
   - Kéo thanh trượt **Maximum Password Length** (`1` – `12` ký tự).
2. **OpenMP Configuration (Cấu hình thực thi song song):**
   - Chọn chế độ chạy: **Sequential**, **Static**, **Dynamic**, **Guided**, hoặc **Run All Modes (Benchmark)** để chạy tuần tự cả 4 chế độ và so sánh.
   - Chọn số luồng (**Auto** để ứng dụng tự đề xuất theo CPU & không gian tìm kiếm, hoặc bỏ tích để chỉnh thủ công).
   - Nhập **Chunk Size** (mặc định `1000`, áp dụng cho `Dynamic` và `Guided`).
   - Nhấn **Start** để bắt đầu, **Stop** để dừng sớm, hoặc **Reset** để đặt lại cấu hình và kết quả.
3. **Execution and Result:** Theo dõi trạng thái, mật khẩu tìm được, số lần thử (`Attempts`), thời gian chạy (`Elapsed Time`) và độ dài đang duyệt (`Current Length`).
4. **Performance Benchmark & Performance Chart:** Xem bảng so sánh `Time (s)`, `Speedup`, `Efficiency` giữa các chế độ và chuyển đổi giữa 2 biểu đồ **Growth Curve (Attempts / Time)** và **Speedup and Efficiency Trend**.
