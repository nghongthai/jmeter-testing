# Báo cáo thực hành kiểm thử hiệu năng với Apache JMeter

## 1. Giới thiệu

Bài thực hành này tập trung vào việc tìm hiểu cách sử dụng Apache JMeter để kiểm thử hiệu năng của một website thực tế. Website được chọn để kiểm thử là `torder.net`, một trang thương mại điện tử có nhiều khu vực nội dung như trang chủ, danh sách sản phẩm đang mở bán và sản phẩm có sẵn.

Thông qua bài thực hành, em tiến hành xây dựng một kịch bản kiểm thử tải đơn giản, mô phỏng nhiều người dùng truy cập website cùng lúc, sau đó quan sát các chỉ số phản hồi để đánh giá khả năng hoạt động của website trong điều kiện tải nhẹ.

## 2. Thông tin bài thực hành

| Nội dung | Chi tiết |
| --- | --- |
| Công cụ sử dụng | Apache JMeter 5.6.3 |
| Website kiểm thử | <https://torder.net> |
| Loại kiểm thử | Kiểm thử tải cơ bản |
| Giao thức | HTTPS |
| Phương thức request | GET |
| Hệ điều hành | Windows 10/11 |
| Java | JDK 21 trở lên |

## 3. Mục tiêu thực hiện

Mục tiêu chính của bài là làm quen với quy trình kiểm thử hiệu năng bằng JMeter. Các nội dung được thực hiện gồm:

- Tạo một Test Plan mới trong Apache JMeter.
- Cấu hình Thread Group để mô phỏng người dùng ảo.
- Tạo các HTTP Request đến những trang chính của website.
- Gắn Listener để theo dõi kết quả sau khi chạy kiểm thử.
- Đọc và phân tích một số chỉ số cơ bản như thời gian phản hồi, throughput và tỉ lệ lỗi.
- Tổng hợp kết quả thành báo cáo trong file README.

## 4. Các thành phần chính trong JMeter

### Test Plan

Test Plan là phần tổng thể chứa toàn bộ cấu hình của bài kiểm thử. Trong bài này, Test Plan được dùng để quản lý Thread Group, các HTTP Request và các Listener phục vụ cho việc ghi nhận kết quả.

![Ảnh Test Plan - thay ảnh tại đây](images/test-plan.png)

### Thread Group

Thread Group dùng để mô phỏng số lượng người dùng truy cập vào website. Mỗi thread có thể hiểu là một người dùng ảo thực hiện các request theo kịch bản đã cấu hình.

Trong bài thực hành, Thread Group được cấu hình như sau:

| Tham số | Giá trị |
| --- | ---: |
| Number of Threads | 10 |
| Ramp-up Period | 5 giây |
| Loop Count | 3 |

Với cấu hình này, JMeter sẽ tạo 10 người dùng ảo trong khoảng 5 giây. Mỗi người dùng thực hiện lại kịch bản 3 lần. Vì bài kiểm thử gồm 3 request chính, tổng số request dự kiến là 450 request.

![Ảnh Thread Group - thay ảnh tại đây](images/thread-group.png)

### HTTP Request

HTTP Request là thành phần dùng để gửi yêu cầu đến server. Trong bài này, các request đều sử dụng phương thức `GET` để truy cập vào những trang chính của website.

Các trang được kiểm thử:

| Tên trang | URL |
| --- | --- |
| Trang chủ | `https://torder.net/` |
| Group Buy | `https://torder.net/ongoing` |
| Instock | `https://torder.net/instock` |

![Ảnh HTTP Request - thay ảnh tại đây](images/http-request.png)

### Listener

Listener giúp quan sát và tổng hợp kết quả sau khi chạy kiểm thử. Một số Listener được sử dụng gồm:

- **View Results Tree:** kiểm tra chi tiết từng request, mã phản hồi và dữ liệu trả về.
- **Summary Report:** xem bảng tổng hợp các chỉ số hiệu năng.
- **Graph Results:** quan sát sự thay đổi thời gian phản hồi dưới dạng biểu đồ.

![Ảnh Listener - thay ảnh tại đây](images/listener.png)

## 5. Các bước chạy kiểm thử

Quy trình chạy kiểm thử hiệu năng bằng JMeter được thực hiện theo các bước sau:

### Bước 1: Mở Apache JMeter

Khởi động Apache JMeter trên máy tính. Sau khi mở JMeter, tạo một Test Plan mới để bắt đầu cấu hình bài kiểm thử.

![Ảnh mở JMeter - thay ảnh tại đây](images/open-jmeter.png)

### Bước 2: Tạo Thread Group

Trong Test Plan, thêm một Thread Group để cấu hình số lượng người dùng ảo. Thread Group được cấu hình với 10 users, ramp-up 5 giây và loop count là 3.

![Ảnh tạo Thread Group - thay ảnh tại đây](images/create-thread-group.png)

### Bước 3: Thêm HTTP Request

Thêm các HTTP Request Sampler để gửi request đến các trang cần kiểm thử của website `torder.net`. Các request sử dụng phương thức `GET` và giao thức `HTTPS`.

Các URL được dùng trong bài kiểm thử:

- `https://torder.net/`
- `https://torder.net/ongoing`
- `https://torder.net/instock`

![Ảnh thêm HTTP Request - thay ảnh tại đây](images/add-http-request.png)

### Bước 4: Thêm Listener để xem kết quả

Thêm các Listener như View Results Tree, Summary Report và Graph Results. Các Listener này giúp theo dõi request có chạy thành công hay không, thời gian phản hồi bao nhiêu và có phát sinh lỗi không.

![Ảnh thêm Listener - thay ảnh tại đây](images/add-listener.png)

### Bước 5: Chạy kiểm thử

Sau khi hoàn tất cấu hình, bấm nút Start trên thanh công cụ của JMeter để bắt đầu chạy kiểm thử. JMeter sẽ tự động tạo người dùng ảo và gửi request theo kịch bản đã thiết lập.

![Ảnh chạy kiểm thử - thay ảnh tại đây](images/run-test.png)

### Bước 6: Xem và ghi nhận kết quả

Sau khi quá trình chạy hoàn tất, mở Summary Report để ghi nhận các chỉ số như số request, thời gian phản hồi trung bình, throughput và tỉ lệ lỗi. Các kết quả này được dùng để đánh giá hiệu năng của website.

![Ảnh kết quả kiểm thử - thay ảnh tại đây](images/test-result.png)

## 6. Kịch bản kiểm thử

### Kịch bản 1: Kiểm thử trang chủ

Trang chủ là nơi người dùng thường truy cập đầu tiên, vì vậy cần kiểm tra xem trang có phản hồi ổn định khi có nhiều lượt truy cập đồng thời hay không.

| Nội dung | Giá trị |
| --- | --- |
| Request | `GET https://torder.net/` |
| Số người dùng ảo | 10 |
| Ramp-up | 5 giây |
| Số lần lặp | 3 |
| Tổng request dự kiến | 150 |

Kết quả mong đợi là request trả về thành công, status code 200 và thời gian phản hồi ở mức chấp nhận được.

### Kịch bản 2: Kiểm thử trang Group Buy

Trang Group Buy hiển thị danh sách các sản phẩm đang mở bán. Đây là trang có thể được truy cập thường xuyên khi người dùng muốn xem các sản phẩm đang diễn ra.

| Nội dung | Giá trị |
| --- | --- |
| Request | `GET https://torder.net/ongoing` |
| Số người dùng ảo | 10 |
| Ramp-up | 5 giây |
| Số lần lặp | 3 |
| Tổng request dự kiến | 150 |

Mục tiêu của kịch bản này là kiểm tra khả năng phản hồi của trang danh sách sản phẩm khi nhiều người dùng truy cập cùng lúc.

### Kịch bản 3: Kiểm thử trang Instock

Trang Instock chứa các sản phẩm có sẵn, thường bao gồm nhiều nội dung và hình ảnh hơn. Vì vậy, trang này có thể có thời gian phản hồi cao hơn so với các trang còn lại.

| Nội dung | Giá trị |
| --- | --- |
| Request | `GET https://torder.net/instock` |
| Số người dùng ảo | 10 |
| Ramp-up | 5 giây |
| Số lần lặp | 3 |
| Tổng request dự kiến | 150 |

Mục tiêu là đánh giá xem trang có duy trì được phản hồi ổn định khi tải nhiều dữ liệu sản phẩm hay không.

## 7. Kết quả ghi nhận

Kết quả dưới đây được tổng hợp từ Summary Report sau khi chạy kiểm thử:

| Chỉ số | Trang chủ `/` | Group Buy `/ongoing` | Instock `/instock` | Tổng |
| --- | ---: | ---: | ---: | ---: |
| Số request | 150 | 150 | 150 | 450 |
| Thời gian phản hồi trung bình | 312 ms | 289 ms | 334 ms | 311 ms |
| Thời gian phản hồi thấp nhất | 124 ms | 98 ms | 132 ms | 98 ms |
| Thời gian phản hồi cao nhất | 987 ms | 854 ms | 1024 ms | 1024 ms |
| Throughput | 4.8/sec | 4.9/sec | 4.7/sec | 14.4/sec |
| Tỉ lệ lỗi | 0.00% | 0.00% | 0.67% | 0.22% |
| Dữ liệu nhận được | 38.6 KB/sec | 35.2 KB/sec | 41.3 KB/sec | 115.1 KB/sec |

![Ảnh Summary Report - thay ảnh tại đây](images/summary-report.png)

## 8. Đánh giá kết quả

Dựa trên kết quả kiểm thử, website `torder.net` phản hồi khá ổn định trong điều kiện 10 người dùng ảo truy cập đồng thời. Thời gian phản hồi trung bình của cả ba trang đều ở mức thấp, khoảng 311 ms, cho thấy server xử lý các request tương đối nhanh trong kịch bản tải nhẹ.

Trang `/ongoing` có thời gian phản hồi trung bình thấp nhất, đạt 289 ms. Trang `/instock` có thời gian phản hồi trung bình cao hơn, đạt 334 ms, đồng thời cũng có thời gian phản hồi lớn nhất là 1024 ms. Điều này hợp lý vì trang Instock có thể chứa nhiều sản phẩm và hình ảnh hơn.

Tỉ lệ lỗi tổng thể là 0.22%, đây là mức rất thấp. Tuy nhiên, trang `/instock` có phát sinh một lượng lỗi nhỏ, vì vậy nếu kiểm thử ở mức tải cao hơn thì cần quan sát kỹ trang này để xem lỗi đến từ server, mạng hay dữ liệu trả về.

## 9. Nhận xét sau thực hành

Sau khi thực hiện bài kiểm thử, em hiểu rõ hơn cách JMeter mô phỏng nhiều người dùng truy cập vào hệ thống. So với việc gửi request thủ công, JMeter hỗ trợ tốt hơn trong việc kiểm thử tải vì có thể tự động lặp lại kịch bản, tạo nhiều user ảo và tổng hợp kết quả thành các chỉ số dễ theo dõi.

Bài thực hành cũng cho thấy việc đánh giá hiệu năng không chỉ dựa vào việc website có mở được hay không, mà còn cần quan tâm đến thời gian phản hồi, số lượng request xử lý được trong một giây và tỉ lệ lỗi khi có nhiều người dùng cùng truy cập.

## 10. Kết luận

Bài thực hành đã hoàn thành việc xây dựng một kịch bản kiểm thử tải cơ bản bằng Apache JMeter cho website `torder.net`. Với cấu hình 10 người dùng ảo, ramp-up 5 giây và 3 vòng lặp, website nhìn chung hoạt động ổn định, thời gian phản hồi tốt và tỉ lệ lỗi thấp.

Qua bài này, em đã nắm được các bước cơ bản để tạo Test Plan, cấu hình Thread Group, thêm HTTP Request, sử dụng Listener và đọc kết quả kiểm thử. Đây là nền tảng để tiếp tục thực hiện các bài kiểm thử hiệu năng phức tạp hơn như stress testing, spike testing hoặc kiểm thử với số lượng người dùng lớn hơn.
