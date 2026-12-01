# ClubHub – Nền tảng quản lý câu lạc bộ và sự kiện

ClubHub là ứng dụng web Fullstack dành cho môi trường câu lạc bộ sinh viên. Dự án bám theo đề tài **Câu lạc bộ và sự kiện** trong BTL: tạo và quản lý sự kiện, đăng ký tham gia, quản lý thành viên và điểm danh.

## Tài liệu trong dự án

- `docs/BAO_CAO_RA_SOAT.md`: lỗi bản đầu, thay đổi đã thực hiện và trạng thái kiểm thử.
- `docs/GIAI_THICH_CAU_TRUC.md`: giải thích từng file, các lệnh quan trọng và luồng nghiệp vụ để ôn tập/bảo vệ.
- `docs/QUY_TRINH_THANH_LAP_CLB.md`: điều kiện, luồng phê duyệt và phân quyền thành lập CLB.
- `docs/CAU_HINH_DANG_NHAP.md`: hướng dẫn đăng nhập email/mật khẩu, Google và Facebook.
- `docs/KICH_BAN_KIEM_THU.md`: checklist kiểm thử đăng nhập, thành lập CLB, phân quyền và sự kiện.
- `docs/HUONG_DAN_GIT_NHOM.md`: hướng dẫn từng bước cho thành viên tạo nhánh, commit và gửi Pull Request.

## 1. Công nghệ

- **Frontend:** React 18, Vite, React Router, Zustand, Context API, Lucide Icons.
- **Backend:** Node.js, Express 4, REST API, middleware xác thực và xử lý lỗi.
- **Database:** MongoDB, Mongoose.
- **Bảo mật:** bcryptjs hash mật khẩu, JWT, Google Auth Library xác minh Google ID token, phân quyền quản trị viên hệ thống và vai trò trong từng CLB, Helmet, rate limit cho API xác thực.

## 2. Chức năng đã triển khai

### Khách (Guest)
- Xem trang chủ, danh sách CLB và sự kiện công khai.
- Tìm kiếm, lọc CLB/sự kiện.
- Xem chi tiết CLB, sự kiện.

### Thành viên (Member)
- Đăng ký bằng email và mật khẩu; đăng nhập bằng email/số điện thoại và mật khẩu, Google hoặc Facebook.
- Hiện/ẩn mật khẩu bằng nút con mắt; liên kết thêm Google/Facebook tại Hồ sơ cá nhân.
- Gửi yêu cầu tham gia CLB.
- Xem trạng thái yêu cầu: chờ duyệt, đã tham gia, bị từ chối.
- Rút yêu cầu hoặc rời CLB (trừ Chủ nhiệm).
- Đăng ký/hủy đăng ký sự kiện; hệ thống kiểm tra sự kiện đã bắt đầu, trùng đăng ký và sức chứa.
- Theo dõi CLB và sự kiện đã đăng ký trong **Hoạt động của tôi**.
- Cập nhật tên hiển thị trong hồ sơ.

### Chủ nhiệm / Điều phối viên CLB
- Xem danh sách thành viên và yêu cầu tham gia.
- Duyệt hoặc từ chối yêu cầu.
- Thêm thành viên bằng email hoặc số điện thoại đã đăng ký (tài khoản phải tồn tại trước). Danh sách điểm danh hỗ trợ cả tài khoản phone-only.
- Bổ nhiệm/hạ vai trò Điều phối viên (Chủ nhiệm mới được bổ nhiệm).
- Xóa thành viên khỏi CLB.
- Chuyển quyền Chủ nhiệm cho một thành viên chính thức; Chủ nhiệm cũ chuyển thành Điều phối viên.
- Tạo, sửa và xóa sự kiện của CLB.
- Xem danh sách đăng ký và cập nhật điểm danh sự kiện.

### Quản trị viên hệ thống (Admin / người sáng lập website)
- Dashboard thống kê.
- Xem, phê duyệt hoặc từ chối hồ sơ thành lập CLB; ghi chú lý do xét duyệt.
- Sau khi duyệt, hệ thống tạo CLB và tự gán người đề xuất làm Chủ nhiệm.
- Sửa/ẩn/hiện/xóa các CLB hiện có; không tạo CLB trực tiếp ngoài quy trình hồ sơ.
- CRUD sự kiện toàn nền tảng, quản lý thành viên CLB với quyền quản trị hệ thống.

## 3. Mô hình dữ liệu

| Collection | Vai trò | Quan hệ chính |
|---|---|---|
| `users` | Tài khoản, email, mật khẩu đã hash, role hệ thống | Một user có nhiều membership và registration |
| `clubs` | Thông tin CLB, người tạo, cấu hình duyệt thành viên | Liên kết với User qua `createdBy` |
| `memberships` | Hồ sơ tham gia CLB, trạng thái, vai trò trong CLB | Liên kết `club` và `user`; unique theo cặp này |
| `events` | Sự kiện, thời gian, sức chứa, CLB tổ chức | Liên kết `club`, `createdBy`; chứa đăng ký tham gia |
| `clubapplications` | Hồ sơ đề xuất thành lập CLB, đội ngũ sáng lập, kế hoạch và trạng thái xét duyệt | Liên kết `applicant`, `reviewedBy`, `createdClub` |

`memberships` được tách riêng để lưu được cả yêu cầu chờ duyệt, từ chối, thành viên chính thức và vai trò Chủ nhiệm/Điều phối viên/Thành viên. Đây là phần nghiệp vụ bổ sung quan trọng so với mô hình ban đầu chỉ lưu một mảng thành viên đơn giản trong Club.

## 4. Phân quyền

| Nghiệp vụ | Guest | Member | Chủ nhiệm/Điều phối viên | Admin |
|---|---:|---:|---:|---:|
| Xem CLB/sự kiện công khai | ✓ | ✓ | ✓ | ✓ |
| Gửi yêu cầu tham gia CLB |  | ✓ | ✓ | ✓ |
| Duyệt/từ chối thành viên |  |  | ✓ | ✓ |
| Thêm/xóa thành viên |  |  | ✓ | ✓ |
| Tạo/sửa/xóa sự kiện trong CLB |  |  | ✓ | ✓ |
| Đăng ký sự kiện |  | ✓ | ✓ | ✓ |
| Điểm danh |  |  | ✓ | ✓ |
| Gửi hồ sơ thành lập CLB |  | ✓ | ✓ | ✓ |
| Duyệt hồ sơ thành lập CLB |  |  |  | ✓ |
| Sửa/xóa CLB sau khi thành lập |  |  | Chủ nhiệm CLB của mình | ✓ |
| Dashboard hệ thống |  |  |  | ✓ |

## 5. Cài đặt trên Windows / VS Code

### Yêu cầu
- Node.js 22.12+ (khuyến nghị 22 LTS) hoặc Node.js 20.19+ và npm. Vite 8 yêu cầu một trong các phiên bản này.
- MongoDB Community Server đang chạy hoặc MongoDB Atlas URI.

### Bước 1 – Cấu hình backend
Mở Terminal thứ nhất tại thư mục `server`:

```powershell
cd server
Copy-Item .env.example .env
```

Mở `server/.env`, cấu hình `MONGODB_URI` và đặt `JWT_SECRET` là chuỗi bí mật ngẫu nhiên dài ít nhất 32 ký tự. Có thể dùng `SEED_ADMIN_EMAIL` và `SEED_ADMIN_PASSWORD` để đặt tài khoản demo.

Cài dependencies:

```powershell
npm.cmd install
```

Tạo tài khoản Admin và dữ liệu mẫu:

```powershell
npm.cmd run seed
```

Kiểm tra cú pháp JavaScript backend (không cần kết nối MongoDB):

```powershell
npm.cmd run check
```

Chạy backend:

```powershell
npm.cmd run dev
```

Kiểm tra API bằng trình duyệt: `http://localhost:5000/api/health`.

### Bước 2 – Cấu hình frontend
Mở Terminal thứ hai tại thư mục gốc dự án:

```powershell
cd client
Copy-Item .env.example .env
npm.cmd install
npm.cmd run dev
```

Mở địa chỉ Vite hiển thị trong Terminal (mặc định `http://localhost:5173`).

> Trên Windows PowerShell, dùng `npm.cmd` thay cho `npm` nếu gặp lỗi `npm.ps1 cannot be loaded because running scripts is disabled`. Đây là cách chạy trực tiếp npm.cmd mà không cần thay đổi Execution Policy của Windows.

### Tài khoản Admin mặc định khi tạo mới bằng file `.env.example`
- Email: `admin@clubhub.local`
- Mật khẩu: `ChangeThisStrongPassword123!`

Thông tin mặc định chỉ áp dụng lần đầu tạo Admin. Nếu Admin đã tồn tại, seed giữ nguyên mật khẩu cũ và không thể khôi phục mật khẩu hiện tại. Nếu email đó đang thuộc tài khoản thường, seed dừng lại và không tự nâng quyền tài khoản. Đổi mật khẩu/tài khoản demo trước khi deploy. Seed cũng không ghi đè Chủ nhiệm đã được chuyển giao của các CLB mẫu khi chạy lại.

## 6. REST API

### Authentication
| Method | Endpoint | Ý nghĩa |
|---|---|---|
| POST | `/api/auth/register` | Tạo tài khoản |
| POST | `/api/auth/login` | Đăng nhập email/số điện thoại và mật khẩu, cấp JWT |
| POST | `/api/auth/google` | Đăng nhập Google bằng ID token đã xác minh |
| POST | `/api/auth/facebook` | Đăng nhập Facebook bằng access token đã xác minh |
| POST | `/api/auth/google/link` | Liên kết Google vào tài khoản hiện tại |
| POST | `/api/auth/facebook/link` | Liên kết Facebook vào tài khoản hiện tại |
| GET | `/api/auth/me` | Lấy tài khoản hiện tại |
| PATCH | `/api/auth/me` | Cập nhật tên hồ sơ |
| GET | `/api/auth/me/summary` | Tổng quan thành viên và sự kiện sắp tới |

### Hồ sơ thành lập câu lạc bộ
| Method | Endpoint | Ý nghĩa |
|---|---|---|
| POST | `/api/club-applications` | Thành viên gửi hồ sơ thành lập CLB |
| GET | `/api/club-applications/mine` | Xem hồ sơ thành lập của tài khoản hiện tại |
| GET | `/api/club-applications/admin?status=pending` | Admin website xem hồ sơ chờ duyệt |
| PATCH | `/api/club-applications/:id/review` | Admin phê duyệt/từ chối; phê duyệt sẽ tạo CLB và gán người nộp làm Chủ nhiệm |

### Clubs / Memberships
| Method | Endpoint | Ý nghĩa |
|---|---|---|
| GET | `/api/clubs` | Danh sách CLB, tìm kiếm, lọc, phân trang |
| POST | `/api/clubs` | Trả 409: CLB mới phải đi qua quy trình hồ sơ thành lập |
| GET | `/api/clubs/manage/all` | Tất cả CLB cho Admin |
| GET | `/api/clubs/:id` | Chi tiết CLB |
| PUT | `/api/clubs/:id` | Sửa CLB (Chủ nhiệm/Admin) |
| DELETE | `/api/clubs/:id` | Xóa CLB, membership và sự kiện liên quan |
| GET | `/api/clubs/mine/memberships` | CLB/yêu cầu tham gia của tôi |
| GET | `/api/clubs/:id/membership/me` | Trạng thái tham gia của tôi tại CLB |
| POST | `/api/clubs/:id/join` | Gửi yêu cầu tham gia hoặc tham gia trực tiếp nếu CLB không yêu cầu duyệt |
| DELETE | `/api/clubs/:id/membership` | Rút yêu cầu hoặc rời CLB |
| GET | `/api/clubs/:id/members` | Danh sách thành viên/yêu cầu (Ban chủ nhiệm) |
| POST | `/api/clubs/:id/members` | Thêm tài khoản bằng email hoặc số điện thoại (Ban chủ nhiệm) |
| PATCH | `/api/clubs/:id/members/:userId` | Duyệt/từ chối/đổi vai trò |
| DELETE | `/api/clubs/:id/members/:userId` | Xóa thành viên |
| POST | `/api/clubs/:id/transfer-ownership` | Chuyển quyền Chủ nhiệm cho thành viên chính thức |

### Events / Attendance
| Method | Endpoint | Ý nghĩa |
|---|---|---|
| GET | `/api/events` | Sự kiện công khai; hỗ trợ lọc CLB/danh mục/từ khóa |
| POST | `/api/events` | Tạo sự kiện (Admin hoặc Ban chủ nhiệm/Điều phối viên CLB) |
| GET | `/api/events/manage/all` | Sự kiện được phép quản lý |
| GET | `/api/events/club/:clubId/manage` | Sự kiện thuộc CLB được quản lý |
| GET | `/api/events/:id` | Chi tiết sự kiện |
| PUT | `/api/events/:id` | Sửa sự kiện (người có quyền quản lý CLB) |
| DELETE | `/api/events/:id` | Xóa sự kiện (người có quyền quản lý CLB) |
| GET | `/api/events/mine/registrations` | Sự kiện tôi đã đăng ký |
| GET | `/api/events/:id/registration/me` | Kiểm tra đăng ký của tôi |
| POST | `/api/events/:id/register` | Đăng ký tham gia |
| DELETE | `/api/events/:id/register` | Hủy đăng ký |
| GET | `/api/events/:id/registrations` | Danh sách người đăng ký (Ban chủ nhiệm/Admin) |
| PATCH | `/api/events/:id/attendance/:userId` | Cập nhật điểm danh |

### Dashboard
| Method | Endpoint | Ý nghĩa |
|---|---|---|
| GET | `/api/dashboard/stats` | Thống kê tổng quan (Admin) |
| GET | `/api/dashboard/recent` | Dữ liệu gần đây (Admin) |

## 7. Mã trạng thái HTTP

- `200`: thao tác thành công.
- `201`: tạo tài khoản, membership hoặc sự kiện thành công.
- `400`: dữ liệu đầu vào không hợp lệ hoặc nghiệp vụ không cho phép.
- `401`: chưa đăng nhập hoặc JWT không hợp lệ/hết hạn.
- `403`: đã đăng nhập nhưng không đủ quyền.
- `404`: không tìm thấy dữ liệu.
- `409`: email trùng, đã gửi yêu cầu, đã đăng ký hoặc sự kiện đủ chỗ.
- `500`: lỗi máy chủ; response không trả stack trace cho trình duyệt.

## 8. Git và bảo mật

- Không commit `.env`, `node_modules`, `dist` hoặc thông tin bí mật.
- Commit theo từng chức năng: Auth, Membership, Club CRUD, Event CRUD, Attendance, UI.
- JWT secret và thông tin kết nối MongoDB chỉ lưu trong biến môi trường.
- Mật khẩu được hash bằng bcryptjs; API quản trị yêu cầu JWT và role phù hợp.
- Đây là nền tảng phục vụ bài tập lớn. Trước triển khai thật cần bổ sung kiểm thử tự động, logging/monitoring, quy trình đổi mật khẩu, xác thực email, upload ảnh có kiểm soát, chính sách lưu dữ liệu và kiểm tra tải.

## 9. Giới hạn cần biết

- Thành viên chỉ có thể được Ban chủ nhiệm thêm bằng email hoặc số điện thoại đã liên kết với tài khoản ClubHub. Tài khoản đó phải tồn tại trước.
- Seed tạo Admin, 4 CLB và 4 sự kiện mẫu; không tạo sẵn tài khoản sinh viên. Hãy đăng ký tài khoản Member mới để thử luồng gửi yêu cầu tham gia.
- QR check-in, upload ảnh thật, email thông báo và deploy chưa nằm trong phiên bản này. Google/Facebook cần credentials riêng; xem `docs/CAU_HINH_DANG_NHAP.md`.

## 10. Quy trình demo các nghiệp vụ chính

1. Chạy `npm.cmd run seed` trong `server` để có tài khoản Admin, 4 CLB mẫu và 4 sự kiện tương lai.
2. Đăng nhập Admin. Mọi CLB mới phải được người dùng gửi hồ sơ và Admin duyệt tại **Quản trị → Hồ sơ thành lập**. Admin có thể sửa/ẩn/xóa CLB đã có; vào **Quản trị → Sự kiện** để tạo/sửa/xóa sự kiện.
3. Mở cửa sổ trình duyệt ẩn danh hoặc trình duyệt khác, đăng ký một tài khoản Member.
4. Member mở một CLB mẫu, bấm **Đăng ký tham gia CLB**. Trạng thái ban đầu là **Chờ duyệt**.
5. Đăng nhập Admin ở cửa sổ ban đầu, mở cùng CLB → **Quản lý thành viên** → bấm duyệt. Có thể thêm tài khoản khác bằng email/số điện thoại, bổ nhiệm Điều phối viên hoặc xóa thành viên.
6. Member tải lại trang CLB sẽ thấy trạng thái **Thành viên**. Member có thể mở sự kiện và đăng ký; sự kiện giới hạn thành viên chỉ cho phép tài khoản có membership `approved` đăng ký.
7. Admin/Chủ nhiệm/Điều phối viên mở chi tiết sự kiện để xem danh sách đăng ký và cập nhật điểm danh. Member theo dõi kết quả trong **Hoạt động của tôi**.

Dùng hai profile trình duyệt riêng giúp kiểm thử đồng thời vai trò Admin và Member vì token được lưu trong `localStorage` của từng profile.

## 11. Cấu hình đăng nhập ngoài (Google, Facebook)

Google và Facebook cần credentials riêng mới hoạt động. Hãy cấu hình theo `docs/CAU_HINH_DANG_NHAP.md`. Giữ App Secret và JWT Secret ở server; tuyệt đối không đặt chúng trong biến `VITE_` hoặc commit `.env`.

## 12. Phân công nhóm 4 người theo yêu cầu BTL

TV1–TV4 là nhãn tạm, thay bằng tên thành viên thật trước khi nộp. Theo yêu cầu trong slide, mỗi người phụ trách một chức năng xuyên suốt giao diện, API và dữ liệu; không chia nhóm thành frontend, backend và báo cáo. Mỗi phần dưới đây đều có luồng tạo, xem, cập nhật và xóa/hủy phù hợp với nghiệp vụ.

Hướng dẫn thao tác GitHub cho người mới: `docs/HUONG_DAN_GIT_NHOM.md`.

### TV1 (trưởng nhóm) – Hồ sơ thành lập và quản trị câu lạc bộ

- **Frontend:** `client/src/pages/ClubApplicationForm.jsx`, `MyClubApplications.jsx`, `AdminClubApplications.jsx`; phần tab **Hồ sơ thành lập** và **Câu lạc bộ** trong `Dashboard.jsx`.
- **API và dữ liệu:** `server/src/routes/clubApplication.routes.js`; các endpoint quản trị CLB trong `club.routes.js`; `ClubApplication.js` và `Club.js`.
- **Phạm vi CRUD:** gửi hồ sơ; xem hồ sơ của mình và danh sách chờ duyệt; cập nhật quyết định/ghi chú xét duyệt và thông tin hoặc trạng thái CLB; xóa CLB khi cần. Duyệt hồ sơ sẽ tạo CLB và gán người đề xuất làm Chủ nhiệm theo nghiệp vụ hiện có.
- **Phần dùng chung:** thống nhất hợp đồng API, rà soát quyền truy cập và tích hợp các nhánh; mỗi thành viên vẫn tự triển khai giao diện, endpoint và dữ liệu cho chức năng được giao.

### TV2 – Thành viên và vai trò trong câu lạc bộ

- **Frontend:** phần tham gia và quản lý thành viên trong `client/src/pages/ClubDetail.jsx`; phần danh sách CLB đã tham gia trong `MyActivities.jsx`.
- **API và dữ liệu:** các endpoint join, memberships và members trong `server/src/routes/club.routes.js`; `server/src/models/Membership.js`.
- **Phạm vi CRUD:** tạo yêu cầu tham gia hoặc để Ban chủ nhiệm thêm thành viên; xem danh sách và trạng thái; duyệt/từ chối, đổi vai trò hoặc chuyển quyền Chủ nhiệm; rút yêu cầu, rời CLB hoặc xóa thành viên theo quyền.

### TV3 – Danh mục và quản lý sự kiện

- **Frontend:** `client/src/pages/Events.jsx`; phần tạo/sửa sự kiện của CLB trong `ClubDetail.jsx`; tab **Sự kiện** trong `Dashboard.jsx`.
- **API và dữ liệu:** endpoint đọc danh mục và CRUD sự kiện trong `server/src/routes/event.routes.js`; các trường thông tin sự kiện trong `server/src/models/Event.js`.
- **Phạm vi CRUD:** tạo, xem/tìm kiếm/lọc, cập nhật và xóa sự kiện; kiểm tra dữ liệu đầu vào, sức chứa, trạng thái và quyền của Admin/Chủ nhiệm/Điều phối viên.

### TV4 – Đăng ký, điểm danh và lịch sử hoạt động

- **Frontend:** phần đăng ký/điểm danh trong `client/src/pages/EventDetail.jsx`; phần lịch sử sự kiện trong `MyActivities.jsx`; tab **Tổng quan** trong `Dashboard.jsx`.
- **API và dữ liệu:** các endpoint đăng ký, hủy đăng ký, danh sách người đăng ký, điểm danh và thống kê trong `server/src/routes/event.routes.js` và `dashboard.routes.js`; trường registrations/attendance trong `Event.js`.
- **Phạm vi CRUD:** tạo lượt đăng ký; xem danh sách và lịch sử; cập nhật trạng thái có mặt; hủy/xóa lượt đăng ký. Kiểm tra sức chứa, sự kiện đã bắt đầu và điều kiện thành viên trước khi cho đăng ký.

### Cách phối hợp và ghi nhận đóng góp

- Trong tuần đầu, cả nhóm thống nhất endpoint, mã trạng thái, quan hệ collection và cách kiểm tra quyền trước khi chia nhánh.
- `Dashboard.jsx`, `ClubDetail.jsx`, `MyActivities.jsx`, `event.routes.js` và `Event.js` có nhiều nghiệp vụ dùng chung. Các thành viên chỉ sửa phần thuộc chức năng của mình, báo trước khi chạm vùng giao nhau và tạo commit riêng theo nghiệp vụ; TV1 tích hợp sau khi review.
- Mỗi người commit cả phần giao diện, API, dữ liệu/kiểm tra quyền và cập nhật README hoặc hướng dẫn demo cho chức năng của mình. Có thể dùng tiền tố commit `feat(tv1-clubs):`, `feat(tv2-memberships):`, `feat(tv3-events):`, `feat(tv4-registration):` để đối chiếu lịch sử Git với bảng phân công.
- Khi bảo vệ, mỗi thành viên trình bày được luồng của mình từ thao tác trên React, request/response REST đến collection MongoDB và giải thích phần mình đã commit.

---

## ClubHub V3 – Xác thực đa phương thức và quy trình thành lập CLB

### Phân quyền
- **Admin toàn website (`User.role = admin`)**: tài khoản người sáng lập nền tảng / quản trị viên hệ thống. Được truy cập Dashboard và duyệt hồ sơ thành lập CLB.
- **Chủ nhiệm / Admin CLB (`Membership.role = owner`)**: người đứng tên đề xuất CLB; sau khi hồ sơ được Admin website phê duyệt, hệ thống tự tạo CLB và cấp quyền quản trị trong đúng CLB đó.
- **Điều phối viên (`Membership.role = moderator`)**: quản lý tác vụ được phân quyền trong CLB.
- **Thành viên (`Membership.role = member`)**: tham gia sự kiện và hoạt động của CLB.

Người đề xuất CLB **không** được nâng thành Admin toàn website. Quyền hệ thống và quyền trong từng CLB được lưu riêng.

### Quy trình xin thành lập CLB
1. Người dùng đăng nhập và mở `/club-applications/new` hoặc bấm “Đề xuất thành lập CLB” ở trang Câu lạc bộ.
2. Điền tên, lĩnh vực, giới thiệu, sứ mệnh, đối tượng thành viên, kế hoạch hoạt động, kế hoạch học kỳ đầu, tối thiểu 5 người sáng lập, email/số điện thoại liên hệ và cam kết tuân thủ.
3. API `POST /api/club-applications` xác thực dữ liệu, kiểm tra tên trùng và lưu hồ sơ ở trạng thái `pending`.
4. Admin website mở Dashboard → Hồ sơ thành lập, xem toàn bộ thông tin và phê duyệt/từ chối kèm ghi chú.
5. Khi phê duyệt, backend tạo Club, tạo Membership cho người nộp với `status=approved`, `role=owner` và ghi nhận người duyệt. Vai trò website của người nộp vẫn là `member`.
6. Người nộp theo dõi kết quả ở `/my-club-applications`.

Điều kiện được kiểm tra ở cả frontend và backend: tên từ 3 ký tự; giới thiệu tối thiểu 100 ký tự; sứ mệnh tối thiểu 50 ký tự; đối tượng thành viên tối thiểu 20 ký tự; kế hoạch hoạt động tối thiểu 120 ký tự; kế hoạch học kỳ đầu tối thiểu 80 ký tự; kế hoạch tổ chức nhân sự và kế hoạch tài chính tối thiểu 80 ký tự mỗi mục; 5–30 người sáng lập với họ tên, nhiệm vụ và ít nhất một phương thức liên hệ email/số điện thoại; người nộp phải xuất hiện trong danh sách bằng email hoặc số điện thoại đã gắn với tài khoản; email liên hệ hợp lệ; số điện thoại quốc tế E.164 (ví dụ `+84901234567`); và tick cam kết hoạt động hợp lệ. Thông tin cố vấn là tùy chọn.

### Đăng nhập và liên kết tài khoản
- **Email/mật khẩu**: đăng ký và đăng nhập truyền thống; bcrypt lưu password hash.
- **Google**: frontend Google Identity Services nhận ID token; backend xác minh token với Google, kiểm tra đúng `GOOGLE_CLIENT_ID` và email đã xác minh. Tài khoản mới được tạo khi chưa có danh tính Google tương ứng. Nếu email đã có tài khoản mật khẩu nhưng email chưa xác minh, người dùng phải đăng nhập tài khoản đó trước rồi chủ động liên kết Google trong Hồ sơ để tránh chiếm quyền tài khoản bằng email chưa xác minh.
- **Facebook**: frontend Facebook SDK nhận access token; backend xác minh token qua Graph API v26.0, kiểm tra đúng Facebook App ID và lấy hồ sơ có email. Cần cấp quyền `public_profile,email`.
- **Số điện thoại**: tài khoản đã có số điện thoại có thể đăng nhập bằng số điện thoại và mật khẩu. Đăng ký mới sử dụng email và mật khẩu.
- **Hiện/ẩn mật khẩu**: nút con mắt ở trường mật khẩu trên trang xác thực.

### Cấu hình nhà cung cấp xác thực
1. Copy `server/.env.example` thành `server/.env`; copy `client/.env.example` thành `client/.env`.
2. Google: tạo OAuth 2.0 Client ID loại Web trong Google Cloud Console; khai báo `http://localhost:5173` trong Authorized JavaScript origins. Đặt cùng Client ID vào `GOOGLE_CLIENT_ID` ở server và `VITE_GOOGLE_CLIENT_ID` ở client.
3. Facebook: tạo ứng dụng tại Meta for Developers, bật Facebook Login, thêm `localhost` vào App Domains và `http://localhost:5173` vào Valid OAuth Redirect URIs nếu dashboard yêu cầu. Đặt App ID ở cả `FACEBOOK_APP_ID` và `VITE_FACEBOOK_APP_ID`; App Secret chỉ đặt ở server.
4. Khởi động lại cả frontend và backend sau khi thay đổi file `.env`.

Nếu không cấu hình credentials, các nút Google/Facebook hiển thị trạng thái chưa cấu hình.

### API bổ sung V3
- `POST /api/auth/google` – xác minh Google ID token.
- `POST /api/auth/facebook` – xác minh Facebook access token.
- `POST /api/auth/google/link` và `/api/auth/facebook/link` – liên kết nhà cung cấp xã hội vào tài khoản hiện tại.
- `POST /api/club-applications` – gửi hồ sơ xin thành lập CLB.
- `GET /api/club-applications/mine` – xem hồ sơ của bản thân.
- `GET /api/club-applications/admin?status=pending` – Admin xem hồ sơ theo trạng thái.
- `PATCH /api/club-applications/:id/review` – Admin phê duyệt/từ chối hồ sơ.
- `POST /api/clubs` – không còn tạo CLB trực tiếp; trả 409 và yêu cầu qua quy trình hồ sơ.

### Bảo mật và vận hành
- Không đưa `FACEBOOK_APP_SECRET`, `JWT_SECRET` lên frontend hoặc Git.
- Dùng HTTPS ở production; cấu hình đúng CORS và domain OAuth.
- Thay mật khẩu tài khoản seed, không dùng `admin@clubhub.local` khi deploy công khai.
- Các nút OAuth chỉ hoạt động sau khi cấu hình thông tin nhà cung cấp hợp lệ.
- Tài khoản Google/Facebook mới được tạo từ provider đã xác minh. Với tài khoản mật khẩu chưa có xác minh email hoặc tài khoản phone-only, người dùng đăng nhập vào tài khoản hiện tại rồi chủ động liên kết provider ở Hồ sơ. Điều này tránh tự động ghép tài khoản chỉ dựa trên email do người đăng ký chưa xác minh khai báo. Không cho client tự gửi `role`.
- Meta Graph API được đặt ở v26.0 trong mã nguồn; kiểm tra và cập nhật phiên bản định kỳ theo lịch sunset của Meta.
