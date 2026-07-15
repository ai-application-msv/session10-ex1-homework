Đáp án lựa chọn phương án tối ưu

Phương án được chọn: Phương án B – Antigravity (index toàn bộ Guai-api)

Lý do chọn

Toàn diện ngữ cảnh: Antigravity có khả năng index toàn bộ thư mục mã nguồn, cho phép AI đọc xuyên suốt các Controller, Service, Repository và Filter. Điều này đảm bảo không bị mất mạch logic khi luồng xử lý checkout trải dài nhiều lớp.



Phù hợp với nhiệm vụ phân tích nghiệp vụ: Prompt “Act as a System Analyst” định hướng AI tập trung vào logic nghiệp vụ thay vì chi tiết kỹ thuật, giúp sinh ra đặc tả Use Case theo chuẩn SRS (Pre-conditions, Main flow, Exceptions).



Giảm thiểu thao tác thủ công: Không cần copy/paste từng file hay bôi đen từng đoạn code. AI có thể tự động truy vết từ endpoint /api/v1/checkout qua các thành phần liên quan.



Khả năng duy trì ngữ cảnh dài hạn: Antigravity (v1.23+) được thiết kế để xử lý codebase lớn, tránh rủi ro mất ngữ cảnh khi phân tích nhiều file cùng lúc. Đây chính là điểm mạnh được nhấn mạnh trong Session 10: tận dụng công cụ AI có khả năng “contextual reasoning” trên toàn bộ dự án.



Lý do loại trừ các phương án khác

Phương án A – VSCode + Copilot Chat

Lỗ hổng logic: Chỉ giải thích từng đoạn code riêng lẻ, không có khả năng tự kết nối các thành phần Controller → Service → Repository → Filter. Người dùng phải tự tổng hợp lại, dễ sai sót.



Rủi ro thất thoát ngữ cảnh: Khi luồng nghiệp vụ trải dài nhiều file, Copilot Chat không giữ được toàn bộ bức tranh. Ngữ cảnh bị phân mảnh, dẫn đến đặc tả SRS thiếu tính hệ thống.



Tốn công sức: Phải thao tác thủ công nhiều lần (mở file, bôi đen, hỏi AI), làm giảm hiệu quả.



Phương án C – Copy thủ công vào ChatGPT/Gemini

Giới hạn dung lượng input: Khi copy nhiều file Java, nguy cơ vượt quá giới hạn token, khiến AI bỏ sót hoặc rút gọn nội dung.



Mất liên kết ngữ cảnh: AI chỉ nhìn thấy các đoạn code rời rạc, không có khả năng index và truy vết luồng xử lý từ endpoint đến các lớp liên quan.



Rủi ro sai lệch logic: Nếu người dùng copy thiếu file hoặc thiếu đoạn quan trọng (ví dụ JWT Filter), đặc tả SRS sẽ không đầy đủ.

