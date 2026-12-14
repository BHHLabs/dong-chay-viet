# Dòng Chảy Việt

Xin chào! Dòng Chảy Việt là dự án ngôn ngữ lập trình cộng đồng, lấy tiếng Việt làm cú pháp chính. Bản Native thử nghiệm này chạy ngoại tuyến, không yêu cầu tài khoản, API hay máy chủ. Lõi bắt nguồn từ BHH Lang Native do BHHLabs phát triển.

- Tệp mã nguồn UTF-8 mới: `.dcy`. Native CLI vẫn mở và chạy tệp `.bhh` cũ.
- Phạm vi kho này: Native Core C++17, thư viện chuẩn tối thiểu, hai ví dụ và kiểm thử nhanh.
- Tiếng Anh theo từng tệp và Web Studio chưa được công bố trong kho này. Chưa phải bản ổn định.

## Chạy thử trên Linux

Cần trình biên dịch C++17 và Python 3.11 (bảng Unicode 14) khi **build**. Không cần Python để chạy tệp thực thi sau khi build.

```sh
sh build.sh
./build/dongchay run examples/xin_chao.dcy
./build/dongchay run examples/hoa_don.dcy
python3.11 tests/smoke.py
```

Dòng cuối của ví dụ hóa đơn là `85`. Windows và Termux chưa được xác minh cho bản công khai này. Không mở lõi thử nghiệm này ra Internet để nhận và chạy mã không tin cậy.

## Tham gia

Bắt đầu bằng cách chạy ví dụ. Khi báo lỗi, cho biết hệ điều hành, phiên bản compiler, đoạn mã tối thiểu, kết quả mong đợi và kết quả thực tế. Không đưa dữ liệu cá nhân vào ví dụ. Có thể gửi bản vá nhỏ cho ví dụ, tài liệu hoặc ca kiểm thử.

Giấy phép: [MIT](LICENSE).
