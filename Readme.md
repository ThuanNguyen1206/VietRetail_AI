
# VietRetail AI

**Hệ thống dự báo nhu cầu và hỗ trợ quyết định tồn kho cho doanh nghiệp thời trang Việt Nam bằng Explainable AI**

## 1. Giới thiệu dự án

VietRetail AI là dự án khoa học dữ liệu hướng đến xây dựng một hệ thống hỗ trợ doanh nghiệp bán lẻ dự báo nhu cầu, giải thích kết quả dự báo và hỗ trợ ra quyết định liên quan đến hàng tồn kho.

Dự án kết hợp ba thành phần chính:

- **Demand Forecasting:** Dự báo doanh số của từng sản phẩm tại từng cửa hàng trong 28 ngày tiếp theo.
- **Explainable AI (XAI):** Giải thích những đặc trưng đóng góp vào kết quả dự báo ở cấp độ tổng thể và từng trường hợp cụ thể.
- **Inventory Decision Support:** Sử dụng kết quả dự báo kết hợp với các tham số tồn kho để mô phỏng điểm đặt hàng, tồn kho an toàn và lượng hàng cần bổ sung.

Dự án được phát triển theo quy trình khoa học dữ liệu, từ khám phá dữ liệu, tiền xử lý, xây dựng mô hình, đánh giá, giải thích kết quả đến mô phỏng tồn kho và xây dựng giao diện ứng dụng.

### Bối cảnh sử dụng dữ liệu

Dự án sử dụng bộ dữ liệu **M5 Forecasting Accuracy**, ghi nhận doanh số bán lẻ của Walmart tại Mỹ. Đây không phải dữ liệu trực tiếp từ các doanh nghiệp thời trang Việt Nam.

M5 được sử dụng làm dữ liệu nền tảng để phát triển và đánh giá phương pháp. Bối cảnh thời trang Việt Nam được dùng để minh họa cách ứng dụng thông qua các giả định được công bố rõ ràng.

Do đó, kết quả của dự án không được xem là bằng chứng đã xác thực hiệu quả kinh doanh tại các doanh nghiệp thời trang Việt Nam.

---

## 2. Mục tiêu dự án

### 2.1. Mục tiêu tổng quát

Xây dựng một nguyên mẫu hệ thống dự báo doanh số có khả năng giải thích và hỗ trợ mô phỏng quyết định tồn kho, từ đó minh họa cách ứng dụng khoa học dữ liệu vào hoạt động quản lý hàng hóa của doanh nghiệp bán lẻ.

### 2.2. Mục tiêu cụ thể

- Khám phá và trực quan hóa dữ liệu bán hàng để hiểu các đặc điểm về doanh số, thời gian, giá bán và sự kiện.
- Tiền xử lý dữ liệu và xây dựng các đặc trưng phục vụ bài toán dự báo chuỗi thời gian.
- Xây dựng và so sánh các mô hình dự báo doanh số.
- Đánh giá hiệu quả dự báo bằng các chỉ số WAPE, MAE và RMSE.
- Áp dụng Explainable AI để giải thích kết quả dự báo.
- Xây dựng mô-đun mô phỏng quyết định tồn kho dựa trên dự báo và các tham số đầu vào.
- Phát triển giao diện Streamlit để người dùng tương tác với kết quả dự báo, phần giải thích và khuyến nghị tồn kho.
- Đánh giá giới hạn của dữ liệu, mô hình và các giả định trong quá trình mô phỏng.

### 2.3. Câu hỏi nghiên cứu

1. Các đặc điểm về lịch, lịch sử bán hàng, giá bán và sự kiện liên quan như thế nào đến doanh số quan sát được?
2. Mô hình nào cho kết quả dự báo doanh số trong 28 ngày tốt hơn trên giai đoạn kiểm thử đã xác định?
3. Những đặc trưng nào đóng góp đáng kể vào kết quả dự báo của mô hình?
4. Làm thế nào để chuyển kết quả dự báo thành thông tin hỗ trợ quyết định đặt hàng và bổ sung hàng tồn kho?
5. Các giả định về thời gian giao hàng, tồn kho hiện tại và mức phục vụ ảnh hưởng như thế nào đến kết quả mô phỏng tồn kho?

---

## 3. Phạm vi dự án

### 3.1. Phạm vi thực hiện

Dự án tập trung vào các nội dung sau:

1. Khám phá dữ liệu và trực quan hóa dữ liệu (EDA).
2. Tiền xử lý dữ liệu và xây dựng đặc trưng.
3. Dự báo doanh số ở cấp độ sản phẩm và cửa hàng.
4. Dự báo trong khoảng thời gian 28 ngày.
5. Xây dựng và so sánh các mô hình dự báo.
6. Giải thích kết quả bằng Explainable AI.
7. Mô phỏng điểm đặt hàng, tồn kho an toàn và lượng hàng cần bổ sung.
8. Xây dựng ứng dụng tương tác bằng Streamlit.
9. Kiểm thử, báo cáo kết quả và chuẩn bị trình diễn sản phẩm.

### 3.2. Ngoài phạm vi ban đầu

Các nội dung sau không thuộc phạm vi bắt buộc của phiên bản đầu tiên:

- Kết nối trực tiếp với hệ thống POS, ERP hoặc phần mềm quản lý kho của doanh nghiệp.
- Tự động tạo đơn hàng hoặc giao dịch với nhà cung cấp.
- Khẳng định mô hình đã được kiểm chứng trên dữ liệu doanh nghiệp thời trang Việt Nam.
- Tối ưu hóa toàn diện chuỗi cung ứng khi chưa có đầy đủ dữ liệu chi phí và các ràng buộc vận hành.
- Triển khai ứng dụng lên Internet hoặc máy chủ công cộng.

---

## 4. Mô tả dữ liệu

### 4.1. Nguồn dữ liệu

Dự án sử dụng bộ dữ liệu **M5 Forecasting Accuracy** từ cuộc thi M5 Forecasting trên Kaggle.

Nguồn dữ liệu:

- [M5 Forecasting Accuracy - Kaggle](https://www.kaggle.com/competitions/m5-forecasting-accuracy)

Bộ dữ liệu gồm năm tệp CSV chính.

| Tệp dữ liệu | Mô tả |
|---|---|
| `calendar.csv` | Chứa thông tin ngày, thứ trong tuần, tháng, năm, tuần và các sự kiện lịch |
| `sales_train_validation.csv` | Chứa doanh số lịch sử theo sản phẩm và cửa hàng, được sử dụng trong phân tích và huấn luyện |
| `sales_train_evaluation.csv` | Chứa dữ liệu doanh số phục vụ thiết lập evaluation của M5 |
| `sell_prices.csv` | Chứa giá bán theo sản phẩm, cửa hàng và tuần |
| `sample_submission.csv` | Cung cấp cấu trúc mẫu cho đầu ra dự báo |

### 4.2. Vai trò của từng tệp

- `calendar.csv` hỗ trợ phân tích xu hướng theo thời gian và tạo đặc trưng lịch.
- `sales_train_validation.csv` cung cấp dữ liệu doanh số lịch sử để khám phá và xây dựng mô hình.
- `sales_train_evaluation.csv` được sử dụng theo đúng mục đích evaluation đã xác định của bộ dữ liệu. Cần kiểm tra các khoảng thời gian và tránh sử dụng dữ liệu tương lai làm đầu vào huấn luyện.
- `sell_prices.csv` cung cấp thông tin giá bán để phân tích và xây dựng đặc trưng khi phù hợp.
- `sample_submission.csv` giúp tham khảo cấu trúc đầu ra theo định dạng cuộc thi.

### 4.3. Chiến lược sử dụng dữ liệu

Do bộ dữ liệu M5 có quy mô lớn, dự án sẽ bắt đầu bằng một tập con đại diện để phát triển và kiểm tra quy trình.

Sau khi quy trình hoạt động ổn định, nhóm sẽ đánh giá khả năng mở rộng sang nhiều chuỗi sản phẩm–cửa hàng hơn dựa trên thời gian chạy, bộ nhớ và tài nguyên máy tính.

Việc lựa chọn tập con cần có tiêu chí rõ ràng và được ghi lại để bảo đảm tính minh bạch. Không lựa chọn dữ liệu chỉ vì tập con đó tạo ra kết quả mô hình thuận lợi.

### 4.4. Giới hạn dữ liệu

Bộ dữ liệu M5 chủ yếu cung cấp thông tin doanh số bán ra, không có đầy đủ dữ liệu về:

- Tồn kho thực tế tại từng thời điểm.
- Số lượng hàng đang vận chuyển.
- Thời gian giao hàng thực tế từ nhà cung cấp.
- Chi phí đặt hàng và chi phí lưu kho.
- Chi phí thiếu hàng hoặc mất doanh thu do hết hàng.
- Các quy tắc bổ sung hàng đang được doanh nghiệp áp dụng.

Vì vậy, mô-đun hỗ trợ tồn kho sẽ sử dụng các tham số do người dùng nhập hoặc các giả định mô phỏng được công bố rõ ràng.

---

## 5. Quy trình thực hiện dự án

Dự án được chia thành bảy giai đoạn chính.

### Giai đoạn 1: Thiết kế và kiểm tra dữ liệu

- Kiểm tra cấu trúc và kiểu dữ liệu.
- Kiểm tra dữ liệu thiếu và dữ liệu trùng lặp.
- Xác định đơn vị phân tích và mục tiêu dự báo.
- Xác định thời gian huấn luyện, validation và kiểm thử.
- Thiết kế quy trình đánh giá mô hình.

**Đầu ra:** Mô tả dữ liệu, kế hoạch đánh giá và tài liệu thiết kế.

### Giai đoạn 2: Khám phá và tiền xử lý dữ liệu

- Phân tích doanh số theo ngày, tuần, tháng, sản phẩm và cửa hàng.
- Khám phá ảnh hưởng của giá bán và các đặc điểm lịch.
- Trực quan hóa xu hướng và các đặc điểm nổi bật của doanh số.
- Tiền xử lý dữ liệu và xây dựng các đặc trưng.
- Kiểm tra khả năng rò rỉ dữ liệu tương lai.

**Đầu ra:** Notebook EDA và quy trình tiền xử lý dữ liệu.

### Giai đoạn 3: Xây dựng mô hình dự báo

- Xây dựng mô hình baseline.
- Xem xét mô hình thống kê nếu phù hợp với dữ liệu và tài nguyên.
- Huấn luyện LightGBM.
- Huấn luyện XGBoost.
- Đánh giá và so sánh các mô hình trên cùng giai đoạn kiểm thử.
- Lựa chọn mô hình phù hợp dựa trên độ chính xác và chi phí tính toán.

**Đầu ra:** Các mô hình thử nghiệm, bảng so sánh và dự báo 28 ngày.

### Giai đoạn 4: Explainable AI

- Xác định mô hình phù hợp để giải thích.
- Phân tích mức độ đóng góp của các đặc trưng trên toàn cục.
- Phân tích một số trường hợp dự báo cụ thể.
- Trực quan hóa và diễn giải kết quả giải thích.

**Đầu ra:** Biểu đồ XAI và phần phân tích khả năng giải thích của mô hình.

### Giai đoạn 5: Mô phỏng quyết định tồn kho

- Xác định các tham số tồn kho đầu vào.
- Ước tính nhu cầu trong thời gian giao hàng.
- Xây dựng quy tắc tính tồn kho an toàn và điểm đặt hàng.
- Xác định lượng hàng cần bổ sung theo chính sách đã chọn.
- Thử nghiệm các kịch bản với tham số khác nhau.

**Đầu ra:** Mô-đun mô phỏng và bảng khuyến nghị tồn kho.

### Giai đoạn 6: Phát triển giao diện Streamlit

- Hiển thị thông tin tổng quan và biểu đồ.
- Cho phép lựa chọn sản phẩm và cửa hàng.
- Hiển thị dự báo trong 28 ngày.
- Hiển thị kết quả giải thích mô hình.
- Cho phép nhập tham số tồn kho và xem khuyến nghị.

**Đầu ra:** Ứng dụng Streamlit chạy trên máy cá nhân.

### Giai đoạn 7: Kiểm thử và hoàn thiện

- Kiểm tra tính nhất quán giữa notebook và ứng dụng.
- Kiểm tra các trường hợp dữ liệu đầu vào không hợp lệ.
- Hoàn thiện hướng dẫn cài đặt và sử dụng.
- Tổng hợp kết quả, hạn chế và hướng phát triển.
- Chuẩn bị báo cáo và trình diễn đồ án.

**Đầu ra:** Sản phẩm hoàn chỉnh cùng tài liệu báo cáo.

---

## 6. Phương pháp dự báo doanh số

### 6.1. Đơn vị dự báo

Đơn vị dự báo là **một sản phẩm tại một cửa hàng**.

Với mỗi chuỗi sản phẩm–cửa hàng, mô hình dự kiến dự báo doanh số trong 28 ngày tiếp theo.

### 6.2. Các mô hình dự kiến

| Nhóm mô hình | Mô hình | Vai trò |
|---|---|---|
| Baseline | Seasonal Naive | Tạo mốc so sánh dựa trên tính mùa vụ |
| Thống kê | Chưa chốt | Bổ sung mô hình thống kê nếu khả thi |
| Machine Learning | LightGBM | Học mối quan hệ giữa đặc trưng và doanh số |
| Machine Learning | XGBoost | Mô hình boosting để so sánh hiệu năng |

Danh sách trên là kế hoạch thử nghiệm. Mô hình thống kê cụ thể và quy mô huấn luyện sẽ được quyết định sau khi kiểm tra dữ liệu và tài nguyên máy tính.

### 6.3. Đặc trưng dự kiến

Các nhóm đặc trưng có thể bao gồm:

- **Đặc trưng lịch:** thứ trong tuần, tháng, năm, tuần và các sự kiện.
- **Đặc trưng độ trễ:** doanh số trong những ngày trước đó.
- **Đặc trưng cửa sổ trượt:** trung bình và các thống kê doanh số trong những khoảng thời gian lịch sử.
- **Đặc trưng sản phẩm và cửa hàng:** mã sản phẩm, mã cửa hàng và các thuộc tính có sẵn.
- **Đặc trưng giá bán:** giá bán theo tuần và biến động giá có thể xác định tại thời điểm dự báo.

Tất cả đặc trưng phải được xây dựng theo nguyên tắc chỉ sử dụng thông tin có thể biết tại thời điểm phát hành dự báo. Các đặc trưng độ trễ và cửa sổ trượt cần được tính toán cẩn thận để tránh sử dụng dữ liệu tương lai.

### 6.4. Chia tập dữ liệu

Dữ liệu sẽ được chia theo thứ tự thời gian thành các tập huấn luyện, validation và kiểm thử.

Không sử dụng cách chia ngẫu nhiên thông thường nếu làm mất trật tự thời gian của bài toán. Các mô hình cần được đánh giá trên cùng giai đoạn kiểm thử để bảo đảm tính công bằng khi so sánh.

---

## 7. Đánh giá mô hình

Dự án sử dụng ba chỉ số chính:

### 7.1. WAPE

WAPE (Weighted Absolute Percentage Error) được ưu tiên để đánh giá sai số tuyệt đối tương đối trên tổng doanh số.

WAPE có thể được biểu diễn như sau:

\[
WAPE = \frac{\sum_i |y_i - \hat{y}_i|}{\sum_i |y_i|} \times 100\%
\]

Trong đó:

- \(y_i\) là doanh số thực tế.
- \(\hat{y}_i\) là doanh số dự báo.

WAPE càng thấp thường thể hiện sai số tổng thể càng nhỏ. Nếu tổng doanh số thực tế bằng 0, chỉ số không xác định; trường hợp này phải được xử lý và ghi rõ trong báo cáo.

### 7.2. MAE

MAE (Mean Absolute Error) đo sai số tuyệt đối trung bình giữa doanh số thực tế và doanh số dự báo.

MAE càng thấp thì sai số tuyệt đối trung bình càng nhỏ.

### 7.3. RMSE

RMSE (Root Mean Squared Error) tính căn bậc hai của sai số bình phương trung bình. Chỉ số này nhạy hơn với các sai số lớn.

### 7.4. Nguyên tắc đánh giá

- Ưu tiên WAPE khi so sánh sai số tổng hợp.
- Sử dụng MAE và RMSE làm chỉ số bổ sung.
- Đánh giá trên cùng khoảng thời gian và cùng phạm vi dữ liệu.
- Ghi nhận thời gian huấn luyện và tài nguyên sử dụng khi cần thiết.
- Không lựa chọn mô hình chỉ dựa trên kết quả tập huấn luyện.
- Nêu rõ cách tổng hợp chỉ số khi có nhiều chuỗi sản phẩm–cửa hàng.

---

## 8. Explainable AI

Explainable AI được sử dụng để hỗ trợ người dùng hiểu các yếu tố đóng góp vào kết quả dự báo.

### 8.1. Giải thích toàn cục

Phần giải thích toàn cục tập trung vào xu hướng đóng góp của các đặc trưng trên một tập dữ liệu được chọn, chẳng hạn:

- Các đặc trưng quan trọng nhất đối với mô hình.
- Vai trò của lịch sử doanh số và các đặc trưng lịch.
- Đóng góp của giá bán hoặc sự kiện khi mô hình có sử dụng các đặc trưng này.

### 8.2. Giải thích cục bộ

Phần giải thích cục bộ tập trung vào một trường hợp cụ thể, chẳng hạn một sản phẩm tại một cửa hàng:

- Hiển thị dự báo trong 28 ngày.
- Trình bày các đặc trưng đóng góp đáng kể vào kết quả dự báo.
- Giải thích chiều hướng đóng góp theo cách phù hợp với phương pháp được sử dụng.

### 8.3. Phương pháp dự kiến

SHAP là phương pháp được cân nhắc cho các mô hình phù hợp, đặc biệt là mô hình boosting.

Do dữ liệu có quy mô lớn, việc giải thích sẽ được thực hiện trên tập dữ liệu hoặc các trường hợp đại diện khi cần thiết để bảo đảm thời gian tính toán hợp lý.

**Lưu ý:** Mức độ đóng góp của một đặc trưng vào dự báo không đồng nghĩa với quan hệ nhân quả. Kết quả XAI cần được diễn giải trong phạm vi dữ liệu và mô hình đã sử dụng.

---

## 9. Mô phỏng hỗ trợ quyết định tồn kho

### 9.1. Mục tiêu

Mô-đun tồn kho chuyển kết quả dự báo thành thông tin hỗ trợ quyết định như:

- Ước tính nhu cầu trong thời gian giao hàng.
- Xác định điểm đặt hàng.
- Ước tính tồn kho an toàn.
- Đề xuất lượng hàng cần bổ sung.
- Cảnh báo các trường hợp có nguy cơ thiếu hàng theo giả định mô phỏng.

### 9.2. Tham số đầu vào

Các tham số dự kiến gồm:

- Sản phẩm và cửa hàng cần phân tích.
- Tồn kho hiện tại.
- Số lượng hàng đang về.
- Thời gian giao hàng dự kiến.
- Mức phục vụ mục tiêu hoặc tham số phục vụ tính tồn kho an toàn.
- Chính sách đặt hàng và quy tắc làm tròn số lượng.

Các thông tin không có sẵn trong M5 phải được người dùng nhập hoặc được đánh dấu rõ là giả định.

### 9.3. Logic mô phỏng dự kiến

1. Lấy dự báo doanh số theo ngày.
2. Ước tính nhu cầu trong thời gian giao hàng.
3. Tính tồn kho an toàn theo chính sách và giả định đã chọn.
4. Xác định điểm đặt hàng.
5. So sánh vị thế tồn kho hiện tại với điểm đặt hàng.
6. Đưa ra cảnh báo và lượng hàng bổ sung đề xuất.

Một dạng công thức điểm đặt hàng có thể được xem xét:

**Điểm đặt hàng = Nhu cầu dự kiến trong thời gian giao hàng + Tồn kho an toàn**

Lượng hàng bổ sung cần tính đến tồn kho hiện có, hàng đang về và chính sách bổ sung hàng đã lựa chọn. Công thức cụ thể sẽ được chốt trong quá trình triển khai mô-đun.

### 9.4. Giới hạn mô phỏng

M5 không cung cấp đầy đủ dữ liệu tồn kho thực tế, hàng đang về, thời gian giao hàng hoặc chi phí vận hành. Do đó, khuyến nghị được tạo ra là kết quả mô phỏng dựa trên các tham số đầu vào, không phải đơn đặt hàng thực tế và không thay thế hệ thống quản lý kho.

---

## 10. Thiết kế ứng dụng Streamlit

Ứng dụng dự kiến gồm các khu vực chức năng sau:

### 10.1. Tổng quan

- Hiển thị các thông tin tổng quan về dữ liệu.
- Trực quan hóa xu hướng doanh số.
- Trình bày một số kết quả phân tích nổi bật.

### 10.2. Dự báo doanh số

- Cho phép chọn sản phẩm và cửa hàng.
- Hiển thị dự báo trong 28 ngày tiếp theo.
- Trực quan hóa dữ liệu lịch sử và dự báo.
- Hiển thị thông tin về mô hình và các chỉ số đánh giá.

### 10.3. Giải thích mô hình

- Hiển thị các đặc trưng quan trọng trên toàn cục.
- Giải thích một trường hợp dự báo cụ thể.
- Cung cấp biểu đồ và nội dung diễn giải.

### 10.4. Mô phỏng tồn kho

- Cho phép nhập các tham số tồn kho.
- Hiển thị nhu cầu dự kiến trong thời gian giao hàng.
- Trình bày điểm đặt hàng và lượng hàng bổ sung đề xuất.
- Cho phép thay đổi giả định để so sánh các kịch bản.

Ứng dụng ban đầu được thiết kế để chạy cục bộ. Việc triển khai trực tuyến sẽ được xem xét sau nếu thời gian và điều kiện cho phép.

---

## 11. Công nghệ dự kiến

| Công nghệ | Mục đích |
|---|---|
| Python | Ngôn ngữ lập trình chính |
| pandas, NumPy | Xử lý và biến đổi dữ liệu |
| Matplotlib, Seaborn hoặc Plotly | Trực quan hóa dữ liệu |
| scikit-learn | Tiền xử lý, đánh giá và các tiện ích Machine Learning |
| LightGBM | Xây dựng mô hình boosting |
| XGBoost | Xây dựng mô hình boosting để so sánh |
| Thư viện thống kê phù hợp | Thử nghiệm mô hình thống kê nếu khả thi |
| SHAP | Giải thích mô hình |
| Jupyter Notebook | Phân tích dữ liệu và thử nghiệm mô hình |
| Streamlit | Xây dựng giao diện tương tác |
| Git | Quản lý phiên bản và phối hợp nhóm |

Phiên bản cụ thể của các thư viện sẽ được chốt sau khi kiểm tra môi trường Python trên máy tính. Chỉ cài đặt các thư viện cần thiết cho từng giai đoạn.

---

## 12. Cấu trúc thư mục dự kiến

```text
VietRetail-AI/
├── data/
│   ├── raw/
│   │   ├── calendar.csv
│   │   ├── sales_train_validation.csv
│   │   ├── sales_train_evaluation.csv
│   │   ├── sell_prices.csv
│   │   └── sample_submission.csv
│   └── processed/
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_preprocessing_features.ipynb
│   ├── 03_model_experiments.ipynb
│   ├── 04_model_evaluation.ipynb
│   ├── 05_explainable_ai.ipynb
│   └── 06_inventory_simulation.ipynb
├── src/
│   ├── data/
│   ├── features/
│   ├── forecasting/
│   ├── explainability/
│   └── inventory/
├── app/
│   └── streamlit_app.py
├── models/
├── reports/
├── tests/
├── requirements.txt
├── .gitignore
└── README.md
```

Đây là cấu trúc mục tiêu. Có thể điều chỉnh trong quá trình triển khai nhưng cần duy trì sự phân tách hợp lý giữa dữ liệu, notebook, mã nguồn, mô hình, ứng dụng và báo cáo.

Không nên đưa dữ liệu M5 dung lượng lớn hoặc các tệp mô hình không cần thiết lên Git. Cần cấu hình `.gitignore` phù hợp.

---

## 13. Phân công công việc nhóm

Nhóm dự án gồm ba thành viên. Phân công dự kiến như sau:

| Thành viên | Trách nhiệm chính | Đầu ra dự kiến |
|---|---|---|
| Thành viên 1 | Khám phá dữ liệu, tiền xử lý và xây dựng đặc trưng | Notebook EDA và pipeline dữ liệu |
| Thành viên 2 | Xây dựng, đánh giá mô hình dự báo và thực hiện XAI | Mô hình, bảng đánh giá và kết quả giải thích |
| Thành viên 3 | Mô phỏng tồn kho, xây dựng Streamlit và tích hợp hệ thống | Mô-đun tồn kho và ứng dụng tương tác |

Cả ba thành viên cùng tham gia thống nhất thiết kế, kiểm tra kết quả, hoàn thiện báo cáo và chuẩn bị trình diễn. Phân công có thể điều chỉnh theo năng lực thành viên và yêu cầu của giảng viên.

---

## 14. Lộ trình triển khai

Thời hạn hoàn thành dự án chưa được xác định. Vì vậy, lộ trình được chia theo các mốc đầu ra thay vì ngày hoàn thành cố định.

| Mốc | Nội dung | Đầu ra |
|---|---|---|
| M1 | Thiết kế và kiểm tra dữ liệu | Mô tả dữ liệu và kế hoạch đánh giá |
| M2 | EDA và tiền xử lý | Notebook EDA và pipeline dữ liệu |
| M3 | Xây dựng mô hình | Kết quả dự báo và bảng so sánh |
| M4 | Explainable AI | Biểu đồ và phân tích XAI |
| M5 | Mô phỏng tồn kho | Mô-đun và bảng khuyến nghị |
| M6 | Xây dựng giao diện | Ứng dụng Streamlit |
| M7 | Kiểm thử và báo cáo | Sản phẩm hoàn thiện và tài liệu trình bày |

Chỉ chuyển sang giai đoạn tiếp theo khi đầu ra của giai đoạn trước đã được kiểm tra. Nếu quy mô dữ liệu vượt quá tài nguyên máy tính, nhóm cần điều chỉnh phạm vi một cách có kiểm soát và ghi nhận rõ giới hạn.

---

## 15. Tiêu chí đánh giá mức độ hoàn thành

- [ ] Dữ liệu được kiểm tra và notebook EDA có thể chạy lại.
- [ ] Có quy trình tiền xử lý và xây dựng đặc trưng.
- [ ] Có phương pháp chia tập theo thời gian và hạn chế rò rỉ dữ liệu.
- [ ] Có baseline và kết quả so sánh các mô hình khả thi.
- [ ] Có kết quả WAPE, MAE và RMSE trên cùng giai đoạn kiểm thử.
- [ ] Có dự báo 28 ngày ở cấp sản phẩm–cửa hàng trong phạm vi đã xác định.
- [ ] Có giải thích toàn cục và cục bộ cho mô hình phù hợp.
- [ ] Có mô phỏng điểm đặt hàng và lượng hàng bổ sung với các giả định được công bố.
- [ ] Có giao diện Streamlit trình bày dự báo, XAI và kết quả mô phỏng.
- [ ] Có hướng dẫn cài đặt, chạy ứng dụng và mô tả giới hạn.
- [ ] Có báo cáo tổng kết và tài liệu phục vụ trình bày đồ án.

---

## 16. Rủi ro và hạn chế

### Khác biệt giữa dữ liệu và bối cảnh ứng dụng

Dữ liệu được lấy từ hoạt động bán lẻ tại Mỹ, không đại diện trực tiếp cho doanh nghiệp thời trang Việt Nam. Việc chuyển giao kết quả sang bối cảnh Việt Nam cần được kiểm chứng bằng dữ liệu thực tế.

### Thiếu thông tin tồn kho

Không có đủ thông tin về tồn kho thực tế, hàng đang về và thời gian giao hàng. Mô-đun tồn kho vì vậy phải sử dụng tham số do người dùng nhập hoặc giả định mô phỏng.

### Doanh số không hoàn toàn phản ánh nhu cầu

Nếu sản phẩm hết hàng, doanh số ghi nhận có thể thấp hơn nhu cầu thực tế. Điều này có thể ảnh hưởng đến khả năng học và dự báo nhu cầu.

### Tài nguyên tính toán

Huấn luyện và giải thích mô hình trên toàn bộ các chuỗi sản phẩm–cửa hàng có thể cần nhiều bộ nhớ và thời gian. Nhóm sẽ bắt đầu với tập con đại diện và mở rộng khi phù hợp.

### Sai số dự báo

Không có mô hình nào bảo đảm dự báo chính xác trong mọi tình huống. Hiệu quả mô hình phụ thuộc dữ liệu, giai đoạn đánh giá và đặc điểm từng chuỗi.

### Giới hạn của XAI

Giải thích mô hình phản ánh cách mô hình sử dụng các đặc trưng, không chứng minh quan hệ nhân quả.

### Giới hạn của mô phỏng tồn kho

Kết quả phụ thuộc vào giả định về tồn kho, thời gian giao hàng, mức phục vụ và chính sách đặt hàng. Khuyến nghị chỉ mang tính hỗ trợ quyết định trong phạm vi mô phỏng.

---

## 17. Hướng dẫn cài đặt và sử dụng

Các phiên bản thư viện và lệnh chạy cụ thể sẽ được cập nhật sau khi nhóm chốt môi trường phát triển.

Quy trình sử dụng dự kiến:

1. Cài đặt Python và tạo môi trường làm việc phù hợp.
2. Cài các thư viện cần thiết từ `requirements.txt`.
3. Đặt các tệp dữ liệu M5 vào thư mục dữ liệu theo cấu trúc dự án.
4. Chạy notebook theo thứ tự từ EDA, tiền xử lý đến mô hình hóa.
5. Lưu mô hình và các kết quả cần thiết để ứng dụng sử dụng.
6. Khởi chạy ứng dụng Streamlit từ thư mục dự án.

Khi hoàn thiện, mục này sẽ được bổ sung các lệnh cài đặt, lệnh chạy ứng dụng và hướng dẫn cấu hình đường dẫn dữ liệu cụ thể.

---

## 18. Hướng phát triển

Nếu có thêm thời gian và dữ liệu phù hợp, dự án có thể được mở rộng theo các hướng:

- Thử nghiệm thêm mô hình chuỗi thời gian hoặc mô hình phân cấp.
- Đánh giá theo nhiều giai đoạn thời gian để kiểm tra độ ổn định.
- Bổ sung dữ liệu tồn kho, thời gian giao hàng và chi phí vận hành thực tế.
- So sánh nhiều chính sách bổ sung hàng theo các kịch bản.
- Bổ sung kiểm tra độ bất định của dự báo nếu điều kiện cho phép.
- Kiểm chứng phương pháp trên dữ liệu của doanh nghiệp thời trang Việt Nam.
- Triển khai ứng dụng lên môi trường trực tuyến nếu có nhu cầu và đủ điều kiện.

---

## 19. Kết luận

VietRetail AI hướng đến xây dựng một nguyên mẫu khoa học dữ liệu kết hợp dự báo doanh số, Explainable AI và mô phỏng quyết định tồn kho. Dự án ưu tiên quy trình có thể đánh giá, giải thích và vận hành trong giới hạn tài nguyên của nhóm.

M5 Forecasting Accuracy là nền tảng để phát triển và đánh giá phương pháp. Các tình huống thời trang Việt Nam chỉ mang tính minh họa cho đến khi có dữ liệu thực tế phù hợp và được kiểm chứng.

---

## 20. Trạng thái hiện tại

Các thông tin đã thống nhất:

- [x] Nguồn dữ liệu M5 Forecasting Accuracy.
- [x] Dự báo 28 ngày.
- [x] Đơn vị dự báo: sản phẩm × cửa hàng.
- [x] So sánh baseline, LightGBM và XGBoost; xem xét thêm mô hình thống kê nếu khả thi.
- [x] Đánh giá bằng WAPE, MAE và RMSE.
- [x] Explainable AI ở cấp độ toàn cục và cục bộ.
- [x] Mô phỏng hỗ trợ quyết định tồn kho.
- [x] Notebook cho phân tích và phát triển.
- [x] Streamlit cho giao diện tương tác.
- [x] Triển khai cục bộ trong giai đoạn đầu.

Các nội dung cần chốt trong quá trình thực hiện:

- Mô hình thống kê cụ thể có được đưa vào thử nghiệm hay không.
- Quy mô tập dữ liệu dùng trong các vòng thử nghiệm và đánh giá cuối cùng.
- Tham số và chính sách cụ thể của mô phỏng tồn kho.
- Phiên bản thư viện, lệnh cài đặt và lệnh chạy ứng dụng.
- Thời hạn và lịch làm việc chi tiết của nhóm.

---
"""

path = Path("/mnt/data/README.md")
path.write_text(readme, encoding="utf-8")
print(f"Đã tạo {path} ({path.stat().st_size:,} bytes)")
