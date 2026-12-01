# Ảnh sinh bằng AI

## 1. Model / công cụ và mục tiêu

- **Model / công cụ:** ChatGPT Image (OpenAI), phương pháp text-to-image. Phiên bản model cụ thể không được xác nhận từ giao diện.
- **Mục tiêu:** bổ sung các tình huống giao thông Việt Nam còn hạn chế trong lô 30 ảnh CARLA, phục vụ bài toán phát hiện người và phương tiện.
- **Thiết kế prompt:** mô phỏng góc nhìn camera hành trình hướng về phía trước, yêu cầu chiều cao khoảng 1,6 m, FOV 90°, ảnh ngang 16:9, hình học hợp lý, không chèn nhãn hay watermark. Đây là thông số yêu cầu trong prompt, không phải thông số camera đã được hiệu chuẩn.
- **Số ảnh sinh ra:** 21. **Số ảnh giữ lại:** 20. Một ảnh xe van bạc của G3_02 không được chọn vì trùng mục tiêu với ảnh xe van trắng, không phải vì đã xác nhận có lỗi hình ảnh.
- **Định dạng:** PNG gốc; 16 ảnh 1672 × 941 px và 4 ảnh 1671 × 941 px. Không resize ảnh trước khi gán nhãn.

| Nhóm | Kịch bản | Sinh | Giữ |
|---|---|---:|---:|
| G1 | Trẻ em cạnh xe buýt trường học, các mức che khuất | 4 | 4 |
| G2 | Đêm mưa, người qua đường, phản xạ ánh đèn | 4 | 4 |
| G3 | Ngõ hẹp, xe đỗ, người đi bộ và người đi xe máy | 5 | 4 |
| G4 | Sương mù và ngược sáng | 4 | 4 |
| G5 | Giờ cao điểm, nút giao và điểm dừng xe buýt | 4 | 4 |
| **Tổng** | | **21** | **20** |

## 2. Prompt thực tế

**Mở đầu:**

```text
Generate exactly one photorealistic synthetic image for an autonomous driving object detection dataset.
```

**Đoạn kết:**

```text
Authentic Vietnamese road environment, forward-facing vehicle-mounted dashcam, approximately 1.6-meter camera height, 90-degree field of view, realistic human anatomy, accurate vehicle geometry, natural perspective, physically plausible lighting, diverse object sizes and occlusion levels. Landscape 16:9. No collision, no injuries, no bounding boxes, no annotation, no captions, no watermark. One standalone image, not a collage.
```

**Mô tả riêng theo tên ảnh** (thêm dấu chấm trước đoạn kết):

| Ảnh | Mô tả |
|---|---|
| g1_01.png | A child pedestrian partially visible beside the rear of a parked school bus on a residential street |
| g1_02.png | A child pedestrian partially occluded by the side of a parked white school bus near a sidewalk |
| g1_03.png | Two child pedestrians at different distances beside a blue school bus near a school entrance |
| g1_04.png | A child pedestrian at a marked pedestrian crossing near a parked yellow school bus |
| g2_01.png | A pedestrian holding an umbrella crossing an urban road at night during moderate rain, with cars and a bus |
| g2_02.png | A pedestrian wearing a raincoat crossing a wet street at night, nearby vehicles with headlights |
| g2_03.png | Heavy rainfall at night, multiple pedestrians at a crosswalk, cars and streetlights reflecting on wet asphalt |
| g2_04.png | A dimly lit rainy urban intersection at night, several pedestrians, cars and a city bus |
| g3_01.png | A narrow residential alley in Vietnam during daylight, parked cars on both sides and several pedestrians |
| g3_02.png | A pedestrian walking beside a parked delivery van in a narrow Vietnamese alley |
| g3_03.png | A narrow Vietnamese alley with several motorcycle riders, pedestrians and parked cars |
| g3_04.png | A partially occluded pedestrian beside parked cars in a narrow Vietnamese shopping alley |
| g4_01.png | A suburban Vietnamese road in dense morning fog, cars and distant pedestrians with low contrast |
| g4_02.png | A city bus and pedestrians at different distances in thick morning fog |
| g4_03.png | An urban roadway facing low morning sunlight, silhouetted pedestrians and several cars |
| g4_04.png | A Vietnamese urban street with strong sunset backlighting, a bus, cars and pedestrians |
| g5_01.png | Busy Hanoi traffic during evening rush hour, cars, buses, motorcycle riders and pedestrians |
| g5_02.png | A crowded Vietnamese intersection with cars, buses, motorcycle riders and pedestrians at a crosswalk |
| g5_03.png | A busy city bus stop with multiple waiting passengers, buses and surrounding traffic |
| g5_04.png | A congested Vietnamese urban street with overlapping cars, buses, motorcycle riders and partially occluded pedestrians |

## 3. Gán nhãn và kiểm tra chất lượng

Nhãn sơ bộ được tạo bằng đối chiếu trực quan trên ảnh xem trước và quy đổi tọa độ về ảnh gốc, có hỗ trợ của ChatGPT; không chạy detector. Tệp annotation có định dạng CVAT XML 1.1, lưu tại `ai_images/boxes.xml`.

Quy tắc gán nhãn: `person` gồm người đi bộ và người điều khiển/ngồi trên phương tiện hai bánh (chỉ bao phần người); `car` gồm ô tô con, SUV, van và xe tải; `bus` gồm xe buýt và xe khách. Không gán riêng xe máy, xe đạp, xe ego, bóng đổ, phản xạ hoặc hình người trên poster. Box bao sát phần nhìn thấy; bỏ qua đối tượng không xác định được hoặc có cạnh box dưới khoảng 20 px. `occluded` dùng khi vật thể thực sự bị che bởi vật khác; `truncated` dùng khi vật thể bị cắt bởi mép ảnh. Sương, mưa và thiếu sáng không tự động đồng nghĩa với occlusion.

### 3.1. Thống kê từng ảnh

Bảng dưới đây sử dụng bản XML sơ bộ tương ứng với log PowerShell gần nhất (106 occluded). Cột nhận xét ghi các quan sát và ca cần lưu ý, không khẳng định mọi box đã được xác nhận độc lập.

| Ảnh | person | car | bus | Tổng | Occluded | Truncated | Nhận xét QC |
|---|---:|---:|---:|---:|---:|---:|---|
| g1_01.png | 2 | 4 | 1 | 7 | 3 | 0 | Bus vàng đỗ bên phải, trẻ bị che ở mép đuôi; có ô tô và người lái xe máy phía xa. Chữ trên xe và biển số là chi tiết tổng hợp. |
| g1_02.png | 3 | 3 | 1 | 7 | 2 | 1 | Bus trắng cắt mép phải, trẻ bị che bởi thân xe. Ca cắt biên rõ; cần phân biệt che khuất với cắt biên. |
| g1_03.png | 4 | 2 | 1 | 7 | 0 | 0 | Hai học sinh ở hai khoảng cách khác nhau, bus xanh cạnh cổng trường. Mức che khuất nhẹ hơn yêu cầu chính của G1. |
| g1_04.png | 5 | 4 | 1 | 10 | 2 | 0 | Trẻ qua vạch sang đường, bus vàng phía sau. Trẻ nhìn thấy gần như đầy đủ; bổ sung ca ít che khuất, không thể suy ra chuyển động từ ảnh tĩnh. |
| g2_01.png | 2 | 6 | 1 | 9 | 2 | 0 | Người cầm ô, bus xanh, mưa và phản xạ đèn trên đường. Không gán ô riêng hoặc bóng phản chiếu. |
| g2_02.png | 3 | 6 | 1 | 10 | 2 | 0 | Người mặc áo mưa xanh, đèn pha chói, bus bên phải. Phản xạ và áo mưa làm biên đối tượng khó xác định. |
| g2_03.png | 10 | 10 | 0 | 20 | 10 | 1 | Nhiều người qua vạch trong mưa lớn. Các phương tiện phía xa và đám đông vỉa hè cần rà kỹ để tránh bỏ sót hoặc gán nhầm phản xạ. |
| g2_04.png | 9 | 6 | 1 | 16 | 8 | 1 | Nút giao rộng, bus vàng đỏ và người cầm ô ở nhiều khoảng cách; tín hiệu và biển số không được xem là dữ liệu giao thông thật. |
| g3_01.png | 6 | 5 | 0 | 11 | 4 | 1 | Ngõ có xe đỗ hai bên, người đi bộ và người lái xe máy. Ô tô sát mép ảnh phải bị cắt biên. |
| g3_02.png | 3 | 3 | 0 | 6 | 2 | 0 | Xe van giao hàng trắng bên phải, người đi bộ cạnh xe. Chọn ảnh này thay vì bản van bạc để giữ một ảnh cho prompt này. |
| g3_03.png | 8 | 4 | 0 | 12 | 6 | 1 | Nhiều người điều khiển xe máy và người đi bộ; xe con đỗ sát nhau. Chỉ gán thân người, không bao toàn bộ xe máy. |
| g3_04.png | 3 | 8 | 0 | 11 | 8 | 1 | Người đứng cạnh SUV trắng, một phần bị xe che; dãy ô tô đỗ chồng lấp, cần kiểm tra ranh giới từng xe. |
| g4_01.png | 2 | 3 | 0 | 5 | 0 | 0 | Sương dày làm giảm tương phản; xe và người xa khó nhìn. Không suy diễn các bóng mờ không xác định được. |
| g4_02.png | 4 | 1 | 1 | 6 | 1 | 0 | Bus xanh hướng về camera, ba người đi bộ ở các khoảng cách khác nhau; có người lái xe máy mờ trong sương. |
| g4_03.png | 5 | 5 | 0 | 10 | 4 | 0 | Nắng thấp chiếu thẳng camera, người sang đường thành bóng tối, nhiều xe con. Không gán bóng đổ. |
| g4_04.png | 6 | 4 | 1 | 11 | 3 | 0 | Bus và xe con ngược nắng, người đi bộ dưới bóng cây. Màu vàng và phản sáng mạnh hơn cảnh thông thường. |
| g5_01.png | 14 | 6 | 1 | 21 | 9 | 2 | Giờ tan tầm, xe buýt, ô tô và nhiều người lái xe máy. Nhiều đối tượng nhỏ chồng lấp, cần rà kỹ khu vực xa. |
| g5_02.png | 15 | 6 | 2 | 23 | 14 | 1 | Nút giao đông người, có người đi bộ trên vạch và người lái xe máy. Một số hình người và xe ở nền rất nhỏ, cần kiểm tra từng box. |
| g5_03.png | 18 | 6 | 2 | 26 | 12 | 2 | Điểm dừng xe buýt với người đứng/ngồi, nhiều xe ở làn bên trái. Không gán người trên poster hoặc hình phản chiếu. |
| g5_04.png | 15 | 3 | 2 | 20 | 14 | 2 | Ùn tắc, hai bus, ô tô và nhiều người lái xe máy; che khuất và cắt biên rõ ở tiền cảnh. Cần rà các người chen sát nhau. |
| **Tổng** | **137** | **95** | **16** | **248** | **106** | **13** | |

### 3.2. Phân bố theo nhóm

| Nhóm | Số ảnh | person | car | bus | Tổng box |
|---|---:|---:|---:|---:|---:|
| G1 | 4 | 14 | 13 | 4 | 31 |
| G2 | 4 | 24 | 28 | 3 | 55 |
| G3 | 4 | 20 | 20 | 0 | 40 |
| G4 | 4 | 17 | 13 | 2 | 32 |
| G5 | 4 | 62 | 21 | 7 | 90 |
| **Tổng** | **20** | **137** | **95** | **16** | **248** |

Lớp person chiếm 55,2%, car chiếm 38,3% và bus chiếm 6,5%. G5 có nhiều box nhất (90), phản ánh mật độ giao thông cao. G3 không có bus, phù hợp với các tình huống ngõ hẹp đã chọn. Phân bố này chưa cân bằng giữa ba lớp; không nên dùng số lượng box để kết luận chất lượng hoặc hiệu quả huấn luyện.

### 3.3. Kết quả rà soát thuộc tính

Hai phiên bản annotation đã được đối chiếu bằng XML:

| Chỉ số | Bản sơ bộ (khớp log gần nhất) | Bản QC thuộc tính được đề xuất |
|---|---:|---:|
| Số ảnh | 20 | 20 |
| Tổng box | 248 | 248 |
| person / car / bus | 137 / 95 / 16 | 137 / 95 / 16 |
| Occluded | 106 | 153 |
| Truncated | 13 | 12 |
| Đồng thời occluded và truncated | 2 | 6 |

Lượt rà soát thuộc tính có hỗ trợ AI sửa cờ trên 50 box: bật occluded cho 48 box, tắt occluded cho 1 box và tắt truncated cho 1 box; giữ nguyên tọa độ và lớp. Ví dụ, xe con bị thân cây che trong G1_02 và bus bị người đi bộ che trong G2_02 cần occluded; bus trắng cắt mép phải trong G1_02 cần truncated. Một số người điều khiển xe máy bị thân xe che phần dưới cơ thể cũng được bổ sung occluded.

Bản QC đề xuất chưa được xác nhận đã thay thế XML trên máy người làm bài. Do đó không dùng 153 occluded và 12 truncated làm số liệu chính của bản đang có. Còn 38 box nhỏ, mờ hoặc chồng lấp cần kiểm tra thêm trong lượt QC đề xuất. Cần xác nhận lại tọa độ, đối tượng thiếu/thừa và xuất XML cuối bằng `scripts/label_ai.py --resume ai_images/boxes.xml`. Chưa có ground truth độc lập để tính IoU, precision hoặc recall.

## 4. Lỗi và hạn chế thường gặp ở ảnh AI

- Chi tiết chữ, biển số và bảng tuyến xe có thể không nhất quán, không phải thông tin giao thông thật. Không dùng các chi tiết này để xác minh danh tính hoặc địa điểm.
- Bố cục đường, hàng cây, góc camera và kiểu xe buýt lặp lại ở nhiều ảnh, nhất là G1. G1_03 và G1_04 có mức che khuất trẻ em thấp hơn mục tiêu chính; đây là ca đối chứng ít che khuất, chưa thay thế được các ca che khuất rõ nếu đề yêu cầu.
- G2 có phản xạ đèn, mưa và ánh sáng mang tính điện ảnh; áo mưa và ô làm biên người khó xác định. Cần tránh nhầm phản xạ với đối tượng thật.
- G4 có vùng sương mờ và ngược sáng làm giảm tương phản. Không suy diễn đối tượng chỉ từ bóng mờ hoặc nguồn sáng.
- G5 có nhiều người và phương tiện chồng lấp, dẫn đến nguy cơ bỏ sót, gộp hoặc gán nhầm box. Cần ưu tiên rà vùng nền và ranh giới giữa các người điều khiển xe máy.

## 5. So sánh với ảnh CARLA

| Tiêu chí | CARLA | Ảnh sinh bằng AI |
|---|---|---|
| Bối cảnh | Phụ thuộc bản đồ và tài sản mô phỏng | Dễ bổ sung ngõ Việt Nam, xe máy, cổng trường, trạm bus |
| Ánh sáng và thời tiết | Có thể điều khiển bằng tham số mô phỏng | Linh hoạt bằng prompt nhưng không bảo đảm mức vật lý chính xác |
| Hình học và camera | Có thông số camera và hình học từ simulator | Không xác nhận được chiều cao, FOV hoặc vị trí bằng prompt đơn thuần |
| Nhãn | Có box, mask và visibility từ mô phỏng | Phải gán và kiểm tra nhãn bổ sung |
| Tái lập | Có thể chạy lại với môi trường và seed phù hợp | Prompt hỗ trợ tái tạo ý tưởng, không bảo đảm ảnh giống hệt |
| Độ đa dạng | Bị giới hạn bởi asset và cấu hình | Dễ tạo biến thể, nhưng vẫn có mẫu bố cục lặp lại |

Ảnh AI bổ sung bối cảnh và đối tượng còn ít trong lô CARLA, đặc biệt là giao thông hỗn hợp và người ở nhiều khoảng cách. Tuy nhiên, ưu điểm trực quan không đồng nghĩa với độ chính xác vật lý hoặc annotation. CARLA phù hợp hơn khi cần dữ liệu có thông số và nhãn mô phỏng kiểm soát được; ảnh AI phù hợp để thử nghiệm bổ sung các tình huống còn thiếu.

## 6. Kết luận

Bộ dữ liệu đã tạo 21 ảnh và chọn 20 ảnh, chia đều 5 nhóm, với 248 box sơ bộ thuộc ba lớp. Kết quả minh họa khả năng sử dụng GenAI để mở rộng bối cảnh giao thông so với CARLA, đồng thời cho thấy chi phí QC do nhãn không được sinh tự động từ mô phỏng. Trước khi nộp, cần đồng bộ số liệu báo cáo với XML thực tế và xác nhận các ca chưa chắc chắn. Không sử dụng riêng dữ liệu sinh làm bằng chứng kiểm định an toàn xe tự lái hoặc khẳng định cải thiện mô hình khi chưa có thực nghiệm đánh giá.
