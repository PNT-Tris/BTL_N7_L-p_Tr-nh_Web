# Hướng dẫn từng thành viên đưa phần việc lên GitHub

> Tài liệu này dùng cho nhóm 4 người làm ClubHub. “Up code” nghĩa là đẩy nhánh công việc của mình lên GitHub để trưởng nhóm review và gộp vào `main`. Không gửi riêng thư mục code qua chat và không sửa trực tiếp trên `main`.

### Bốn từ cần biết

- **Repository (repo):** thư mục dự án chung trên GitHub.
- **Branch (nhánh):** bản làm việc riêng để mỗi người sửa code mà không ảnh hưởng `main`.
- **Commit:** một mốc lưu thay đổi trên máy; commit chưa có nghĩa là đã tải lên GitHub.
- **Push:** gửi commit/nhánh từ máy lên GitHub. **Pull Request (PR):** đề nghị trưởng nhóm xem và gộp nhánh của mình vào `main`.

## 1. Mỗi người phụ trách phần nào?

Thay TV1–TV4 bằng tên thật của nhóm. Mỗi thành viên làm phần giao diện, API, dữ liệu và kiểm tra quyền của chính chức năng mình.

### TV1 (trưởng nhóm): Hồ sơ thành lập và quản trị CLB

- **Frontend:** `client/src/pages/ClubApplicationForm.jsx`, `client/src/pages/MyClubApplications.jsx`, `client/src/pages/AdminClubApplications.jsx`; các tab Hồ sơ thành lập và Câu lạc bộ trong `client/src/pages/Dashboard.jsx`.
- **API và dữ liệu:** `server/src/routes/clubApplication.routes.js`; endpoint quản trị trong `server/src/routes/club.routes.js`; `server/src/models/ClubApplication.js` và `server/src/models/Club.js`.
- **Luồng cần hoàn thành:** gửi hồ sơ → Admin xem và duyệt/từ chối → hồ sơ được theo dõi → duyệt sẽ tạo CLB → Admin sửa, ẩn/hiện hoặc xóa CLB.
- **Nhánh Git:** `feat/tv1-club-application`.

### TV2: Thành viên và vai trò trong CLB

- **Frontend:** phần tham gia/quản lý thành viên trong `client/src/pages/ClubDetail.jsx`; phần CLB đã tham gia trong `client/src/pages/MyActivities.jsx`.
- **API và dữ liệu:** các endpoint join, memberships, members trong `server/src/routes/club.routes.js`; `server/src/models/Membership.js`.
- **Luồng cần hoàn thành:** gửi yêu cầu hoặc được thêm → xem trạng thái/danh sách → duyệt, từ chối, đổi vai trò hoặc chuyển Chủ nhiệm → rút yêu cầu, rời CLB hoặc xóa thành viên theo quyền.
- **Nhánh Git:** `feat/tv2-membership`.

### TV3: Danh mục và quản lý sự kiện

- **Frontend:** `client/src/pages/Events.jsx`; phần tạo/sửa sự kiện trong `client/src/pages/ClubDetail.jsx`; tab Sự kiện trong `client/src/pages/Dashboard.jsx`.
- **API và dữ liệu:** endpoint danh sách và CRUD trong `server/src/routes/event.routes.js`; thông tin cốt lõi của sự kiện trong `server/src/models/Event.js`.
- **Luồng cần hoàn thành:** tạo sự kiện → xem/tìm kiếm/lọc → cập nhật → xóa; kiểm tra dữ liệu, sức chứa, trạng thái và quyền quản lý.
- **Nhánh Git:** `feat/tv3-events`.

### TV4: Đăng ký, điểm danh và lịch sử

- **Frontend:** phần đăng ký/điểm danh trong `client/src/pages/EventDetail.jsx`; phần lịch sử sự kiện trong `client/src/pages/MyActivities.jsx`; tab Tổng quan trong `client/src/pages/Dashboard.jsx`.
- **API và dữ liệu:** đăng ký/hủy, danh sách người đăng ký, điểm danh trong `server/src/routes/event.routes.js`; thống kê trong `server/src/routes/dashboard.routes.js`; trường registrations/attendance trong `server/src/models/Event.js`.
- **Luồng cần hoàn thành:** tạo đăng ký → xem danh sách/lịch sử → cập nhật điểm danh → hủy đăng ký; chặn đăng ký khi sự kiện đã bắt đầu, hết chỗ hoặc yêu cầu thành viên CLB.
- **Nhánh Git:** `feat/tv4-event-registration`.

## 2. Cài công cụ và tải dự án lần đầu

Mỗi thành viên làm các bước này trên máy của mình. Cần cài Git, Node.js phiên bản phù hợp với README và MongoDB Community Server hoặc có địa chỉ MongoDB Atlas do nhóm cấp. Nếu repo private, nhờ TV1 cấp quyền trước khi clone. Cả nhóm làm trong cùng một repo, không tạo repo riêng cho từng người.

1. Trên GitHub, mở repository của nhóm, bấm **Code**, chọn **HTTPS** và sao chép địa chỉ repository.
2. Mở PowerShell tại thư mục muốn lưu dự án, rồi chạy lệnh dưới đây. Thay `<URL_REPOSITORY>` bằng địa chỉ vừa sao chép; không gõ dấu `< >`. `git clone` tải một bản làm việc về máy; `cd` chuyển Terminal vào thư mục vừa tải:

   ```powershell
   git clone <URL_REPOSITORY>
   cd <TEN_THU_MUC_VUA_TAO>
   ```

3. Kiểm tra đang ở thư mục gốc dự án. Lệnh `Get-ChildItem` phải hiện `README.md`, `client`, `server` và `docs`:

   ```powershell
   Get-ChildItem
   ```

4. Khai báo tên và email dùng để ghi nhận commit. Thay nội dung trong dấu ngoặc kép bằng tên và email GitHub của mình. Nếu GitHub yêu cầu đăng nhập khi push lần đầu, đăng nhập qua cửa sổ xác thực của GitHub; không gửi mật khẩu hoặc token cho thành viên khác:

   ```powershell
   git config --global user.name "Nguyen Van A"
   git config --global user.email "email-github@example.com"
   ```

   Nếu không muốn công khai email cá nhân, dùng địa chỉ `noreply` trong phần **Emails** của tài khoản GitHub.

## 3. Cài và chạy ClubHub trên máy cá nhân

Chỉ cần làm một lần sau khi clone. Không sao chép file `.env` của người khác.

1. Tạo file cấu hình riêng từ file mẫu. Chỉ chạy lệnh `Copy-Item` nếu file đích chưa tồn tại:

   ```powershell
   Copy-Item server/.env.example server/.env
   Copy-Item client/.env.example client/.env
   ```

2. Mở `server/.env` trong VS Code. Đặt `MONGODB_URI` trỏ tới MongoDB local của mình hoặc database development riêng; thay `JWT_SECRET` bằng chuỗi bí mật ngẫu nhiên dài ít nhất 32 ký tự. Không gửi nội dung file này lên GitHub.
3. Cài package cho backend và frontend:

   ```powershell
   cd server
   npm.cmd install
   cd ..
   cd client
   npm.cmd install
   cd ..
   ```

4. Nếu cần dữ liệu mẫu, chạy seed một lần trên **database local của mình**:

   ```powershell
   cd server
   npm.cmd run seed
   cd ..
   ```

   Không chạy seed trên database dùng chung hoặc production.

5. Mở hai cửa sổ Terminal trong VS Code. Ở Terminal 1, chạy backend:

   ```powershell
   cd server
   npm.cmd run dev
   ```

   API khỏe sẽ trả trạng thái tại `http://localhost:5000/api/health`.

6. Ở Terminal 2, từ thư mục gốc dự án chạy frontend:

   ```powershell
   cd client
   npm.cmd run dev
   ```

   Mở địa chỉ Vite in ra ở Terminal, thường là `http://localhost:5173`. Giữ cả hai Terminal mở khi dùng ứng dụng.

> Trên PowerShell, dùng `npm.cmd` nếu lệnh `npm` báo `npm.ps1 cannot be loaded`. Không cần đổi Execution Policy.

## 4. Tạo nhánh riêng trước khi sửa code

Nhánh là bản làm việc riêng của một thành viên. Mỗi người dùng đúng tên nhánh ở mục 1, không làm trực tiếp trên `main`.

Khi bắt đầu ngày làm việc, cập nhật `main` trước. `git switch main` chuyển về nhánh chung; `git pull` tải thay đổi đã được nhóm gộp từ GitHub:

```powershell
git switch main
git pull origin main
```

Lần đầu tạo nhánh của mình. Ví dụ dưới đây dành cho TV1; TV2–TV4 dùng tên nhánh ở mục 1. `-c` nghĩa là tạo nhánh mới rồi chuyển sang nhánh đó:

```powershell
git switch -c feat/tv1-club-application
```

Thành viên TV2/TV3/TV4 thay bằng tên nhánh tương ứng trong mục 1. Nếu nhánh đã được tạo từ trước, quay lại nhánh đó bằng `git switch <TEN_NHANH_CUA_MINH>`; không tạo lại bằng `-c`.

Trước khi bắt đầu sửa, kiểm tra nhánh và trạng thái:

```powershell
git branch --show-current
git status
```

Lệnh đầu phải hiện nhánh của mình. Nếu đang ở `main`, hãy chuyển sang nhánh cá nhân rồi mới sửa.

## 5. Làm và tự kiểm tra đúng phần được giao

Thực hiện theo thứ tự sau để một chức năng đi trọn từ giao diện tới dữ liệu:

1. Mở các file được liệt kê ở mục 1 và đọc luồng hiện tại trước khi sửa.
2. Hoàn thiện màn hình React: trạng thái đang tải, thành công, lỗi, dữ liệu rỗng và quyền hiển thị nút.
3. Kết nối giao diện với API qua hàm `request()` trong `client/src/api.js`. Gửi đúng HTTP method và payload; hiển thị thông báo khi API trả lỗi.
4. Hoàn thiện Express route: kiểm tra dữ liệu đầu vào, xác thực JWT, quyền người dùng và mã trạng thái HTTP phù hợp.
5. Cập nhật Mongoose model nếu nghiệp vụ cần thêm trường hoặc quan hệ. Không tạo tên field/API khác với phần cả nhóm đã thống nhất.
6. Chạy thử luồng với tài khoản và database local. Không thử thao tác xóa trên database thật hoặc database dùng chung.
7. Trước khi đẩy code, tại thư mục dự án chạy lệnh kiểm tra phù hợp:

   ```powershell
   cd server
   npm.cmd run check
   cd ..
   cd client
   npm.cmd run build
   cd ..
   ```

### Checklist theo từng thành viên

- **TV1:** gửi hồ sơ thành lập; xem hồ sơ ở trang cá nhân; Admin duyệt và từ chối; duyệt tạo CLB và Chủ nhiệm; Admin sửa, ẩn/hiện, xóa CLB. Không tạo CLB trực tiếp nếu nghiệp vụ đang yêu cầu qua bước duyệt hồ sơ.
- **TV2:** Member gửi/rút yêu cầu; Chủ nhiệm duyệt/từ chối; thêm một tài khoản đã tồn tại; đổi vai trò; thử rời hoặc xóa thành viên; xác nhận người không đủ quyền không gọi được API quản trị.
- **TV3:** Admin hoặc người quản lý CLB tạo, sửa và xóa sự kiện; khách xem, tìm kiếm và lọc; kiểm tra dữ liệu sai, trạng thái và giới hạn sức chứa.
- **TV4:** Member đăng ký/hủy; thử trường hợp sự kiện đầy, đã bắt đầu hoặc giới hạn thành viên; người quản lý xem danh sách và cập nhật điểm danh; Member xem hoạt động của mình; Admin xem thống kê.

## 6. Lưu commit và đẩy nhánh lên GitHub

Lặp lại các bước này mỗi khi hoàn thành một thay đổi nhỏ có ý nghĩa.

1. Xem những file đã thay đổi:

   ```powershell
   git status
   git diff --check
   git diff
   ```

   Đọc `git diff` để chắc rằng không có mật khẩu, token, file `.env` hoặc thay đổi của thành viên khác.

2. Đưa vào commit **chỉ** file của chức năng mình. Ví dụ TV1:

   ```powershell
   git add client/src/pages/ClubApplicationForm.jsx client/src/pages/MyClubApplications.jsx client/src/pages/AdminClubApplications.jsx server/src/routes/clubApplication.routes.js
   ```

   Dùng `git add <đường_dẫn>` cho file chỉ mình sửa. Với file được nhiều người dùng chung như `Dashboard.jsx`, `ClubDetail.jsx`, `MyActivities.jsx`, `event.routes.js` và `Event.js`, báo người liên quan trước khi sửa. Nếu trong file có thay đổi của người khác, dùng `git add -p <đường_dẫn>`; gõ `y` để đưa một phần của mình vào commit, `n` để bỏ qua phần đó. Nếu chưa chắc, dừng lại nhờ TV1 hỗ trợ.

   Tránh dùng `git add .` khi mới làm quen vì có thể đưa nhầm file hoặc phần việc chưa kiểm tra vào commit.

3. Kiểm tra nội dung đã stage:

   ```powershell
   git diff --cached
   git status
   ```

4. Tạo commit với tên nói rõ phần việc. Commit lưu một mốc trên máy; nó chưa được tải lên cho đến khi chạy `git push`. Ví dụ:

   ```powershell
   git commit -m "feat(tv1-clubs): them luong duyet ho so"
   ```

   Các thành viên dùng tiền tố `feat(tv2-memberships):`, `feat(tv3-events):` hoặc `feat(tv4-registration):` tương ứng.

5. Đẩy nhánh lên GitHub. Lần đầu trên mỗi nhánh dùng:

   ```powershell
   git push -u origin feat/tv1-club-application
   ```

   Thay bằng nhánh của mình. Những lần đẩy sau chỉ cần `git push`.

## 7. Mở Pull Request để trưởng nhóm review

Sau khi push, lên trang GitHub của repository:

1. Bấm **Compare & pull request** (hoặc **New pull request**).
2. Chọn **base: `main`** và **compare: nhánh của mình**. Kiểm tra chiều gộp là nhánh của mình vào `main`.
3. Đặt tiêu đề, ví dụ `[TV2] Hoàn thiện quản lý membership`.
4. Trong mô tả ghi: chức năng đã làm; file/API/model chính; các luồng đã tự kiểm tra; phần còn thiếu nếu có. Có thể thêm ảnh màn hình nếu thay đổi giao diện.
5. Gán TV1 làm reviewer. Chỉ gộp sau khi được review và các mục kiểm tra đã đạt.

Không bấm **Commit directly to main**, không tự gộp Pull Request của mình nếu nhóm đã quy định TV1 là người tích hợp.

## 8. Cập nhật nhánh và xử lý xung đột

Nếu `main` đã có thay đổi mới trong lúc mình làm, lưu và commit công việc trước, sau đó chạy:

```powershell
git fetch origin
git switch feat/tv1-club-application
git merge origin/main
```

Thay nhánh cho đúng. Nếu Git báo conflict:

1. Chạy `git status` để xem tên file đang xung đột.
2. Mở file đó trong VS Code. Tìm các dấu `<<<<<<<`, `=======`, `>>>>>>>`.
3. Cùng thành viên sở hữu phần file chọn cách kết hợp hai thay đổi; xóa toàn bộ các dấu conflict rồi lưu file.
4. Chạy lại kiểm tra ở mục 5, sau đó đánh dấu đã xử lý và hoàn tất merge:

   ```powershell
   git add <FILE_DA_GIAI_QUYET>
   git commit -m "merge: dong bo main vao nhanh cong viec"
   git push
   ```

Nếu chưa hiểu nội dung nào cần giữ, **không** chọn giữ hết một phía. Hỏi TV1 hoặc chủ sở hữu file. Có thể hủy lần merge đang dở bằng `git merge --abort`; lệnh này đưa nhánh về trạng thái trước khi bắt đầu merge. Không dùng `git reset --hard` hoặc `git push --force`.

## 9. Sau khi Pull Request được gộp

Cập nhật bản `main` ở máy mình:

```powershell
git switch main
git pull origin main
```

Giữ nhánh cũ nếu còn làm tiếp; nếu đã xong hoàn toàn thì xóa nhánh local bằng:

```powershell
git branch -d feat/tv1-club-application
```

Thay bằng nhánh tương ứng. Lần sau tạo việc mới từ `main` mới nhất.

## 10. Quy tắc an toàn

- Không commit hoặc gửi qua chat `server/.env`, `client/.env`, mật khẩu, JWT secret, MongoDB URI thật hay OAuth secret. `.env.example` mới là file mẫu được phép commit.
- Không tải `node_modules`, `dist` hoặc thư mục database lên GitHub.
- Không sửa trực tiếp trên `main`; không dùng chung một nhánh cho nhiều người.
- Trao đổi trước khi sửa các file giao nhau. Phân công và lịch sử commit phải khớp: mỗi thành viên có commit mang tiền tố TV của mình và có thể giải thích phần đó khi bảo vệ.
