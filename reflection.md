# Individual reflection — Nguyễn Gia Bảo - 2A202600156

## 1. Role
Product analyst + Canvas owner. Phụ trách AI Product Canvas, Eval metrics + threshold, ROI 3 kịch bản, và demo slides cho nhóm E403-28 — sản phẩm Vinschool One Chatbot.

## 2. Đóng góp cụ thể
- Xây dựng AI Product Canvas đầy đủ 3 cột Value / Trust / Feasibility: xác định rõ user là phụ huynh bận rộn, pain là phân mảnh thông tin, trust mechanism là deep-link grounding thay vì tin vào câu trả lời AI thuần.
- Thiết kế bảng Eval metrics với 3 chỉ số có threshold và red flag cụ thể; đặc biệt là lý luận tách hai hướng precision-first (Actionable Notifications tài chính) vs recall-first (Vin-Assistant) thay vì chọn 1 hướng chung cho cả sản phẩm.
- Xây dựng ROI 3 kịch bản từ con số thực tế: baseline 500 phụ huynh/trường, chi phí cơ hội giáo viên 150k/giờ, ước tính giảm Zalo traffic 20-60% theo từng kịch bản; bổ sung 4 kill criteria cụ thể.
- Thiết kế demo slides theo flow Problem → Solution → Auto/Aug → Demo.
## 3. SPEC mạnh/yếu
- **Mạnh nhất: AI Product Canvas** — phần Learning signal là điểm mà nhóm dành nhiều thời gian nhất và ra được insight thực sự: data của phụ huynh VinSchool (synonym dùng hàng ngày như "tiền hụi", "Toán Anh") là unique, không model public nào có — đây là competitive moat nhỏ nhưng thực chất. Xác định được data type là Domain-specific + Real-time giúp cả nhóm hiểu tại sao không thể dùng off-the-shelf model là đủ.
- **Yếu nhất: ROI** — 3 kịch bản chủ yếu thay đổi adoption rate (40% / 75% / 95%), các assumption còn gần nhau và chưa tách được khác biệt về *loại* thay đổi (VD: conservative = chỉ chạy 1 campus thí điểm; optimistic = rollout toàn chuỗi VinSchool). Nếu có thêm thời gian sẽ tách assumption theo địa lý triển khai thay vì chỉ theo % adoption.

## 4. Đóng góp khác
- Trong quá trình làm Canvas phần Trust, phát hiện draft ban đầu chưa xử lý trường hợp AI sai ở feature tài chính — đề xuất hard rule "AI không được dùng LLM generate câu trả lời về số tiền, chỉ hiển thị hard-coded UI", rule này sau được đưa vào cả failure modes và mini spec.
- Hỗ trợ thành viên phụ trách User Stories thêm 2 path còn thiếu (Low-confidence và Correction) vì ban đầu draft chỉ có Happy và Failure — giải thích tại sao Correction path quan trọng cho data flywheel.

## 5. Điều học được
Trước hackathon hiểu precision và recall là hai con số kỹ thuật của model. Sau khi làm Eval metrics cho Smart Hub mới nhận ra đây thực ra là **product decision trước khi là engineering decision**: với Vin-Assistant, bỏ sót câu hỏi hợp lệ của phụ huynh làm họ quay lại Zalo giáo viên — sản phẩm mất toàn bộ lý do tồn tại. Với phần tài chính, extract sai số tiền gây thiệt hại thực tế cho phụ huynh. Hai feature trong cùng 1 app cần hai hướng tối ưu ngược nhau — điều này không ai dạy trong course, chỉ thấy khi ngồi thiết kế thật.

## 6. Nếu làm lại
Sẽ làm Canvas trước khi viết bất kỳ phần nào khác — và ép cả nhóm duyệt Canvas xong mới chuyển sang User Stories. Lần này nhóm viết song song, dẫn đến một số mâu thuẫn giữa phần Trust trong Canvas và failure modes phải chỉnh lại sau. Nếu Canvas được lock sớm, các phần sau viết nhanh hơn và nhất quán hơn vì mọi người có cùng mental model về sản phẩm.

## 7. AI giúp gì / AI sai gì
- **Giúp:** Dùng Claude để brainstorm Learning signal — tự mình chỉ nghĩ ra 2 signal (acceptance rate và explicit thumbs down), Claude gợi ý thêm "session-level signal: phụ huynh tự vào tab thủ công sau khi AI trả lời" — cái này subtle nhưng có giá trị thực. Dùng Cursor để viết nhanh bảng ROI theo số liệu đã ước tính sẵn, tiết kiệm khoảng 20 phút format.
- **Sai/mislead:** Khi hỏi Claude về ROI, nó gợi ý thêm kịch bản "monetize data phụ huynh cho bên thứ ba" như một benefit. Nghe có vẻ hợp lý về mặt business nhưng hoàn toàn sai về context — VinSchool không thể bán data học sinh ra ngoài, đây là vi phạm privacy nghiêm trọng. Phải tự nhận ra và bỏ đi. Bài học: AI không hiểu ngữ cảnh pháp lý và đạo đức của từng tổ chức — người dùng phải tự filter.
