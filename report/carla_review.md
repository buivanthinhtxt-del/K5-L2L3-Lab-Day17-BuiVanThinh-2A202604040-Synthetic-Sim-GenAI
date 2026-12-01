# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh ngã tư chập tối, mặt đường có phản chiếu ướt nhưng hầu như không thấy hạt mưa rơi như mức `Mưa 42` của S-01. `bus #1` nằm ngang giữa đường đúng khoảng cách ~10–12 m, `person #3` đi bộ phía trước thân xe buýt; xung quanh hoàn toàn vắng xe và người khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, `579×242 px`) và `person #3` (`vis=1.00`, `42×128 px`) ôm sát đối tượng, không thiếu nhãn vật thể nào trong khung hình.
- Cần cải thiện kịch bản: Tăng mật độ xe chạy tự do (S-01 cho phép tới 40 xe) và người đi bộ nền; bổ sung hiệu ứng hạt mưa/vệt nước trên kính để đúng chất đêm mưa.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Ánh sáng chập tối, đường ướt phản chiếu đèn đường nhưng không rõ hạt mưa. Lỗi vị trí nghiêm trọng: phần đuôi `bus #1` bị đâm xuyên qua thân cây bên trái và bánh sau leo lên vỉa hè; `person #3` đi gần đầu xe buýt, không có xe khác.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.94`) tách được phần tán cây và thân cây che phía trước, `person #3` (`vis=1.00`) sát người; tuy nhiên khung hình bị lỗi vật lý xuyên vật thể nên chất lượng mẫu kém.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) và ràng buộc spawn xe buýt nằm gọn trong lòng đường, tránh vỉa hè và cây xanh.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng chập tối, mặt đường ướt bóng nhưng thiếu hạt mưa và sương (`Sương 12` chưa rõ). `bus #1` nằm ngang giữa giao lộ, `person #3` băng qua phía trước thân xe; không có xe con phía trước hay phương tiện lưu thông khác.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.99`, `569×240 px`) và `person #3` (`vis=1.00`, `40×120 px`) chính xác, mask sạch và bám sát biên.
- Cần cải thiện kịch bản: Thêm xe chạy tự do qua ngã tư và thêm 1 người đi bộ ló ra từ sau xe buýt để tạo tình huống khuất tầm nhìn đúng mục tiêu S-01.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Chập tối, mặt đường ướt nhẹ, không thấy mưa rơi rõ. Đuôi `bus #1` hơi sát/đè mép vỉa hè bên trái và chạm tán cây; `person #3` đi trước đuôi xe buýt, bên phải có `car #16` đang chạy tới trên làn đối diện.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`, `129×39 px`) đều khớp tốt; phần tán cây che góc trên trái xe buýt được trừ khỏi mask hợp lý.
- Cần cải thiện kịch bản: Dịch vị trí spawn `bus #1` ra giữa làn đường để không chạm vỉa hè/cây, đồng thời đổi trang phục/dáng đi của `person #3` thay vì lặp lại 1 nhân vật.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bối cảnh quảng trường/phố chập tối, đường ẩm nhẹ. `bus #1` ở cự ly rất gần choán gần hết khung hình, đầu xe sát mép vỉa hè phải có chậu cây; `person #3` đi chính giữa phía trước. Phía xa bên phải có một xe buýt/xe đỏ nhỏ nhưng chưa được gán nhãn.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. Tuy nhiên `car #4` nằm sau xe buýt chỉ ló gầm `77×5 px` (`vis=0.01`) — gần như không thể nhận diện bằng mắt thường, cần lọc bỏ khi huấn luyện; xe đỏ ở nền xa bên phải bị thiếu nhãn.
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc `visibility >= 0.1` và kích thước tối thiểu cho `objects.json`; tăng khoảng cách `bus #1` về đúng `10–12 m`.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong gần tường bê tông bên trái và nhà dân bên phải, ánh sáng chập tối, đường ướt nhưng không thấy hạt mưa. Phần đầu `bus #1` hơi trèo lên mép vỉa hè phải; `person #3` đi trước đầu xe, đường hoàn toàn vắng.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, `44×138 px`) bám sát và đầy đủ cho các vật thể trong cảnh.
- Cần cải thiện kịch bản: Căn chỉnh lại hướng và tọa độ `bus #1` để cả 4 bánh nằm trên mặt đường; bổ sung xe máy/ô tô hoặc người đi bộ trên vỉa hè.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Chập tối, mặt đường ướt phản quang tốt nhưng vẫn thiếu hạt mưa. `bus #1` nằm ngang đường (bánh sau hơi chạm mép vỉa hè trái), `person #3` đi phía trước. Có `car #12` đỗ/chạy trên lề đường bên trái và `car #7` bị che khuất phía sau gầm xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, bị cắt mép trái ảnh) gán chính xác. `car #7` (`vis=0.18`, `82×18 px`) chỉ thấy phần gầm và bánh xe dưới bụng xe buýt, nên cân nhắc giữ làm ca che khuất nặng hoặc lọc nếu ngưỡng train là `vis >= 0.2`.
- Cần cải thiện kịch bản: Giảm góc chắn ngang tuyệt đối hoặc cho `car #7` lộ phần đầu/đuôi rõ hơn sau xe buýt; không để `car #12` chạy sát/trên vỉa hè.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh trong hầm chui có đèn trần sáng, sai lệch với điều kiện "chập tối, đêm mưa" ngoài trời của S-01 (trong hầm không thể thấy mưa/mặt trời `-8°`). `bus #1` chắn ngang toàn bộ lòng đường hầm, `person #3` đi bộ phía trước.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát. `car #2` (`vis=0.03`, `38×9 px`) chỉ ló một vệt cản dưới đuôi xe buýt, quá nhỏ và bị che gần hết nên cần lọc bỏ.
- Cần cải thiện kịch bản: Loại trừ các điểm spawn bên trong hầm chui (tunnel) khỏi kịch bản kiểm thử thời tiết mưa/chập tối S-01.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ngã ba cạnh tòa nhà có nhiều cục nóng điều hòa, trời chập tối, đường ẩm nhẹ. Đầu `bus #1` leo hẳn lên vỉa hè bên phải trước cửa nhà, không tự nhiên; `person #3` băng ngang trước thân xe, không có xe khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, `43×133 px`) chính xác, không bỏ sót vật thể nào.
- Cần cải thiện kịch bản: Ràng buộc vùng đặt `bus #1` chỉ nằm trong làn xe chạy (road lane), tránh leo vỉa hè; tăng số lượng xe và người đi bộ nền.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư ít đèn, trời tối, mặt đường hơi ướt nhưng không thấy mưa. Đầu `bus #1` trèo lên thảm cỏ/vỉa hè bên phải; `person #3` đi bộ gần đuôi xe, đường vắng hoàn toàn.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, `45×129 px`) đúng và sát biên.
- Cần cải thiện kịch bản: Không spawn xe buýt ngang đường tại khúc cua hẹp khiến đầu xe đâm lên vỉa hè; bổ sung xe ngược chiều hoặc người đi bộ khác.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng có hàng rào gạch và cây bên phải, chập tối, mặt đường phản chiếu ướt nhưng thiếu hạt mưa. `bus #1` nằm ngang đường (đầu xe hơi chạm mép cỏ phải), `person #3` đi phía trước, không có phương tiện nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `544×239 px`) và `person #3` (`vis=1.00`, `38×115 px`) gán nhãn sạch, ôm sát.
- Cần cải thiện kịch bản: Bổ sung xe con phía trước/sau xe buýt theo đúng mô tả S-01 và thêm hạt mưa rơi rõ hơn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố có tòa nhà cao tầng bên phải, chập tối, đường ẩm nhẹ. `bus #1` ở cự ly khá gần (chỉ ~8–9 m), đầu xe sát vỉa hè phải; `person #3` đi ngang bánh sau, không có người thứ hai hay xe khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, `52×146 px`) chính xác.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt ổn định `10–12 m` như S-01; thay đổi vị trí và ngoại hình người đi bộ để tránh cảm giác lặp lại y hệt các frame khác.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường 2 làn cạnh tường chắn bê tông bên phải, chập tối, mặt đường ướt bóng. Đầu `bus #1` ép sát tường bê tông bên phải; `person #3` đi trước thân xe. Bên trái có `car #17` ló đầu xe từ sau đuôi xe buýt và `car #2` bị che dưới gầm.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #17` (`vis=0.27`, `23×29 px`) gán tốt. Tuy nhiên `car #2` (`vis=0.03`, `80×6 px`) chỉ còn một dải mảnh dưới gầm xe buýt, nên lọc bỏ để tránh nhiễu.
- Cần cải thiện kịch bản: Đặt xe buýt cách tường chắn hợp lý và đặt ngưỡng lọc `visibility` tối thiểu (~0.10–0.15) cho ground-truth khi huấn luyện.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Chập tối, mặt đường ướt phản chiếu đèn đường nhưng không rõ mưa rơi. `bus #1` nằm ngang đường (bánh sau hơi chạm vạch vỉa hè trái), `person #3` đi bộ phía trước, và có `car #14` chạy ở làn bên phải khá tự nhiên.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`, `181×59 px`) đều có box và mask rất sát, rõ ràng.
- Cần cải thiện kịch bản: Đây là một trong các frame bố cục tốt nhất; chỉ cần tăng hiệu ứng mưa/sương và đa dạng hóa mẫu người đi bộ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường sát tường bê tông bên phải, trời chập tối, mặt đường ướt bóng. Đuôi `bus #1` trèo lên vỉa hè trái còn đầu xe sát tường phải; `person #3` đi trước đầu xe buýt, không có xe hay người khác, bánh xe sau giống như bị xịt lốp.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, `38×122 px`) có box và mask chính xác.
- Cần cải thiện kịch bản: Tránh spawn xe buýt chắn ngang đoạn đường quá hẹp (2 làn + tường sát mép) làm xe phải leo vỉa hè.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường khu dân cư có ghế đá và hàng rào cây bên phải, chập tối, mặt đường ướt nhẹ. `bus #1` nằm ngang đường (đầu xe hơi chạm vỉa hè phải), `person #3` đi trước bánh trước và có thêm `person #7` đứng trên vỉa hè bên phải.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`, `53×187 px`) đều được gán box và mask chính xác, tách biệt tốt.
- Cần cải thiện kịch bản: Nên cho `person #7` di chuyển xuống lòng đường hoặc đứng khuất một phần sau xe buýt để tăng độ khó cho bài toán phát hiện người bị che.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường thẳng chập tối có tường gạch bên phải, mặt đường ẩm bóng nhưng không thấy hạt mưa. `bus #1` nằm ngang đường hơi gần camera, `person #3` đi trước thân xe, không có xe khác xung quanh.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, `53×148 px`) ôm sát, không sai lệch.
- Cần cải thiện kịch bản: Tăng mật độ phương tiện xung quanh và đa dạng hóa loại xe buýt/hướng đỗ xe (ví dụ đỗ xéo hoặc đang dừng bên lề thay vì luôn vuông góc).

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường rộng có hàng rào trắng và cây xanh bên phải, chập tối, mặt đường ướt. Đầu `bus #1` đè lên mép vỉa hè bên phải và sát hàng rào; `person #3` đi bộ phía trước, khung cảnh xung quanh trống trải.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, `726×292 px`) và `person #3` (`vis=1.00`, `52×163 px`) chuẩn xác.
- Cần cải thiện kịch bản: Kiểm tra chiều rộng lòng đường trước khi đặt xe buýt ngang đường để tránh đầu xe lấn vỉa hè; thêm xe con phía trước theo S-01.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ có đèn tín hiệu giao thông chập tối, đường ẩm nhẹ nhưng thiếu mưa rơi. `bus #1` nằm ngang giữa ngã tư đúng khoảng cách S-01, `person #3` đi phía trước (góc nhìn hơi nghiêng nên dáng người hẹp hơn), không có xe khác.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, `27×126 px`) ôm sát thân người và xe.
- Cần cải thiện kịch bản: Tận dụng ngã tư rộng để thêm nhiều xe dừng đèn đỏ hoặc rẽ qua giao lộ nhằm đạt mật độ tối đa `40` xe theo S-01.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường dưới cầu vượt sắt, chập tối, mặt đường ướt nhẹ. Lỗi vị trí: phần đầu `bus #1` đè sát/chạm vào trụ bê tông cầu vượt bên phải; `person #3` đi trước bánh trước, không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, `41×128 px`) gán nhãn đúng và sát phần nhìn thấy.
- Cần cải thiện kịch bản: Bổ sung kiểm tra khoảng trống xung quanh trụ cầu/cột đèn khi spawn xe buýt để không xảy ra va chạm với công trình cố định.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ có cầu vượt phía sau, chập tối, đường ẩm. `bus #1` nằm ngang giữa đường, `person #3` đi trước đuôi xe buýt, bên trái có `car #4` đang chạy tới (bật đèn pha).
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, `129×77 px`) gán chuẩn. Tuy nhiên `car #2` (`vis=0.00`, `6×2 px`) chỉ là một chấm siêu nhỏ dưới gầm xe buýt — nhãn lỗi/vô nghĩa cần phải lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các đối tượng có `visibility < 0.05` hoặc diện tích `< 20×20 px` khỏi file nhãn xuất ra.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm chui có đèn sáng, không có mưa/ánh sáng chập tối như S-01. Đuôi `bus #1` bị trụ tường hầm bên trái che khuất khoảng 14%, `person #3` đi trước đầu xe buýt, không có phương tiện khác.
- Nhận xét nhãn: Box và mask `bus #1` (`vis=0.86`) cắt sát theo mép trụ hầm che khuất, `person #3` (`vis=1.00`) chính xác.
- Cần cải thiện kịch bản: Loại bỏ khu vực hầm chui khỏi danh sách vị trí spawn của kịch bản mưa đêm S-01.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường dưới cầu vượt sắt, chập tối, mặt đường ướt bóng. Đầu `bus #1` trèo lên vỉa hè bên phải trước cửa hàng; `person #3` đi ngang giữa đường, xung quanh không có xe hay người khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, `49×153 px`) bám sát và đầy đủ.
- Cần cải thiện kịch bản: Chỉnh lại tọa độ đặt `bus #1` không leo vỉa hè; tăng thêm xe chạy nền và người đi bộ trên vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bên trong hầm chui có hàng cột bê tông lớn; `bus #1` bị cột hầm to đâm xuyên/che chắn ngay giữa thân xe, trong khi `person #3` đi ngay trước cột hầm — bố cục rất phi thực tế và không đúng bối cảnh đường phố mưa đêm S-01.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.66`) tách 2 phần trái/phải qua cột khá chuẩn, `person #3` (`vis=1.00`) sát người; nhưng `bbox_xywh` của `bus #1` (`628×274 px`) bao trùm cả phần cột lớn ở giữa.
- Cần cải thiện kịch bản: Cấm spawn kịch bản S-01 trong hầm chui và kiểm tra không để vật cản tĩnh cắt ngang thân xe buýt.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch kẻ người đi bộ rõ nét, chập tối, mặt đường ướt bóng. `bus #1` nằm ngang phía sau vạch qua đường, `person #3` băng ngang đúng trên vạch kẻ, phía sau đầu xe buýt có `car #6` ló ra. Bố cục hợp lý nhất so với S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, `57×36 px`) gán rất tốt. Tuy nhiên `car #2` (`vis=0.00`, `3×3 px`) gần bánh sau xe buýt là nhãn nhiễu cực nhỏ cần lọc bỏ.
- Cần cải thiện kịch bản: Ưu tiên spawn tại các giao lộ có vạch qua đường như frame này; thêm bộ lọc loại bỏ box có `vis < 0.05` hoặc `< 20×20 px`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới cầu vượt sắt, chập tối, đường ẩm nhẹ. Đầu `bus #1` trèo lên vỉa hè phải; `person #3` đi phía trước; ở làn đường xa tít bên trái dưới cầu vượt có `car #4` rất nhỏ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #4` (`vis=1.00`, `9×4 px`) quá nhỏ (dưới ngưỡng 20×20 px) nên cần lọc bỏ khi train detector 2D.
- Cần cải thiện kịch bản: Bổ sung ngưỡng lọc kích thước tối thiểu (`w >= 15` hoặc `h >= 15 px`) và không để đầu xe buýt leo vỉa hè phải.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đường dốc/khe tường chắn tối hai bên, mặt đường ướt bóng nhưng không thấy hạt mưa. Đuôi `bus #1` bị mảng tường tối bên trái che khuất khoảng 20%, `person #3` đi sát phía trước đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) có box và mask cắt theo mép tường che khuất chính xác, `person #3` (`vis=1.00`, `29×131 px`) ôm sát.
- Cần cải thiện kịch bản: Tránh spawn ở đoạn đường kẹp giữa hai tường chắn quá hẹp; bổ sung đèn đường/ánh sáng môi trường và xe chạy nền.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố rộng chập tối có tòa nhà lớn bên phải, mặt đường ẩm nhẹ. `bus #1` nằm ngang đường (đầu xe sát mép vỉa hè phải), `person #3` đi gần đầu xe, và có `person #29` đứng trên vỉa hè mép phải ảnh.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`, `40×92 px`) đều được gán box và mask chính xác.
- Cần cải thiện kịch bản: Cho `person #29` di chuyển hoặc đứng gần mép đường/sau xe buýt thay vì đứng tĩnh trên vỉa hè rìa ảnh; thêm xe con chạy qua lại.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn giao thông chập tối, mặt đường ướt nhẹ. Đầu `bus #1` hơi trèo lên vỉa hè phải sát cột đèn tín hiệu; `person #3` đi bộ phía trước thân xe, không có xe cộ khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, `598×245 px`) và `person #3` (`vis=1.00`, `40×131 px`) gán nhãn đúng và sát biên.
- Cần cải thiện kịch bản: Căn lại vị trí xe buýt tránh cột đèn và vỉa hè; tăng mật độ xe lưu thông qua ngã tư và hiệu ứng mưa rõ hơn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường 2 làn sát tường chắn bê tông bên phải, chập tối, mặt đường ướt bóng. Đầu `bus #1` ép sát tường bê tông bên phải, `person #3` đi trước bánh trước, và có `car #2` bị che khuất gần hết dưới gầm đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chuẩn. `car #2` (`vis=0.09`, `81×11 px`) chỉ lộ phần gầm rất hẹp dưới đuôi xe buýt, dễ gây false positive hoặc khó hội tụ khi train nên cần cân nhắc lọc bỏ.
- Cần cải thiện kịch bản: Đặt xe buýt xa tường chắn hơn, đồng thời điều chỉnh vị trí `car #2` ló ra rõ hơn ở sau/bên cạnh xe buýt hoặc lọc nhãn có `vis < 0.1`.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Thiếu đa dạng nhân vật, phương tiện và góc bố trí:** Cả 30 ảnh đều chỉ dùng đúng 1 mẫu xe buýt `Mitsubishi Fuso Rosa` màu vàng nằm vuông góc chắn ngang đường và 1 mẫu người đi bộ `person #3` mặc đồ đỏ đi bộ hoàn toàn lộ thiên (`vis=1.00`) phía trước xe buýt — chưa có ca người đi bộ bị xe buýt che một phần hoặc ló ra từ sau xe buýt như S-01 kỳ vọng.
  2. **Lỗi spawn/va chạm vật lý và bối cảnh bất hợp lý:** Nhiều frame xe buýt leo lên vỉa hè/thảm cỏ (`097fbf54`, `4cdef839`, `506e3c94`, `6274601d`, `96ed17c4`, `b5167bd2`, `e2d4c819`), đâm xuyên cây/cột (`097fbf54`, `a126bc19`), hoặc spawn trong hầm chui có đèn sáng (`40394169`, `aa16401a`, `ba18d40f`) làm sai lệch kịch bản đêm mưa ngoài trời.
  3. **Thời tiết mưa chưa rõ, mật độ giao thông quá thưa và có nhãn nhiễu siêu nhỏ:** Mặt đường chỉ có độ bóng ướt chứ hầu như không thấy hạt mưa (`Mưa 42`) hay sương (`Sương 12`); hơn 20/30 ảnh đường vắng hoàn toàn (chỉ có 2 vật thể) dù S-01 cho phép tới `40` xe và `20` người; đồng thời xuất hiện các nhãn `car` bị che dưới gầm xe buýt với `visibility` 0.00–0.09 (`2b359456`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`) hoặc `car #4` quá xa (`d5f2d73a`, `9×4 px`).
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em) **bất ngờ bước ra từ sau xe buýt đang đỗ** hoặc bị xe buýt che khuất một phần thân (`visibility` 0.3–0.7).
  - Bối cảnh giao thông đông đúc thực tế (nhiều ô tô, xe máy/người đi xe hai bánh, người đi bộ trên vỉa hè), ngõ hẹp hoặc đường có xe đỗ hai bên.
  - Điều kiện thời tiết khắc nghiệt rõ rệt hơn: mưa nặng hạt có vệt nước/lóa đèn đêm, sương mù dày hoặc ngược sáng đèn pha.
- Đề xuất kịch bản cho lần chạy sau:
  - **Ràng buộc hình học & lọc map:** Cấm spawn trong hầm chui (`tunnel`), kiểm tra `bounding box` xe buýt nằm hoàn toàn trong làn đường (`road lane`) và không va chạm cây/cột/tường.
  - **Đa dạng hóa tác nhân & ca che khuất:** Random nhiều blueprint người đi bộ (tuổi, trang phục, tư thế chạy/bước), góc đặt xe buýt (song song lề đường, chéo góc 30–60°), và thêm kịch bản người băng qua từ **phía sau/đầu xe buýt** để tạo mẫu `occluded` tự nhiên.
  - **Tăng mật độ & thời tiết, lọc nhãn hậu kỳ:** Đẩy mật độ nền lên 20–40 xe và 10–20 người đi bộ; tăng `precipitation` (65–80) và `fog_density` (25–40) kết hợp hạt mưa/giọt nước trên camera; áp dụng bộ lọc hậu kỳ loại bỏ các nhãn có `visibility < 0.1` hoặc kích thước nhỏ hơn `15×15 px`.
