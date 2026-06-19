# software-quality-assurance-testing-lab7
# Báo Cáo Kết Quả Kiểm Thử API (Lab 7 - API Testing Practice)

## Giới Thiệu
Báo cáo này trình bày kết quả kiểm thử các API bằng Postman dựa trên file collection `lab7_api_tesing_pratice.json`. Các API được kiểm thử thuộc hai hệ thống: ReqRes (Quản lý User) và JSONPlaceholder (Quản lý Post và Comment). 
Các hình ảnh kết quả kiểm thử đã được phân chia vào các thư mục tương ứng để tiện cho việc theo dõi.

## 1. Quản Lý User (User Management)
Thư mục: `User_Management`
Thực hiện kiểm thử các chức năng liên quan đến người dùng thông qua ReqRes API. Bao gồm các kết quả:
- Đăng ký (Register User): `registerUser.png`
- Đăng nhập (Login User): `loginUser.png`
- Lấy danh sách tất cả User (Get All Users): `getAllUsers.png`
- Lấy thông tin một User cụ thể (Get Single User): `getSingleUser.png`
- Tạo mới User (Create User): `createUser.png`
- Cập nhật User (Update User): `updateUser.png`
- Xóa User (Delete User): `deleteUser.png`

## 2. Quản Lý Bài Viết (Posts Management)
Thư mục: `Posts_Management`
Thực hiện kiểm thử các chức năng liên quan đến bài viết thông qua JSONPlaceholder API. Bao gồm các kết quả:
- Tạo mới Post (Create Post): `createPost.png`
- Lấy danh sách tất cả Post (Get All Posts): `getAllPosts.png`
- Lấy thông tin Post theo ID (Get Post By ID): `getAllByID.png`
- Cập nhật Post (Update Post): `updatePost.png`
- Xóa Post (Delete Post): `deletePost.png`

## 3. Quản Lý Bình Luận (Comments Management)
Thư mục: `Comments_Management`
Thực hiện kiểm thử các chức năng liên quan đến bình luận của từng bài viết thông qua JSONPlaceholder API.
- Lấy danh sách Comments (Get All Comments): `getAllComments.png`

## 4. Kiểm Thử Nâng Cao (Advanced Testing)
Thư mục: `Advanced_Testing`
Bao gồm các kết quả kiểm thử lỗi, xác thực dữ liệu, và hiệu năng phản hồi của hệ thống.
- Xác thực kiểu dữ liệu (Data Type Validation): `testDataTypeValidation.png`
- Kiểm tra độ trễ phản hồi (Delayed Response): `testDelayedRespone.png`
- Kiểm thử phân trang (Pagination): `testPagination.png`
- Kiểm tra thời gian phản hồi (Response Time Performance): `testResponseTimePerformance.png`

## 5. Kết Quả Chạy Collection Runner
Thư mục: `Runner_Results`
Kết quả tổng hợp khi chạy tự động toàn bộ collection.
- Báo cáo từ Runner: `runResults.png`

## Kết Luận
Tất cả các kịch bản kiểm thử cho Postman collection đã được thực thi và phân loại. 
Các test script như kiểm tra mã trạng thái (Status Code), cấu trúc trả về (JSON Schema/Properties), thời gian phản hồi (Response Time) và các biến môi trường (Environment Variables) đều được thiết lập đầy đủ để đảm bảo API hoạt động ổn định.
