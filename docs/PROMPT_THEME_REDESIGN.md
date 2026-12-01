# Prompt thiết kế lại màu sắc và giao diện ClubHub

Bạn là một nhà phát triển frontend cấp cao kiêm UI designer. Hãy rà soát toàn bộ giao diện hiện có của ClubHub (React + Vite, CSS thuần) trước khi sửa. Mục tiêu là làm hệ thống màu nền tự nhiên, dễ đọc và chuyên nghiệp hơn, giảm cảm giác giao diện sinh tự động, đồng thời cho người dùng tự chọn chế độ sáng/tối và màu nhấn.

## Nhận định ban đầu

- Giao diện đang dùng nền navy đậm, tím neon và xanh mint cùng lúc; nền có quầng sáng radial, nhiều gradient, bóng phát sáng và các chi tiết bay nổi.
- Màu nền, màu chữ và màu nhấn đang được khai báo trực tiếp ở nhiều selector trong `client/src/styles.css`, khiến trang khó đổi giao diện đồng bộ.
- Thanh điều hướng nằm trong `client/src/App.jsx`; trang chủ ở `client/src/pages/Home.jsx`. Dự án đã có các component thẻ, biểu mẫu, dashboard và trạng thái nghiệp vụ cần giữ nguyên.

## Yêu cầu thiết kế

1. Chọn nền sáng trung tính làm mặc định: nền trang xám ngà rất nhạt, bề mặt trắng, chữ than đậm và màu chữ phụ xám dễ đọc. Chỉ dùng một màu nhấn trầm làm màu chủ đạo (xanh lá rừng/xanh slate), không dùng tím neon, xanh điện, quầng sáng hay gradient lớn làm nền trang.
2. Bổ sung chế độ tối có bảng màu riêng, đủ tương phản. Người dùng có thể đổi sáng/tối ngay trong thanh điều hướng.
3. Thêm bảng “Giao diện” cho phép chọn một vài màu nhấn trầm đã định sẵn hoặc nhập màu tùy chỉnh bằng color picker. Màu nhấn phải được áp dụng nhất quán cho nút chính, liên kết, focus, tab đang chọn và điểm nhấn biểu tượng; nội dung trạng thái thành công/cảnh báo/lỗi vẫn giữ màu ngữ nghĩa riêng.
4. Lưu chế độ và màu đã chọn ở localStorage, khôi phục sau khi tải lại trang. Kiểm tra và giới hạn giá trị đọc từ localStorage; tự chọn màu chữ tương phản cho nút màu nhấn.
5. Tạo CSS custom properties cho nền, bề mặt, viền, chữ, màu nhấn và trạng thái; thay các mã màu cố định liên quan bằng token để cả trang chủ, danh sách, chi tiết, đăng nhập, hồ sơ và dashboard đổi màu thống nhất.
6. Giảm gradient, glow, bóng nặng, hiệu ứng chuyển động và các chi tiết trang trí “sci-fi”. Giữ bố cục và nội dung nghiệp vụ; ưu tiên bề mặt phẳng, viền nhẹ, đổ bóng tiết chế, khoảng trắng rõ và tiêu đề dễ đọc. Không thêm thư viện.
7. Giữ nguyên responsive hiện có và đảm bảo bảng chọn giao diện dùng được trên màn hình nhỏ, có nhãn truy cập, trạng thái `aria-pressed`, focus bàn phím rõ ràng và màu chữ tương phản.
8. Không thay API, luồng đăng nhập, dữ liệu, route hoặc nghiệp vụ CLB/sự kiện. Chỉ sửa lớp giao diện cần thiết. Đồng bộ màu `theme-color` của trang với chế độ đang chọn.

## Tiêu chí hoàn tất

- Nền sáng trung tính là mặc định; chế độ tối và ít nhất ba màu nhấn có sẵn cùng màu tùy chỉnh hoạt động.
- Lựa chọn được giữ qua lần tải trang tiếp theo.
- Các trang dùng chung token màu, trường nhập liệu và điều hướng vẫn đọc được ở cả hai chế độ.
- Giao diện gọn, ít hiệu ứng trang trí; trên mobile không che nội dung hoặc làm tràn thanh điều hướng.
- Thay đổi không chạm vào backend hay nghiệp vụ hiện có.
