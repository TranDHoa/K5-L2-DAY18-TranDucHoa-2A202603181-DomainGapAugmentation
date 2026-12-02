# Báo cáo Day 18

Mã số: 2A202603181  
Link fork GitHub: https://github.com/TranDHoa/K5-L2L3-Lab-Day18-TranDucHoa-2A202603181-DomainGap-Augmentation  
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU (các kết quả cuối cùng), seed = 0.

## 1. Dữ liệu và rà nhãn

| Tập dữ liệu | Số ảnh | Car | Person | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|---:|---:|
| test_real | 24 | 97 | 22 | 114 | 5 | 0 | 24 |
| real_train | 30 | 135 | 17 | 144 | 2 | 6 | 31 |
| Tổng | 54 | 232 | 39 | 258 | 7 | 6 | 55 |

Sau khi rà nhãn, lệnh `labels` thống kê 271 box hợp lệ, gồm 232 car và 39 person. Có 7 box được chỉnh, 6 box được thêm và 55 box bị xóa so với nhãn gán sẵn. Các lỗi cần kiểm tra là nhãn thừa, đối tượng bỏ sót và box hoặc lớp chưa đúng. Tập train thật chỉ có 17 person so với 135 car, cho thấy sự mất cân bằng giữa hai lớp.

Trong [ảnh tổng hợp test](results/test_labels.jpg), `r015.jpg` có nhiều xe đỗ sát nhau, một số xe bị khuất hoặc cắt ở biên ảnh nên cần phân biệt từng đối tượng và giới hạn box. `r024.jpg` có hai người đi bộ đứng gần nhau, cần giữ hai box riêng và tránh gộp thành một đối tượng. Đây là các ca khó quan sát được từ nhãn cuối cùng. [Ảnh tổng hợp train](results/train_labels.jpg) được dùng để đối chiếu nhãn car (xanh) và person (vàng). Số liệu trên tính theo bộ lọc diện tích của script, không phải số box XML thô.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 62.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 42.1 | 64.4 | 19.7 | 66.5 |
| synth_only | 32.6 | 42.3 | 22.9 | 95.5 |

Domain gap của synth_only là 95.5 - 32.6 = 62.9 điểm AP50. Mô hình đạt kết quả rất cao trên ảnh mô phỏng nhưng thấp trên ảnh thật; Recall trên ảnh thật chỉ đạt 27.7%. Trong [synth_only_misses.jpg](results/synth_only_misses.jpg), ảnh `r028.jpg` có nhiều xe và người bị bỏ sót, với các vùng bóng cây tối, phương tiện ở nhiều khoảng cách và một số xe bị cắt ở biên. Ảnh thật có ánh sáng, kết cấu và phản xạ phức tạp hơn các mẫu CARLA được quan sát. Đây là những yếu tố có thể góp phần tạo ra domain gap, chưa thể xác định riêng mức ảnh hưởng của từng yếu tố.

## 3. Quá trình thử nghiệm

Ảnh mô phỏng được chọn theo `synth.count` với seed = 0, không áp dụng bộ lọc thời tiết, số lượng đối tượng hoặc danh sách loại ảnh thủ công. Các lượt sử dụng 100 hoặc 200 ảnh từ 448 ảnh synthetic train; synth_only sử dụng cả 448 ảnh. Không sử dụng tập test_real để huấn luyện hay làm ảnh tham chiếu augmentation. Giữ 400 iterations trong tất cả các lượt; imgsz và freeze chỉ thay đổi ở những lượt kiểm tra tương ứng.

| Lượt | Giả thuyết và thay đổi | AP50 thật | Kết quả và quyết định tiếp theo |
|---|---|---:|---|
| thu1 | Trộn 30 ảnh thật với 200 ảnh synthetic để tăng đa dạng | 48.9 | Tăng 6.8 điểm so với real_only; thử giảm số ảnh synthetic. |
| thu2 | Giảm synthetic từ 200 xuống 100 để hạn chế ảnh hưởng domain gap | 48.2 | Thấp hơn thu1 0.7 điểm; lấy thu1 làm nền cho augmentation. |
| thu3 | Thêm Horizontal Flip với fliplr = 0.5 | 45.7 | Giảm 3.2 điểm so với thu1; thử phương pháp biến đổi màu. |
| thu4 | Histogram Matching trên synthetic, tạo thêm 200 ảnh | 46.5 | Giảm 2.4 điểm so với thu1; thử tăng tỷ trọng ảnh thật. |
| thu5 | Lặp 30 ảnh thật ba lần (90 lượt ảnh thật) | 47.6 | Giảm 1.3 điểm so với thu1; thử tăng mẫu person thay vì lặp ảnh. |
| thu6 | Copy-Paste Person trên ảnh thật, tạo thêm 60 ảnh, paste_person = 3 | 53.3 | Tăng 4.4 điểm so với thu1; AP50 person đạt 35.6. Tiếp tục thử tăng kích thước đầu vào. |
| thu7 | Tăng imgsz từ 480 lên 640, giữ cấu hình trộn của thu1 | 63.2 | Tăng 14.3 điểm so với thu1; tốt nhất tại thời điểm thử. Tiếp tục khảo sát freeze. |
| thu8 | Giảm freeze từ 10 xuống 5 trên cấu hình nền thu1 | 40.1 | Giảm 8.8 điểm so với thu1; giữ freeze = 10 và thử kết hợp hai hướng hiệu quả. |
| thu9 | Kết hợp Copy-Paste Person và imgsz = 640 | 58.2 | Thấp hơn thu7 5.0 điểm dù Recall person tăng; chốt thu7 theo AP50 thật. |

Trong [thu4_augmented.jpg](results/thu4_augmented.jpg), Histogram Matching làm một số ảnh đêm sáng và tương phản mạnh hơn, có vùng mặt đường bị sáng gắt. Phép biến đổi màu không đổi vị trí vật thể nên box gốc cần được giữ nguyên; hiệu quả giảm domain gap không được xác nhận bởi kết quả AP50 thật. Trong [thu6_augmented.jpg](results/thu6_augmented.jpg), ảnh sau Copy-Paste có thêm người trên mặt đường; cần kiểm tra kích thước, phối cảnh, chồng lấn và box mới của người được dán trong [thu6_batch.jpg](results/thu6_batch.jpg). Tăng số ảnh không đồng nghĩa với tăng chất lượng. Thu6 có ích riêng lẻ, nhưng thu9 không vượt thu7 khi kết hợp hai thay đổi.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 42.1 | 64.4 | 19.7 | 52.9 | 70.0 | 66.5 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.6 | 42.3 | 22.9 | 27.7 | 78.6 | 95.5 |
| thu7 | 30+200+0 | 400 | 640 | 10 | 63.2 | 78.5 | 47.9 | 67.2 | 69.6 | 99.9 |
| thu9 | 30+200+60 | 400 | 640 | 10 | 58.2 | 75.2 | 41.2 | 65.5 | 75.0 | 99.8 |
| thu6 | 30+200+60 | 400 | 480 | 10 | 53.3 | 71.0 | 35.6 | 59.7 | 75.5 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 48.9 | 69.6 | 28.3 | 55.5 | 78.6 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 48.2 | 68.7 | 27.8 | 56.3 | 73.6 | 100.0 |
| thu5 | 90+200+0 | 400 | 480 | 10 | 47.6 | 68.3 | 26.9 | 55.5 | 72.5 | 100.0 |
| thu4 | 30+200+200 | 400 | 480 | 10 | 46.5 | 66.2 | 26.8 | 53.8 | 72.7 | 99.8 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 45.7 | 71.6 | 19.8 | 53.8 | 69.6 | 99.8 |
| thu8 | 30+200+0 | 400 | 480 | 5 | 40.1 | 62.4 | 17.9 | 45.4 | 73.0 | 97.5 |

**Cấu hình được chọn: thu7** ([thu7.json](experiments/thu7.json)). Sử dụng 30 ảnh thật, 200 ảnh mô phỏng, 400 iterations, imgsz = 640, freeze = 10 và không bật thêm augmentation. AP50 thật đạt 63.2%, cao nhất trong 11 lượt, tăng 21.1 điểm phần trăm so với real_only (42.1%), tương đương tăng 50.1% tương đối. AP50 car đạt 78.5% và AP50 person đạt 47.9%, lần lượt tăng 14.1 và 28.2 điểm. Recall tăng từ 52.9% lên 67.2%, trong khi Precision giảm nhẹ từ 70.0% xuống 69.6%.

Kết quả cho thấy trộn dữ liệu thật và synthetic cùng việc tăng kích thước đầu vào đem lại hiệu quả tốt nhất trong phạm vi thử nghiệm. Ở ngưỡng đánh giá của lab, thu7 tìm đúng 80/119 đối tượng, trong đó 71/97 car và 9/22 person; vì vậy nhận diện người vẫn còn hạn chế. Xem [thu7_batch.jpg](results/thu7_batch.jpg), [thu7_misses.jpg](results/thu7_misses.jpg) và [kết quả JSON](results/thu7.json).

Giới hạn: cả 11 lượt được so sánh và lựa chọn trên cùng 24 ảnh thật, chỉ có 22 person và sử dụng một seed. Có nguy cơ overfitting trong quá trình chọn cấu hình; kết quả 63.2% chưa chứng minh mức cải thiện trên tập kiểm thử độc lập. Việc tăng imgsz cũng áp dụng khi dự đoán, nên mức tăng không thể quy hoàn toàn cho huấn luyện. Cần kiểm chứng thêm trên dữ liệu độc lập trước khi kết luận về khả năng tổng quát hóa.
