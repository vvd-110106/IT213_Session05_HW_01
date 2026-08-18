# Bài tập 1: Phân tích & Lựa chọn - Thiết kế mô tả Tool (Metadata Description) tối ưu

**Phương án lựa chọn:** Phương án B

**Phân tích phương án chọn:** 
Phương án B cung cấp một Metadata Description chi tiết và tường minh nhất, phù hợp nhất với cơ chế hoạt động của Function Calling trong các mô hình LLM (như Spring AI tích hợp OpenAI, Gemini, v.v.).
- **Giải thích mục đích rõ ràng:** Mô tả chính xác những gì công cụ sẽ thực hiện, giúp LLM hiểu đúng ngữ cảnh và phân biệt rõ ràng giữa việc "tra cứu phòng" và "tính toán chi phí".
- **Định nghĩa tham số chi tiết:** Việc chỉ rõ các tham số cần thiết (như `checkInDate`, `checkOutDate`, `roomType`) kèm theo định dạng cụ thể (như `yyyy-MM-dd` hay ví dụ `Deluxe`, `Standard`) giúp LLM biết chính xác nó cần trích xuất những thông tin gì từ câu hỏi của người dùng và định dạng chúng như thế nào trước khi gọi hàm, giảm thiểu lỗi parsing ở phía backend.
- **Ràng buộc luồng nghiệp vụ:** Đối với hàm `calculateTotalPrice`, việc thêm chú thích "chỉ được gọi sau khi đã xác định được..." và điều kiện (`numberOfDays` > 0) là một kỹ thuật vô cùng quan trọng. Nó giúp định hướng LLM về mặt logic thứ tự, hạn chế việc mô hình tự ý gọi hàm tính tiền ngay lập tức khi chưa có đủ thông tin (chưa kiểm tra phòng trống).

**Phân tích các phương án loại trừ:**
- **Phương án A (Mô tả tối giản):** 
  - *Nhược điểm & Rủi ro:* Quá sơ sài, hoàn toàn thiếu thông tin về các tham số đầu vào. LLM sẽ không biết định dạng ngày tháng hệ thống mong muốn là gì, hoặc không rõ các trường dữ liệu bắt buộc.
  - *Hậu quả:* Dễ dẫn đến việc LLM "hallucinate" (bịa ra) dữ liệu, truyền sai định dạng (ví dụ truyền 'hôm nay' thay vì '2023-10-10'), hoặc thiếu tham số bắt buộc khiến ứng dụng Spring ném ra exception. LLM cũng không biết được quy trình cần gọi hàm nào trước.
- **Phương án C (Mô tả kỹ thuật nội bộ):**
  - *Nhược điểm & Rủi ro:* Chứa quá nhiều chi tiết triển khai nội bộ (implementation details) hoàn toàn không cần thiết đối với một LLM (ví dụ: `BookingService`, `room_status`, `MySQL DB`, `JPA`, các kiểu dữ liệu Java như `String`, `double`). 
  - *Hậu quả:* Việc nhồi nhét thông tin kỹ thuật này gây lãng phí token và làm nhiễu ngữ cảnh (noise). Trong Function Calling, mô hình chỉ đóng vai trò giao tiếp API (cần biết mục đích nghiệp vụ, đầu vào, đầu ra), chứ không cần biết hệ thống query database ra sao. Việc cung cấp mô tả kiểu này có thể khiến mô hình lúng túng hoặc hiểu sai mục đích phục vụ khách hàng của tool.
