
Lỗ hổng hết hạn phiên là kết quả của việc quản lý phiên được triển khai kém. Điểm yếu này có thể phát sinh ở cấp độ thiết kế và triển khai và có thể bị kẻ tấn công sử dụng để truy cập trái phép vào ứng dụng.

Khi xử lý các phiên, nhà phát triển web có thể dựa vào mã thông báo máy chủ hoặc tạo mã nhận dạng phiên trong ứng dụng. Mỗi phiên sẽ bị hủy sau khi người dùng nhấn vào nút đăng xuất, hoặc sau một khoảng thời gian nhất định, được gọi là thời gian chờ. Thật không may, lỗi mã hóa và cấu hình sai máy chủ có thể ảnh hưởng đến quá trình xử lý phiên, điều này có thể dẫn đến truy cập trái phép.

Ví dụ về mã dễ bị tấn công
Giả sử chúng ta có một ứng dụng đang sử dụng cookie để xác thực người dùng. Định danh phiên được chuyển trong một cookie và được các nhà phát triển phần mềm sử dụng để xác thực khách truy cập.

Định danh phiên được tạo theo cách an toàn bằng cách sử dụng hàm “GenerateSecureToken ()”. Hàm “ValidateSession ()” thực hiện xác nhận phiên được tạo sớm.ufficient-Session wiki!

![](https://user-images.githubusercontent.com/92422133/182050857-580bb6e0-1f1a-4d61-9af4-7621a1d7f6bd.png)

Lỗ hổng này xuất hiên do sử dụng sai hàm PHP “setcookie ()”. Nhà phát triển đã cung cấp thời gian tồn tại cực kỳ dài cho cookie “SESSION_ID”, có nghĩa là phiên này sẽ không sớm hết hạn và chủ sở hữu cookie có thể tự động xác thực trong một khoảng thời gian dài. Nếu cookie này bị đánh cắp, kẻ tấn công có thể sử dụng số nhận dạng phiên để xác thực ứng dụng dễ bị tấn công và truy cập trái phép vào nó bằng các đặc quyền của tài khoản người dùng bị xâm phạm.

Kẻ tấn công có thể bỏ qua cơ chế xác thực và truy cập trái phép vào ứng dụng web mà không cần cung cấp thông tin xác thực phù hợp.

Việc sử dụng 1 session không được quản lý thời gian hết hạn có thể cải thiện khả năng thành công của các cuộc tấn công nhất định. Ví dụ: kẻ tấn công có thể chặn một ID phiên, có thể thông qua một trình đánh giá mạng hoặc tấn công Cross-site Scripting. Mặc dù thời gian hết hạn phiên ngắn không giúp ích gì nếu mã thông báo bị đánh cắp được sử dụng ngay lập tức, nhưng chúng sẽ bảo vệ khỏi việc phát lại liên tục của ID phiên. Trong một trường hợp khác, người dùng có thể truy cập trang web từ máy tính dùng chung (chẳng hạn như tại thư viện, quán cà phê Internet hoặc môi trường làm việc mở). Thời gian hết hạn phiên không đủ có thể cho phép kẻ tấn công sử dụng nút quay lại của trình duyệt để truy cập các trang web mà nạn nhân đã truy cập trước đó.

Sẽ có 1 vài điều kiện để lỗ hổng về thời gian phiên làm việc không phù hợp sẽ xảy ra: 
* Máy chủ đích sử dụng ID phiên để theo dõi người dùng. 
* ID phiên được sử dụng để kiểm soát quyền truy cập vào tài nguyên.
* Các ID phiên được sử dụng bởi máy chủ đích không được bảo vệ tốt khỏi bị đánh cắp phiên.

Để ngăn chặn lỗ hổng này, chúng ta sẽ phải thực hiện đặt điều kiện sử dụng cho các session 1 cách chặt chẽ: 
* Luôn vô hiệu hóa ID phiên sau khi người dùng đăng xuất.
* Thiết lập thời gian chờ của phiên cho các ID phiên.
* Bảo vệ giao tiếp giữa máy khách và máy chủ. Ví dụ, cách tốt nhất là sử dụng SSL để giảm thiểu đối thủ trong các cuộc tấn công trung gian (CAPEC-94).
* Không gửi mã phiên ID bằng phương thức GET, nếu không ID phiên sẽ được sao chép vào URL. Nói chung, tránh ghi ID phiên trong URL, các URL có thể được đăng nhập vào các tệp nhật ký, dễ bị kẻ tấn công tấn công.
* Mã hóa dữ liệu phiên được liên kết với ID phiên.
* Sử dụng xác thực đa yếu tố.

