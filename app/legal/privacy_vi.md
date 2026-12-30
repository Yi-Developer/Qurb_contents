# Chính sách quyền riêng tư

Cập nhật lần cuối: ngày 30 tháng 12 năm 2026

Chính sách này giải thích ứng dụng Qurb xử lý những dữ liệu nào, để làm gì và bạn có thể kiểm soát việc đó ra sao. Tôi tự mình phát triển và duy trì ứng dụng, vì vậy “tôi” trong văn bản này là nhà phát triển.

## Khi không có tài khoản

Ứng dụng hoạt động mà không cần đăng ký. Dấu trang, tiến độ đọc, mục yêu thích, thành phố đã chọn, cài đặt và các tệp đã tải chỉ được lưu trên điện thoại của bạn. Tôi không nhận được chúng.

## Đăng nhập bằng Google

Nếu bạn đăng nhập bằng Google, tôi nhận được tên, địa chỉ email, ảnh hồ sơ và mã tài khoản của bạn thông qua [Firebase Authentication](https://firebase.google.com/support/privacy) (Google). Tôi dùng chúng để hiển thị hồ sơ của bạn và đồng bộ dữ liệu giữa các thiết bị.

## Đồng bộ

Nếu bạn đăng nhập, dấu trang, dua và adhkar yêu thích, người xướng đọc và surah yêu thích, tiến độ đọc và cài đặt, gồm cả thành phố chọn từ danh sách, được lưu trong Firebase, dịch vụ đám mây của Google. Vị trí điện thoại, âm thanh micrô và tệp adhan của riêng bạn không được gửi đến đó. Khi đăng xuất, dấu trang và tiến độ được lưu lên đám mây rồi xóa khỏi điện thoại.

## Vị trí

Quyền này chỉ cần để xác định thành phố của bạn cho giờ lễ nguyện và hướng Kaaba. Ứng dụng chỉ xin vị trí gần đúng và chỉ khi đang mở. Việc tính toán diễn ra trên điện thoại; tôi không nhận được vị trí của bạn. Tên thành phố do dịch vụ mã hóa địa lý của điện thoại cung cấp, thường là của Google. Bạn có thể từ chối và chọn thành phố từ danh sách.

## Micrô và chế độ Đọc thuộc

Trong chế độ “Đọc thuộc lòng”, ứng dụng nghe bạn đọc thuộc lòng một chương và đối chiếu với văn bản. Việc này cần micrô: ứng dụng xin quyền khi bạn bật chế độ lần đầu, và micrô chỉ hoạt động trong lúc kiểm tra. Giọng nói của bạn không được lưu và không được gửi cho tôi.

- Nếu bạn đã tải mô hình nhận dạng (nút trong chế độ “Đọc thuộc lòng”, khoảng 60 MB), việc đọc được nhận dạng ngay trên điện thoại của bạn, không cần internet. Mô hình là whisper-base-ar-quran của Tarteel AI (giấy phép Apache-2.0); mô hình được tải từ [Hugging Face](https://huggingface.co/privacy).
- Khi chưa tải mô hình, ứng dụng dùng bộ nhận dạng giọng nói có sẵn của điện thoại (Google trên Android, Apple trên iPhone). Bộ nhận dạng này có thể gửi âm thanh đến máy chủ của công ty mình theo quy định của công ty đó: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Thông báo

Adhan, iqamah và lời nhắc được tạo ngay trên điện thoại. Cần quyền báo thức chính xác để chúng đến đúng giờ.

## Văn bản và âm thanh được tải về

- Văn bản giao diện, Kinh Qur'an tiếng Ả Rập và các bản dịch, dua, adhkar, 99 tên, tin tức, giọng adhan và tài liệu này được tải từ [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) và [jsDelivr](https://www.jsdelivr.com/terms/privacy-policy-jsdelivr-net).
- Âm thanh các câu kinh được tải từ [everyayah.com](https://everyayah.com); âm thanh các chương và danh sách người đọc lấy từ [mp3quran.net](https://mp3quran.net).
- Mô hình nhận dạng cho chế độ “Đọc thuộc lòng” lấy từ [Hugging Face](https://huggingface.co/privacy), chỉ khi bạn tải nó.

Các dịch vụ này nhìn thấy địa chỉ IP của bạn, giống như mọi trang web bạn mở. Tôi không chia sẻ với họ bất kỳ thông tin nào khác về bạn.

## Những điều tôi không làm

- Tôi không hiển thị quảng cáo và không dùng mã định danh quảng cáo.
- Tôi không bán dữ liệu của bạn và không chia sẻ dữ liệu để tiếp thị.

## Lưu giữ và xóa

Dữ liệu trên đám mây được giữ khi bạn còn tài khoản. Bạn có thể xóa tài khoản cùng dữ liệu này trong hồ sơ. Dữ liệu trên điện thoại bị xóa cùng ứng dụng. Bạn có thể thu hồi quyền trong cài đặt điện thoại.

## Thay đổi

Nếu chính sách này thay đổi, phiên bản mới sẽ xuất hiện trong ứng dụng và ngày ở đầu trang sẽ được cập nhật.

## Liên hệ

Câu hỏi về dữ liệu của bạn: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Xem thêm [Điều khoản sử dụng](terms).
