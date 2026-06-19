Đáp án đúng: C
Vì sao phương án C là đúng theo tư duy Iterative Prompting?

Iterative Prompting là quá trình làm việc lặp với AI để từng bước cải thiện kết quả đầu ra. Quy trình chuẩn thường gồm:

Đánh giá kết quả hiện tại (Evaluate)
Nhận diện điểm chưa đạt (Identify Issues)
Tinh chỉnh yêu cầu (Refine Prompt)
Yêu cầu AI sinh lại kết quả tốt hơn (Iterate)

Trong tình huống này:

AI đã tạo hàm kiểm tra số nguyên tố bằng cách duyệt từ 2 đến n - 1.
Thuật toán này đúng về mặt logic nhưng chưa tối ưu về hiệu năng.
Người dùng phân tích được nguyên nhân:
Vòng lặp chạy quá nhiều lần.
Độ phức tạp là O(n).
Sau đó cung cấp hướng cải tiến cụ thể:
Chỉ kiểm tra đến Math.sqrt(n).
Giảm độ phức tạp xuống O(√n).

Đây chính là ví dụ điển hình của việc phản hồi có mục tiêu (targeted feedback) trong Iterative Prompting.

Ví dụ phản hồi:

"Code hiện tại vẫn chưa tối ưu. Vòng lặp đang chạy từ 2 đến n-1 nên sẽ rất chậm với số lớn. Hãy sửa thuật toán để chỉ kiểm tra ước số từ 2 đến căn bậc hai của n bằng Math.sqrt(n), đồng thời giải thích mức cải thiện độ phức tạp từ O(n) xuống O(√n)."

Cách làm này tận dụng:

Ngữ cảnh đã có trong cuộc trò chuyện.
Kết quả trước đó của AI.
Phản hồi cụ thể thay vì yêu cầu mơ hồ.

Đó chính là tinh thần cốt lõi của Iterative Prompting.

Vì sao phương án A không đúng?
Phương án A:

Bỏ cuộc và tự mình viết lại code tối ưu bằng tay vì AI không thông minh như quảng cáo.

Đây không phải Iterative Prompting vì:

Không có bước phản hồi cho AI.
Không tận dụng khả năng cải thiện đầu ra qua nhiều vòng lặp.
Dừng quy trình ngay sau lần trả lời đầu tiên.

Nhược điểm:

Mất lợi ích của AI trong việc hỗ trợ sửa đổi nhanh.
Tốn thời gian hơn khi con người phải làm lại toàn bộ.
Không khai thác được việc AI có thể tạo ra phiên bản tốt hơn chỉ sau một lần hướng dẫn bổ sung.

Nói cách khác, đây là từ bỏ quy trình lặp, trái với bản chất của Iterative Prompting.

Vì sao phương án B không đúng?
Phương án B:

Mở phiên chat mới và dán lại prompt ban đầu nhưng đổi từ viết hoa, hy vọng AI sẽ tự hiểu.

Cách làm này cũng không thể hiện Iterative Prompting vì:

1. Không chỉ ra lỗi cụ thể

AI không biết:

Điều gì trong kết quả trước là chưa tốt.
Người dùng muốn cải thiện điểm nào.

Prompt mới gần như không cung cấp thêm thông tin giá trị.

2. Mất toàn bộ ngữ cảnh

Khi mở chat mới:

AI không còn thấy đoạn code đã sinh trước đó.
AI không biết người dùng đang không hài lòng ở điểm nào.
Cuộc hội thoại bị "reset".

Trong khi Iterative Prompting tận dụng chính kết quả trước đó để cải tiến.

3. Thay đổi hình thức nhưng không thay đổi nội dung

Ví dụ:

Prompt cũ:

"Hãy viết hàm kiểm tra số nguyên tố."

Prompt mới:

"HÃY VIẾT HÀM KIỂM TRA SỐ NGUYÊN TỐ."

Nội dung yêu cầu gần như giống hệt nhau.

Do đó khả năng nhận được kết quả tối ưu hơn là rất thấp.

So sánh ba phương án
Phương án	Có đánh giá kết quả cũ	Có chỉ ra lỗi	Có bổ sung yêu cầu mới	Đúng Iterative Prompting
A	❌	❌	❌	❌
B	❌	❌	❌	❌
C	✅	✅	✅	✅
Kết luận

Đáp án: C

Vì phương án C thực hiện đầy đủ quy trình Iterative Prompting:

Đánh giá kết quả → Nhận diện điểm chưa tối ưu → Cung cấp phản hồi cụ thể → Yêu cầu AI cải thiện lời giải.

Đây là cách làm hiệu quả nhất để nâng cao chất lượng mã nguồn do AI sinh ra mà không cần bắt đầu lại từ đầu hoặc tự viết lại toàn bộ chương trình.