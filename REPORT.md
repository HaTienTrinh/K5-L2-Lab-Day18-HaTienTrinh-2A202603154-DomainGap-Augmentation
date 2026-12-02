# Báo cáo Day 18


Mã số: 2A202603154
Link fork GitHub: https://github.com/HaTienTrinh/K5-L2-Lab-Day18-HaTienTrinh-2A202603154-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, CPU (Intel Xeon), mỗi lượt train khoảng 5 phút

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

So với nhãn gán sẵn, tập test (24 ảnh) giữ nguyên 126 box, chỉnh 2, thêm 0, xóa 15; tập train (30 ảnh) giữ nguyên 141, chỉnh 1, thêm 3, xóa 35.

- **Box `car` trên nắp capô xe camera:** 28 box ở 16 ảnh train (r045, r047, r049, r050...) và vài box ở test (r019, r030). Tôi xóa hết.
- **Box `person` sai:** người đi xe hoặc vật nền bị nhận nhầm thành người, ví dụ r014, r018, r025 (test). Tôi xóa.
- **Trường hợp khó:** r058 (train), model bỏ sót nhóm người đi bộ nhỏ đứng sát nhau. Tôi thêm bốn box person riêng cho từng người dù họ chỉ cao khoảng 30–40 px.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 56.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 48.7 | 61.6 | 35.8 | 77.3 |
| synth_only | 43.5 | 52.5 | 34.5 | 100.0 |

Model chỉ train trên ảnh mô phỏng đạt 100.0 trên ảnh mô phỏng nhưng chỉ 43.5 trên ảnh thật (gap 100.0 − 43.5 = 56.5). Recall thật chỉ 29.7 trong khi precision 86.4: model ít báo nhầm nhưng bỏ sót 90 trên 128 vật, so với 55 của real_only. Ví dụ r028: synth_only bỏ sót cả 17 vật, gồm chiếc xe trắng lớn bị cắt ở mép phải ảnh và nhiều xe đỗ dưới bóng cây, còn real_only tìm được 8 vật. Ở r019, nó bỏ sót 7 trên 9 xe nhỏ (cạnh 13–32 px). Khác biệt chính: ảnh mô phỏng sạch, xe tách rời và ít bị cắt ở mép, còn ảnh thật có bóng cây, ánh sáng lốm đốm, xe đỗ dày và xe sát camera bị cắt.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Mọi lượt dùng seed 0, 400 bước, imgsz 480, freeze 10, 30 ảnh thật, không lọc synth theo `night`, `rain`, `fog` hay `synth.exclude`; chỉ đổi số lượng synth.

- **thu1** (+200 synth): giả thuyết thêm synth làm AP50 tăng. Kết quả 48.5, gần bằng real_only: car tăng 3.9 nhưng person giảm 4.3. Có thể 200 ảnh synth lấn át 30 ảnh thật, nên giảm số lượng.
- **thu2** (100 synth): chỉ giảm `synth.count`. Kết quả 51.6, tăng 3.1 so với thu1 và 2.9 so với real_only. Chọn làm nền.
- **thu3** (thêm fliplr 0.5, hsv_v 0.3): giả thuyết augmentation đơn giản làm dữ liệu đa dạng hơn. Kết quả 56.6, tăng 5.0 so với thu2; mức tăng nằm ở person (35.5 lên 45.7), car gần như không đổi. Hai tham số được thêm cùng lúc nên chưa tách được tác động riêng.
- **thu4** (thêm offline paste_car 3, 30 bản sao): giả thuyết dán xe nhỏ giúp nhận xe ở xa. Kết quả 55.0, thấp hơn thu3 1.6 và car không tăng (66.9 so với 67.6). Trong `results/thu4_augmented.jpg`, xe dán trông giả: một xe đỏ lơ lửng cạnh hàng cây, một xe đen giữa làn đường chồng lên xe thật, nên giả thuyết không được ủng hộ và tôi bỏ paste_car.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 48.7 | 61.6 | 35.8 | 56.2 | 67.9 | 77.3 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 43.5 | 52.5 | 34.5 | 29.7 | 86.4 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 56.6 | 67.6 | 45.7 | 57.8 | 72.5 | 99.8 |
| thu4 | 30+100+30 | 400 | 480 | 10 | 55.0 | 66.9 | 43.0 | 58.6 | 75.8 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 51.6 | 67.8 | 35.5 | 58.6 | 74.3 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 48.5 | 65.5 | 31.5 | 56.2 | 75.8 | 100.0 |

Cấu hình chọn là thu3: 30 ảnh thật, 100 ảnh synth, augment fliplr 0.5 và hsv_v 0.3. Nó đạt AP50 thật 56.6, cao hơn real_only 7.9 điểm (car +6.0, person +9.9). Giảm synth từ 200 xuống 100 và thêm augmentation đơn giản đều giúp ích, còn dán xe nhỏ thì không. Giới hạn: cấu hình được chọn trên chính 24 ảnh thật dùng để đo, chỉ chạy một seed, và test chỉ có 22 vật person, nên mức tăng 10 điểm của person ứng với chỉ khoảng hai vật tìm thêm (12 so với 10). Vì vậy thu3 chỉ có xu hướng tốt hơn real_only, cần thêm seed hoặc tập kiểm tra riêng để khẳng định.
