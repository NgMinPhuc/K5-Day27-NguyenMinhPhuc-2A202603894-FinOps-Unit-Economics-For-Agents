# Bài làm Ngày 27 · FinOps

Họ tên: Nguyen Minh Phuc
Mã sinh viên: 2A202603894

> Số liệu lấy từ code trong thư mục này, trên dữ liệu giả lập của bài.

## Bài 1 · Unit economics

1. Per call, B (Haiku, $0.0005) rẻ hơn A (Sonnet, $0.0100) **20 lần**. Per resolved ticket, B ($0.6486) đắt hơn A ($0.1652) khoảng **3,9 lần**. Phần lớn cost của B là escalation sang người: 30 ticket × $1.50 = $45 trên tổng $45.40 (99%).
2. Gọi h là chi phí mỗi lần escalate: A = (3.2 + 8h)/92, B = (0.4 + 30h)/70. Hai cấu hình bằng nhau khi **h ≈ $0.085**. Escalation đắt hơn mức này thì A rẻ hơn.
3. "Requests served" tính cả request trả lời sai, còn "per token" bỏ qua số call, retry và phần việc đẩy sang người. Đội vận hành sẽ thấy B rẻ hơn 20 lần, trong khi chi phí để giải quyết được một ticket lại cao gần 4 lần.

## Bài 2 · Visibility & attribution

1. **acme** tốn nhất: $0.1320 (40,8% spend prod), sau đó là lawfirm $0.1160 (35,8%). Nhóm `(untagged)` theo tenant là $0.0270 (8,3%). Phần này lớn hơn khoảng cách $0.0160 giữa acme và lawfirm, nên nếu toàn bộ thuộc về lawfirm thì thứ hạng sẽ đổi. Câu trả lời "acme" vì vậy chưa chắc chắn.
2. Gateway gắn mặc định `tenant` và `user_id` (service account) từ virtual key hoặc team. Request từ client không thể suy ra tag, gồm cả `feature`, chạy ở chế độ cảnh báo trong một giai đoạn, gán `feature` theo route. Sau khi các client hợp lệ đã sửa thì mới từ chối request thiếu tag.
   Lưu ý: `untagged_share` (5,8%) chỉ đo 3 tag bắt buộc (req-007, req-008). Phần 8,3% ở trên là req-012, đủ 3 tag nhưng thiếu `tenant`. Vì thế cần đưa `tenant` vào luật gắn mặc định.
3. Bắt đầu bằng **showback**, vì tag còn thiếu và chưa thống nhất quy tắc phân bổ. Rủi ro: tenant không bị tính tiền nên ít động lực giảm usage, chi phí tiếp tục tăng.

## Bài 3 · Routing & cascade theo Pareto

1. Ngưỡng **0.6** (resolution 90,5%, escalate 17,4%): $0.00199 mỗi resolved ticket, so với $0.00819 khi gọi thẳng Sonnet, tiết kiệm **75,6%**.
2. Với `human_cost_usd=1.5`, ngưỡng tốt nhất trong dải quét chuyển thành **1.0** (escalate 100%): $0.03454. Ticket trả lời sai giờ tốn $1.50, lớn hơn nhiều so với tiền model, nên resolution quyết định cost. Ngay cả ngưỡng 1.0 vẫn đắt hơn **gọi thẳng Sonnet ($0.03413)**, nên trong trường hợp này không nên dùng cascade.
3. Khi không tính chi phí người, chỉ ngưỡng 1.0 đắt hơn: $0.00860 so với $0.00819 mỗi resolved ticket. Mọi ticket trả cả Haiku lẫn Sonnet. Haiku bằng 1/20 giá Sonnet, nên cascade chỉ lời về tiền model khi tỉ lệ escalate dưới khoảng 95%. Với `human_cost_usd=1.5`, mọi ngưỡng đã quét đều đắt hơn gọi thẳng Sonnet, chủ yếu do resolution thấp hơn.
4. Cần kiểm: confidence có được calibrate trên ticket thật không; phân bố ticket dễ/khó và resolution theo từng loại ticket, tenant; chi phí thật khi trả lời sai; latency tăng thêm của ticket escalate; và drift theo thời gian (A/B hoặc shadow test).

## Bài 4 · Prompt caching

1. Hit rate hoà vốn: **20,8%** (TTL 5 phút) và **51,3%** (TTL 1 giờ). Trả thêm cho TTL 1 giờ khi các request cùng prefix thường cách nhau hơn 5 phút nhưng dưới 1 giờ, và phần hit tăng thêm bù được giá ghi 2x (so với 1,25x).
2. Order ID đứng đầu làm prefix khác nhau ngay từ token đầu tiên, nên chỉ hit khi trùng đúng order ID. Mô phỏng 10 request: 2 hit / 8 miss, so với 9 / 1 ở layout ổn định trước. Mỗi miss vẫn ghi cả prefix vào cache và trả write premium. Với order ID gần như không lặp lại, hit rate về gần 0.
3. Ở hit 80%, output tốn $0.0050 trên $0.01004, khoảng **50%**. Đòn bẩy tiếp theo là giảm output (giới hạn độ dài, trả lời có cấu trúc, giảm reasoning), rồi đến Batch hoặc route sang model nhỏ.
4. (tuỳ chọn) Chưa làm, không có số đo trên llama.cpp.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85: 8 hit, trong đó 7 false hit, **false-hit rate 87,5%**. Khách có thể nhận trạng thái đơn, thông tin hoàn tiền hoặc mã giảm giá của trường hợp khác: trả lời sai và có thể lộ dữ liệu của người khác.
2. Ở 0.95 có **0 hit**: hết false hit nhưng cache cũng vô dụng. Cặp near-miss cao nhất (0.930) còn giống hơn cặp paraphrase cao nhất (0.924), nên không ngưỡng nào tách được hai nhóm.
3. Guard chỉ so các từ có chữ số, nên bỏ sót phủ định ("có" và "không"), ngày hoặc số viết bằng chữ ("thứ hai" và "thứ ba"), tên sản phẩm, địa danh, và câu hỏi giống nhau nhưng của hai khách khác nhau.
4. Đo bằng `gemini-embedding-001`: ở ngưỡng 0.85 bẫy **nặng hơn về số lượng**, cả 8/8 near-miss đều hit (offline: 7), dù false-hit rate giảm còn 50% vì cả 8 paraphrase cũng hit (8/16 hit là sai). Điểm near-miss 0.860–0.950, paraphrase 0.930–0.996, hai khoảng vẫn chồng nhau. Ở 0.95 có 5 hit đúng, 0 false hit, nhưng near-miss cao nhất đạt 0.949996, sát ngưỡng, nên không an toàn để dựa vào. Entity guard ở 0.85 cho 8 hit đúng, 0 false hit trên tập 16 cặp này.

## Bài 6 · Log sampling

1. Giảm **5,9 lần** (50.000 → 8.538 log), giữ đủ 98/98 ERROR. Thấp hơn 10–100× vì 567/5.000 trace (11,3%) thuộc diện phải giữ toàn bộ, tức 5.670 log, khoảng 2/3 số log giữ lại. Phần còn lại vẫn giữ 10% INFO.
2. Cùng một bucket giúp một trace được giữ hoặc bỏ nhất quán: trace được chọn có đủ các bước INFO để debug. Tung đồng xu riêng từng log sẽ tạo ra nhiều trace đứt đoạn.
3. Head sampling quyết định khi trace mới bắt đầu, lúc chưa biết latency hay cost. Nó sẽ bỏ phần lớn trace chậm hơn 10s và trace đắt hơn $1.
4. Giữ thêm một mẫu nhỏ, cố định các trace bình thường **đầy đủ** (ví dụ 1%), và giảm tỉ lệ INFO rời rạc để bù. Đặt trần volume theo ngày, số liệu tổng hợp thì lấy từ metrics thay vì log.

## Bài 7 · Cut-validation gate

1. Rẻ nhất là **100% Haiku** (cost −94%), nhưng eval 0.818 thấp hơn mức tối thiểu 0.90 và giảm 0.102 so với baseline (cho phép 0.02).
2. Giữ tối thiểu một replica ấm vào ban đêm (scale-to-one), hoặc pre-warm theo lịch và chuyển request lúc cold sang API managed. Mức tiết kiệm sẽ nhỏ hơn 17% hiện tại, cần đo lại rồi chạy gate.
3. Một lần "cắt cost" không giảm cost thì chỉ thêm rủi ro. Layout order ID lên đầu làm cost **tăng 11%** vì trả write premium mà gần như không có hit.
4. Chạy trong CI cho mọi PR đổi model, prompt hoặc router, và chạy lại trước khi đổi cấu hình production; exit code 1 thì chặn. Chỉ chủ sản phẩm cùng người phụ trách SLO được override, có ghi lý do và thời hạn.
