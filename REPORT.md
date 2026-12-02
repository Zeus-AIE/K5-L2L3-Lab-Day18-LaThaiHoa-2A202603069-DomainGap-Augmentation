# Day 18 · Report

- Mã số: 2A202603069
- Link repo: [Day 18 trên GitHub](https://github.com/Zeus-AIE/K5-L2L3-Lab-Day18-LaThaiHoa-2A202603069-DomainGap-Augmentation)
- Nơi train (GPU): Windows, NVIDIA GeForce RTX 3060 Laptop GPU, Ultralytics 8.4.214.

## 1. Dữ liệu và rà nhãn

| Tập | Số ảnh | car | person | Giữ | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|---:|---:|
| Test thật | 24 | 108 | 27 | 130 | 0 | 5 | 13 |
| Train thật | 30 | 140 | 12 | 146 | 2 | 4 | 29 |

Ở `r058.jpg`, nhãn gán sẵn có hai box nhận nhầm phần nắp ca-pô của xe gắn camera là `car` và bỏ sót một người đi bộ gần lề. Ở `r011.jpg`, hai box `person` trên người đang đi xe đã được xóa và một box người đi bộ bị bỏ sót đã được thêm. Các trường hợp `r012.jpg` và `r029.jpg` khó phân biệt do vùng đối tượng tối hoặc bị che. Bản rà có AI hỗ trợ và đã được người học xem lại, xác nhận trước khi huấn luyện. [Ảnh soát test](results/test_labels.jpg) · [Ảnh soát train](results/train_labels.jpg)

## 2. Baseline và domain gap

| Baseline | AP50 test thật | car | person | AP50 test synth |
|---|---:|---:|---:|---:|
| `real_only` | 42.2 | 59.6 | 24.9 | 81.2 |
| `synth_only` | 39.7 | 50.2 | 29.2 | 100.0 |

Domain gap của `synth_only` là **60,3 điểm AP50**, tính bằng 100,0 trên test synthetic trừ 39,7 trên test thật. Ở ngưỡng tin cậy 0,25 và IoU 0,5, `r028.jpg` có 12 vật thể bị bỏ sót (9 xe và 3 người), còn `r020.jpg` có 9 xe bị bỏ sót. Trong các ảnh thật này có bóng cây và các dãy xe san sát, một số xe ở xa hoặc chỉ lộ một phần. Các ví dụ CARLA trong ảnh batch thường có người đứng tách khỏi xe và khoảng đường thoáng hơn. [Ảnh lỗi của `synth_only`](results/synth_only_misses.jpg) · [Ảnh batch `synth_only`](results/synth_only_batch.jpg)

## 3. Quá trình thử nghiệm

Các cấu hình giữ nguyên 30 ảnh train thật, `seed=0`, `imgsz=480`, `freeze=10` và `iterations=400`. Chọn ảnh CARLA theo `night: 0` vì tập train thật quan sát được chủ yếu là cảnh ban ngày. Bộ lọc giữ cả ảnh ngày quang và ảnh ngày mưa. Cùng một seed và bộ lọc, 60 ảnh của lượt đầu nằm trong nhóm 120 ảnh của lượt sau. Giả thuyết của từng lượt đã được ghi vào trường `note` trước khi chạy.

1. `real_flip` thêm `fliplr=0.5` vào `real_only` để thử ảnh hưởng của hướng nhìn. AP50 thật tăng từ 42,2 lên 47,3 và cả hai lớp đều tăng. Giữ lật ngang ở lượt tiếp theo.
2. `mix_day60_flip` thêm 60 ảnh CARLA ban ngày để tăng ví dụ `person`. AP50 thật lên 52,0 và `person` tăng từ 27,8 lên 39,4, trong khi `car` giảm từ 66,8 xuống 64,7. Tăng số ảnh synthetic để thử cải thiện AP50 tổng và `car`.
3. `mix_day120_flip` tăng lên 120 ảnh CARLA với cùng bộ lọc. AP50 thật đạt 53,0 và `car` tăng lên 67,8. `person` giảm nhẹ còn 38,2. Dùng cấu hình này làm đối chứng cho mosaic.
4. `mix_day120_mosaic` thêm `mosaic=0.3` để thử thêm bối cảnh ghép và vật thể cỡ nhỏ. AP50 thật giảm còn 51,8, với AP50 của cả hai lớp cùng giảm so với lượt 3.

Trong batch lật ngang, các xe và người được đánh dấu vẫn nhận ra được, và box quan sát được bám theo vật thể. Batch mosaic có đường ghép rõ, một số vật thể và box sát mép bị cắt nên khó quan sát hơn. Đây là nhận xét từ ảnh batch mẫu. [Batch lật ngang](results/mix_day120_flip_batch.jpg) · [Batch mosaic](results/mix_day120_mosaic_batch.jpg)

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 42.2 | 59.6 | 24.9 | 50.4 | 73.1 | 81.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 39.7 | 50.2 | 29.2 | 35.6 | 85.7 | 100.0 |
| mix_day120_flip | 30+120+0 | 400 | 480 | 10 | 53.0 | 67.8 | 38.2 | 54.8 | 83.1 | 99.8 |
| mix_day60_flip | 30+60+0 | 400 | 480 | 10 | 52.0 | 64.7 | 39.4 | 54.8 | 77.1 | 99.8 |
| mix_day120_mosaic | 30+120+0 | 400 | 480 | 10 | 51.8 | 66.9 | 36.6 | 52.6 | 78.0 | 99.8 |
| real_flip | 30+0+0 | 400 | 480 | 10 | 47.3 | 66.8 | 27.8 | 54.1 | 71.6 | 90.2 |

`mix_day120_flip` có AP50 cao nhất trên test thật, hơn `real_only` **10,8 điểm**, với `car` tăng 8,2 điểm và `person` tăng 13,3 điểm. `mix_day60_flip` đạt AP50 `person` cao nhất (39,4). Thêm mosaic ở mức đã thử giảm AP50 tổng 1,2 điểm. Tập test thật chỉ có 24 ảnh và kết quả dùng một seed. Chênh lệch 1,0 điểm giữa hai mức 60 và 120 ảnh có thể thay đổi khi chạy lại. Để kiểm tra, có thể lặp hai cấu hình này và baseline với seed khác, lưu riêng kết quả của mỗi seed, rồi đánh giá cấu hình đã chọn trên một tập ảnh thật độc lập nếu có. [Ảnh lỗi của cấu hình tốt nhất](results/mix_day120_flip_misses.jpg)
