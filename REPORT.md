# Báo cáo Day 18

- Mã số: 2A202603275
- Link fork GitHub: https://github.com/abuhmhai/K5-L2L3-Lab-Day18-2A202603275-HoangMinhHai-DomainGap-Augmentation
- Nơi train và thiết bị (CPU/GPU): MacBook Pro, GPU Apple M4 qua MPS. YOLO26n, Ultralytics 8.4.214, seed 0.

## 1. Dữ liệu và rà nhãn

Tập đánh giá có 24 ảnh thật với 109 khung `car` và 32 khung `person`; đối chiếu với nhãn gán sẵn cho kết quả giữ nguyên 141, chỉnh 0, thêm 0, xóa 2. Tập train có 30 ảnh thật với 141 khung `car` và 11 khung `person`; đối chiếu cho kết quả giữ nguyên 151, chỉnh 0, thêm 1, xóa 26. Các lượt được chạy từ hai XML xuất lại. Lab có thêm 448 ảnh CARLA để train và 24 ảnh CARLA để đo domain gap.

Ở `r019.jpg` và `r030.jpg`, nhãn gán sẵn khoanh nhầm mui xe đang ghi hình thành một xe khác. Ở `r062.jpg`, trường hợp khó là chiếc xe bên phải bị hàng rào cây che, chỉ lộ phần nóc thành một dải rất thấp. Bản nhãn dùng khi train bỏ khung đó. Ở `r060.jpg`, XML mới thêm một khung cho chiếc xe nhỏ ở xa. [Ảnh nhãn đánh giá](results/test_labels.jpg) · [Ảnh nhãn train](results/train_labels.jpg)

## 2. Baseline và domain gap

Domain gap (điểm AP50): 63.7

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 51.5 | 60.6 | 42.4 | 76.7 |
| synth_only | 36.1 | 45.1 | 27.1 | 99.8 |

Ở `r015.jpg`, xe sát mép phải bị cắt khỏi khung hình. Với `synth_only`, dự đoán `car` chồng lên xe đó với IoU khoảng 0,77 nhưng độ tin cậy chỉ 0,0291, thấp hơn ngưỡng 0,25 của ảnh minh họa. Cùng ảnh này có nhiều xe đỗ sát nhau dưới bóng râm. Cảnh CARLA `g001.jpg` có ít vật thể hơn và người đi bộ tách rõ khỏi nền đường. [Ảnh bỏ sót của synth_only](results/synth_only_misses.jpg) · [Dự đoán trên ảnh thật](results/synth_only_pred.json) · [Ảnh CARLA g001](data/images/test_synth/g001.jpg)

## 3. Quá trình thử nghiệm

Các lượt dùng cùng nhãn đã chốt, seed 0, mức `iterations=400`, `imgsz=480` và `freeze=10`. Các lượt trộn đều giữ đủ 30 ảnh thật.

- **`mix_200`** thêm 200 ảnh CARLA để thử liệu cảnh đa dạng hơn có giúp đánh giá trên ảnh thật. AP50 thật là 54.2 điểm (+2.7 so với `real_only`). Đối chứng tiếp theo giảm số ảnh CARLA còn 100.
- **`mix_100`** giữ 100 ảnh đầu của cùng thứ tự lấy mẫu để tăng tỷ lệ ảnh thật. AP50 thật là 56.8 điểm (+2.6 so với `mix_200`). Đối chứng tiếp theo giữ số ảnh và lọc theo điều kiện cảnh.
- **`mix_100_clear`** lấy 100 trong 112 ảnh ban ngày, khô và quang để thử ảnh hưởng của bộ lọc. AP50 thật là 53.2 điểm (-3.6 so với `mix_100`). Bộ lọc cũng đổi tỷ lệ map, ví dụ Town10HD tăng từ 21 lên 71 trong 100 ảnh. Hai lượt sau giữ nguyên danh sách ảnh đã lọc.
- **`mix_100_clear_flip`** thêm `fliplr=0.5` để thử liệu đổi hướng trái/phải có giúp nhận diện. AP50 thật là 56.8 điểm (+3.6 so với `mix_100_clear`). Lượt tiếp theo giữ phép lật và thêm mosaic.
- **`mix_100_clear_flip_mosaic`** thêm `mosaic=0.5` để thử phát hiện vật thể ở nhiều kích thước hơn sau khi ghép cảnh. AP50 thật là 60.0 điểm (+3.2 so với `mix_100_clear_flip`). Lựa chọn cuối dựa trên AP50 của toàn bảng, so với mốc `real_only`.

Trong batch lật ngang, các ô tô ở bên trái của ảnh `r059.jpg` chuyển sang bên phải và khung `car` đi theo đúng các xe. Trong batch mosaic, ô `r046.jpg` ghép ảnh thật với các mảnh cảnh khác. Các khung xanh vẫn bám vào phần nhìn thấy của các xe, kể cả khung sát mép phải. Trong ô `val-s-03-0002.jpg`, các mảnh có xe buýt xuất hiện ở hai vị trí và hai khung `person` bám vào người đi bộ. Cảnh ghép có đường nối và bố cục khó gặp trên ảnh thật. [Batch trước khi lật](results/mix_100_clear_batch.jpg) · [Batch lật ngang](results/mix_100_clear_flip_batch.jpg) · [Batch mosaic](results/mix_100_clear_flip_mosaic_batch.jpg)

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 51.5 | 60.6 | 42.4 | 53.2 | 73.5 | 76.7 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 36.1 | 45.1 | 27.1 | 29.1 | 91.1 | 99.8 |
| mix_100_clear_flip_mosaic | 30+100+0 | 400 | 480 | 10 | 60.0 | 69.8 | 50.3 | 53.2 | 80.6 | 100.0 |
| mix_100 | 30+100+0 | 400 | 480 | 10 | 56.8 | 63.3 | 50.3 | 49.6 | 77.8 | 99.8 |
| mix_100_clear_flip | 30+100+0 | 400 | 480 | 10 | 56.8 | 67.9 | 45.7 | 53.9 | 82.6 | 99.8 |
| mix_200 | 30+200+0 | 400 | 480 | 10 | 54.2 | 65.1 | 43.3 | 54.6 | 77.8 | 99.8 |
| mix_100_clear | 30+100+0 | 400 | 480 | 10 | 53.2 | 64.6 | 41.9 | 51.8 | 78.5 | 100.0 |

Cấu hình được chọn là **`mix_100_clear_flip_mosaic`**, đạt **60.0 AP50** trên ảnh thật, cao hơn `real_only` 8.5 điểm AP50. AP50 theo lớp lần lượt là 69.8 cho `car` và 50.3 cho `person`. Cùng 24 ảnh thật được dùng để so nhiều lượt và chọn cấu hình, nên mức chênh trên tập này có thể lạc quan. Thử nghiệm cũng chỉ dùng một seed. Cần kết quả trên tập ảnh thật độc lập để đánh giá mức cải thiện ngoài tập dùng để chọn cấu hình.
