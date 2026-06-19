# software-quality-assurance-testing-lab7
# Báo Cáo Kết Quả Kiểm Thử API (Lab 7 - API Testing Practice)

## Giới Thiệu
Báo cáo này trình bày kết quả kiểm thử các API bằng Postman dựa trên file collection `lab7_api_tesing_pratice.json`. Các API được kiểm thử thuộc hai hệ thống: ReqRes (Quản lý User) và JSONPlaceholder (Quản lý Post và Comment). 
Các hình ảnh kết quả kiểm thử đã được phân chia vào các thư mục tương ứng để tiện cho việc theo dõi.

## 1. Quản Lý User (User Management)
Thư mục: `User_Management`
Thực hiện kiểm thử các chức năng liên quan đến người dùng thông qua ReqRes API. Bao gồm các kết quả:

### Đăng ký (Register User)
Kiểm tra API đăng ký người dùng mới. Xác nhận mã trạng thái thành công và việc cấp phát token hợp lệ.
![Register User](User_Management/registerUser.png)

### Đăng nhập (Login User)
Kiểm tra API đăng nhập người dùng. Xác nhận hệ thống phản hồi đúng định dạng JSON và cung cấp token để truy cập.
![Login User](User_Management/loginUser.png)

### Lấy danh sách tất cả User (Get All Users)
Kiểm tra API lấy danh sách người dùng. Đảm bảo dữ liệu trả về là một mảng và mỗi bản ghi đều có đầy đủ các trường thông tin cơ bản.
![Get All Users](User_Management/getAllUsers.png)

### Lấy thông tin một User cụ thể (Get Single User)
Kiểm tra API lấy thông tin chi tiết của một người dùng dựa theo ID, đảm bảo không thiếu sót bất kỳ trường dữ liệu nào.
![Get Single User](User_Management/getSingleUser.png)

### Tạo mới User (Create User)
Kiểm tra API tạo người dùng mới với phương thức POST. Xác nhận dữ liệu người dùng được khởi tạo trùng khớp với dữ liệu trong body request.
![Create User](User_Management/createUser.png)

### Cập nhật User (Update User)
Kiểm tra API cập nhật thông tin người dùng (PUT). Xác nhận thời gian cập nhật được ghi nhận và dữ liệu mới được lưu thành công.
![Update User](User_Management/updateUser.png)

### Xóa User (Delete User)
Kiểm tra API xóa người dùng. Xác nhận HTTP status code trả về là 204 (No Content) và nội dung phản hồi là rỗng.
![Delete User](User_Management/deleteUser.png)

## 2. Quản Lý Bài Viết (Posts Management)
Thư mục: `Posts_Management`
Thực hiện kiểm thử các chức năng liên quan đến bài viết thông qua JSONPlaceholder API. Bao gồm các kết quả:

### Tạo mới Post (Create Post)
Kiểm tra API tạo bài viết mới. Xác nhận ID tự động tăng được sinh ra và dữ liệu gắn liền với User ID cụ thể.
![Create Post](Posts_Management/createPost.png)

### Lấy danh sách tất cả Post (Get All Posts)
Kiểm tra API lấy danh sách bài viết. Xác nhận cấu trúc dữ liệu trả về chuẩn xác cho mỗi bản ghi bài viết.
![Get All Posts](Posts_Management/getAllPosts.png)

### Lấy thông tin Post theo ID (Get Post By ID)
Kiểm tra API lấy chi tiết một bài viết cụ thể và kiểm tra giá trị ID được gọi có khớp với ID trả về không.
![Get Post By ID](Posts_Management/getAllByID.png)

### Cập nhật Post (Update Post)
Kiểm tra API chỉnh sửa nội dung bài viết và xác nhận tiêu đề mới, nội dung mới đã được cập nhật chính xác.
![Update Post](Posts_Management/updatePost.png)

### Xóa Post (Delete Post)
Kiểm tra API xóa bài viết và xác nhận mã trạng thái 200 báo hiệu việc xóa thực hiện thành công.
![Delete Post](Posts_Management/deletePost.png)

## 3. Quản Lý Bình Luận (Comments Management)
Thư mục: `Comments_Management`
Thực hiện kiểm thử các chức năng liên quan đến bình luận của từng bài viết thông qua JSONPlaceholder API.

### Lấy danh sách Comments (Get All Comments)
Kiểm tra API lấy các bình luận thuộc về một Post ID cụ thể, đồng thời xác nhận định dạng email của người bình luận hợp lệ (bằng biểu thức chính quy).
![Get All Comments](Comments_Management/getAllComments.png)

## 4. Kiểm Thử Nâng Cao (Advanced Testing)
Thư mục: `Advanced_Testing`
Bao gồm các kết quả kiểm thử lỗi, xác thực dữ liệu, và hiệu năng phản hồi của hệ thống.

### Xác thực kiểu dữ liệu (Data Type Validation)
Kiểm tra chặt chẽ xem các trường dữ liệu trả về có đúng định dạng kiểu dữ liệu mong đợi hay không (ví dụ: chuỗi, số, boolean...).
![Data Type Validation](Advanced_Testing/testDataTypeValidation.png)

### Kiểm tra độ trễ phản hồi (Delayed Response)
Đánh giá khả năng xử lý của hệ thống khi có độ trễ trong phản hồi, đảm bảo client nhận được dữ liệu an toàn mà không bị đứt kết nối.
![Delayed Response](Advanced_Testing/testDelayedRespone.png)

### Kiểm thử phân trang (Pagination)
Kiểm tra tính năng phân trang khi dữ liệu trả về lớn, đảm bảo query parameters hoạt động đúng theo trang yêu cầu.
![Pagination](Advanced_Testing/testPagination.png)

### Kiểm tra thời gian phản hồi (Response Time Performance)
Đo lường và khẳng định thời gian phản hồi của các request luôn nằm trong ngưỡng hiệu năng cho phép (nhỏ hơn 2 giây).
![Response Time Performance](Advanced_Testing/testResponseTimePerformance.png)

## 5. Kết Quả Chạy Collection Runner
Thư mục: `Runner_Results`
Kết quả tổng hợp khi chạy tự động toàn bộ collection bằng công cụ Postman Runner.

### Báo cáo từ Runner
Tổng quan chi tiết số lượng Test Scripts đã Passed (vượt qua) và Failed (thất bại) trong một lần chạy kiểm thử hồi quy (Regression test).
![Runner Results](Runner_Results/runResults.png)

## Kết Luận
Tất cả các kịch bản kiểm thử cho Postman collection đã được thực thi và phân loại rõ ràng. 
Các test script như kiểm tra mã trạng thái (Status Code), cấu trúc trả về (JSON Schema/Properties), thời gian phản hồi (Response Time) và các biến môi trường (Environment Variables) đều được thiết lập đầy đủ để đảm bảo API hoạt động ổn định theo đúng đặc tả.
