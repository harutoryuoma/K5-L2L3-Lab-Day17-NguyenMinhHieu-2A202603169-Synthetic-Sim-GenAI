# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đường đô thị rộng, trời tối, mặt đường có vùng phản sáng nhẹ; xe buýt nằm ngang qua làn, một người đi bộ ở gần giữa đường, phía trước thân xe. Ít phương tiện khác xuất hiện.
- Nhận xét nhãn: Box bus màu vàng bao được thân, bánh và gương; mask nhìn chung khớp xe (vis 0.99). Box person màu đỏ sát đầu và chân, vis 1.00; người che một phần thân xe chứ không phải bị xe che.
- Cần cải thiện kịch bản: Bổ sung các góc nhìn chéo và khoảng cách xa hơn; thay đổi vị trí người từ vỉa hè đến giữa đường để tăng đa dạng kích thước và mức che khuất.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường sát tường đá bên phải, cây bên trái che một phần cửa kính và mái phía sau xe buýt. Người đi bộ gần đầu xe ở làn phải; mặt đường ẩm, có đèn đường.
- Nhận xét nhãn: Bus vis 0.94, mask để trống vùng tán cây che xe, phù hợp ảnh RGB; box bao phần nhìn thấy. Person vis 1.00, box ôm tương đối sát cả người. Không thấy thiếu nhãn rõ ràng.
- Cần cải thiện kịch bản: Đa dạng vị trí cây và xe so với mép đường; lấy thêm các trường hợp người bị cây hoặc vật cản che một phần, thay vì luôn nhìn thấy toàn thân.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã đường rộng với nhiều cột đèn và nhà cao tầng phía xa; xe buýt chắn ngang, người đi bộ gần vạch vàng giữa đường. Nền trời tối nhưng xe và người vẫn khá dễ quan sát.
- Nhận xét nhãn: Bus vis 0.99, box và mask phù hợp đường bao xe; person vis 1.00, box nhỏ hơn nhưng vẫn chứa đủ đầu, thân và chân. Không nhầm người với các chi tiết trong cửa kính.
- Cần cải thiện kịch bản: Thay đổi mật độ phương tiện qua nút giao, ánh sáng và khoảng cách camera để tránh chỉ thu các cảnh xe buýt và một người ở trung tâm.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đường cong sát tường, cây ở tiền cảnh trái che phần đuôi xe buýt; người đi bộ gần vỉa hè trái, một ô tô đỏ sẫm xuất hiện phía xa bên phải.
- Nhận xét nhãn: Bus vis 0.93, phần cây che được loại khỏi mask; person vis 1.00, box vẫn khớp dù trang phục tối. Box car màu xanh ở bên phải khớp ô tô, vis 1.00. Không thấy box rõ ràng gán nhầm vào cây.
- Cần cải thiện kịch bản: Bổ sung người đi bộ ở vùng bóng cây và các xe ở nhiều khoảng cách; kiểm tra tương tác của phương tiện với làn đường cong.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất lớn, gần camera, phía đuôi sát mép trái; người ở gần vạch tim đường, bên phải có vỉa hè lát gạch và chậu cây. Dưới gầm xe chỉ thấy một vùng phương tiện rất nhỏ theo overlay.
- Nhận xét nhãn: Bus và person có box/mask khá sát; person vis 1.00. Có nhãn car màu xanh rất mỏng dưới thân bus, khó nhận ra là ô tô từ RGB. Cần đối chiếu instance gốc trước khi coi là nhãn sai; không nên mặc nhiên dùng làm mẫu detection tốt.
- Cần cải thiện kịch bản: Tăng đa dạng khoảng cách camera và bố trí phương tiện nền hợp lý; thu thêm các mức che khuất vừa phải và thiết lập quy tắc QC riêng cho vật thể chỉ lộ vài pixel.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn ngang đoạn giao đường cong, bên phải là nhà và hàng rào; người đi bộ ở nửa phải mặt đường. Trời tối, vạch đường còn rõ, ít xe nền.
- Nhận xét nhãn: Bus vis 0.98, mask bám thân và bánh, box có phần khoảng trống hợp lý do gương xe; person vis 1.00, box sát dáng người. Không thấy nhãn bổ sung đáng ngờ.
- Cần cải thiện kịch bản: Thêm các phương tiện nền ở đường nhánh, thay đổi hướng nhìn và góc đặt xe buýt để giảm sự lặp lại của bố cục ngang.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường đô thị gần tòa nhà đỏ, xe buýt chắn ngang, người ở giữa đường; ô tô xanh đậm bên trái bị cắt một phần ở biên ảnh, mặt đường có phản sáng đỏ.
- Nhận xét nhãn: Bus vis 0.99, person vis 1.00, box/mask chính phù hợp. Car trái có vis 0.94, box chạm mép ảnh đúng vùng nhìn thấy. Một nhãn car khác rất thấp dưới gầm bus, cần xác minh do khó nhận diện trực quan.
- Cần cải thiện kịch bản: Bổ sung các xe bị cắt biên với nhiều mức khác nhau, kiểm tra khả năng phân biệt ánh đèn phản xạ và phần phương tiện thực sự nhìn thấy.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm, cột lớn phía trái và tường trắng phía phải; đèn trần tạo chênh lệch sáng tối rõ, mặt đường phản chiếu mạnh. Người đi bộ gần cột và đuôi bus.
- Nhận xét nhãn: Bus vis 0.99 và person vis 1.00 có box/mask khớp hình. Một box car màu xanh nhỏ sát dưới đuôi bus/cột (vis 0.03), RGB không đủ rõ để nhận dạng chắc chắn; cần kiểm tra mask instance.
- Cần cải thiện kịch bản: Tăng đa dạng cường độ đèn trong hầm và mức che khuất bởi cột; thêm ca chuyển tiếp từ ngoài trời vào hầm để kiểm tra khả năng thích nghi ánh sáng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đoạn đường cong cạnh dãy nhà trắng có nhiều cửa sổ, xe buýt nằm ngang gần mép phải; người đi bộ trên vạch trắng phía phải. Nền khá sáng so với trời tối.
- Nhận xét nhãn: Bus vis 0.99, box chứa cả gương, mask bám xe; person vis 1.00, box sát toàn thân. Không thấy box car hoặc person dư rõ ràng trong cảnh.
- Cần cải thiện kịch bản: Bổ sung người ở nhiều khoảng cách, thay đổi độ sáng từ các mặt nhà và giảm sự đồng nhất của kích thước xe buýt trong ảnh.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong trong khu dân cư, nền cây và nhà thấp tầng tối; xe buýt nằm ngang, người đi bộ phía trái gần bánh sau. Mặt đường có mảng sáng tối khác nhau.
- Nhận xét nhãn: Bus vis 0.98, mask và box bao được phần xe nhìn thấy. Person vis 1.00, box khớp dáng người nhưng trang phục hòa vào phần thân/bánh xe tối; visibility cao không đồng nghĩa tương phản cao.
- Cần cải thiện kịch bản: Bổ sung các tổ hợp trang phục, chiếu sáng và nền khác nhau; lấy thêm cảnh ở các đoạn cong có giao thông bình thường.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng cạnh tường gạch và cây, đèn đường làm mặt đường có các mảng phản sáng. Xe buýt gần giữa khung, người đi bộ hơi lệch phải, không có xe nền rõ.
- Nhận xét nhãn: Bus vis 0.99, person vis 1.00; cả hai box bao đúng đối tượng, mask nhìn chung không tràn đáng kể ra nền. Người được tách khỏi thân xe dù hai box chồng nhau.
- Cần cải thiện kịch bản: Đa dạng mật độ giao thông, loại phương tiện và mức ướt của mặt đường; thu cả cảnh đường trống không có người để giảm thiên lệch mẫu.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt gần camera, chiếm phần lớn chiều ngang; người đi bộ nằm nửa trái cạnh bánh sau và vạch vàng. Bên phải là dãy nhà nhiều tầng; mặt đường tương đối sáng.
- Nhận xét nhãn: Bus vis 0.98, box/mask phù hợp; person vis 1.00, box chứa cả chân, người không bị bus che dù trùng vùng chiếu. Không thấy đối tượng ngoài xe và người cần nhãn rõ ràng.
- Cần cải thiện kịch bản: Thêm các cỡ vật thể khác nhau bằng việc đa dạng khoảng cách, góc nhìn và loại xe; tránh tập trung quá nhiều mẫu bus lớn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường sát tường đá bên phải, đèn đường và vùng sáng mạnh trên tường. Xe buýt chắn ngang ở xa hơn, người đứng/đi gần nửa phải; có phần vật thể nhỏ ló ở sau đuôi và dưới thân xe.
- Nhận xét nhãn: Bus vis 0.99, person vis 1.00, mask và box chính phù hợp. Hai nhãn car xanh ở sát đuôi trái và dưới thân xe có phần nhìn thấy rất ít; cần kiểm tra instance, không thể xác nhận chính xác loại xe từ RGB.
- Cần cải thiện kịch bản: Bổ sung các xe nền nhìn thấy một phần rõ hơn; thay đổi mức phản sáng trên tường và lấy nhiều mẫu theo khoảng cách.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Giao đường sát tường đá, cột đèn bên trái; người đi bộ ở giữa đường, xe buýt phía sau, ô tô đỏ bên phải bị cắt ở biên ảnh.
- Nhận xét nhãn: Bus vis 0.99 và person vis 1.00 có box/mask khá sát. Car vis 0.97, box dừng tại mép phải và mask phủ phần xe nhìn thấy; cần phân biệt cắt biên với che khuất vật lý.
- Cần cải thiện kịch bản: Thu thêm cảnh giao nhau với các xe xuất hiện ở cả hai biên; tăng đa dạng mức chiếu sáng và kích thước xe nền.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường hẹp cạnh tường đá bên phải, dải vỉa hè phía trái. Xe buýt gần như chắn toàn bộ chiều rộng đường; người gần đầu xe phía phải, mặt đường có ánh phản chiếu.
- Nhận xét nhãn: Bus vis 0.98, box bao thân và gương, mask tương đối khớp. Person vis 1.00, box sát người dù đứng trùng hình chiếu bánh trước; không thấy người bị xe che.
- Cần cải thiện kịch bản: Đa dạng chiều rộng đường và bố trí xe phù hợp không gian đường; thêm các tư thế người và góc camera khác nhau.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư có hàng cây, ghế và thùng rác ở vỉa hè phải; ngoài người đi bộ gần đầu xe buýt còn có một người áo xanh đứng phía phải, gần camera hơn.
- Nhận xét nhãn: Bus và hai person được phân lớp đúng; hai box đỏ riêng biệt, đều vis 1.00, bám đầu và chân. Không gán nhầm ghế/thùng rác. Đây là mẫu có nhiều người hơn phần lớn lô.
- Cần cải thiện kịch bản: Tăng số cảnh có nhiều người, thay đổi khoảng cách giữa họ và mức chồng lấn hình chiếu; đa dạng trang phục và tư thế.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường đô thị cạnh hàng rào gạch và mái nhà tối, xe buýt lớn, người đi bộ ở nửa trái gần vạch vàng. Không thấy ô tô nền rõ; mặt đường phản sáng nhẹ.
- Nhận xét nhãn: Bus vis 0.98, box bao thân và gương; person vis 1.00, box và mask phù hợp dáng đi. Hai mask tách được vùng người trước xe; không có lỗi lớp rõ ràng.
- Cần cải thiện kịch bản: Đa dạng hướng xe, góc camera và cảnh có nhiều đối tượng khác; lấy thêm các trường hợp xe và người nhỏ hơn trong ảnh.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường khu dân cư, có hàng rào sáng và cây phía phải, vạch mũi tên trên mặt đường. Xe buýt gần camera, một người đi bộ ở giữa lệch phải; mặt đường phản sáng khá rõ.
- Nhận xét nhãn: Bus vis 0.99, person vis 1.00; box và mask bám tốt các đối tượng chính. Person có kích thước khá lớn, chân và đầu đều nằm trong box.
- Cần cải thiện kịch bản: Bổ sung cảnh mặt đường có vạch kẻ và điều kiện ẩm khác nhau, người ở nhiều khoảng cách và phương tiện nền để tăng độ đa dạng.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có nhiều đèn tín hiệu đỏ và dãy nhà phía xa; xe buýt chắn ngang, người đi bộ ở gần giữa giao lộ. Có vùng mặt đường ướt phản chiếu bên phải.
- Nhận xét nhãn: Bus vis 0.99, person vis 1.00; box sát xe và người, mask không bao vùng phản sáng phía dưới. Đèn giao thông không thuộc ba lớp đang xét nên không cần đánh dấu thiếu nhãn.
- Cần cải thiện kịch bản: Tạo thêm các trạng thái tín hiệu và mật độ phương tiện khác nhau tại ngã tư; bổ sung mẫu có vạch qua đường và nhiều người.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường dưới kết cấu cầu vượt, có trụ bê tông bên phải và các dầm phía trên, xe buýt chắn ngang; người đi bộ gần bánh trước. Ánh sáng hỗn hợp từ công trình và đèn đường.
- Nhận xét nhãn: Bus và person được phân lớp đúng, mask bao phần nhìn thấy, person vis 1.00. Box bus chồng một phần nền do hình chữ nhật và gương; không thấy mask tràn rõ vào trụ.
- Cần cải thiện kịch bản: Bổ sung vùng bóng đổ dưới cầu với mức sáng khác nhau; lấy thêm cảnh nhiều phương tiện và góc nhìn chéo.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ có cầu phía xa, xe buýt lớn ở giữa; người đi bộ nửa trái, một ô tô xanh đậm bên trái lộ phần đầu và bật đèn sáng. Mặt đường phản chiếu mạnh.
- Nhận xét nhãn: Bus vis 0.98, person vis 1.00; car bên trái có vis khoảng 0.58 và mask phù hợp phần xe lộ ra. Còn một nhãn car sát dưới bus có vis hiển thị 0.00, rất khó xác minh từ ảnh; cần phân biệt giá trị làm tròn và hoàn toàn không nhìn thấy.
- Cần cải thiện kịch bản: Bổ sung các mức che khuất xe nền khác nhau, thay đổi ánh đèn xe và kiểm tra tiêu chí lọc nhãn cực nhỏ trước khi huấn luyện.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm có cột bê tông lớn ở tiền cảnh trái che phần đuôi bus; phía phải sáng hơn do đèn tường. Người đi bộ ở làn phải, nhìn thấy toàn thân.
- Nhận xét nhãn: Bus vis 0.86, mask loại vùng bị cột che và box bao phần lộ ra. Person vis 1.00, box/mask sát dù ánh sáng không đều. Đây là ca che khuất bus rõ ràng.
- Cần cải thiện kịch bản: Thêm các trường hợp cột che ở mức nhẹ, vừa và nặng; thay đổi tương phản giữa hai bên hầm để đánh giá độ ổn định của nhận diện.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường dưới cầu, tòa nhà gạch và cửa màu xanh phía phải, hàng cây bên trái. Xe buýt gần camera, người đi bộ ở giữa lệch phải; nền và mặt đường tương đối sáng.
- Nhận xét nhãn: Bus vis 0.98, person vis 1.00; box bao thân, bánh và người đúng vị trí. Mask không có lỗi lớn nhìn thấy; độ chồng box không phải lỗi nếu mask tách đúng đối tượng.
- Cần cải thiện kịch bản: Bổ sung các cảnh dưới cầu có độ sáng thấp hơn, nhiều phương tiện và nhiều khoảng cách camera khác nhau.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh hầm rất tối, cột lớn che phần giữa thân xe buýt, chia xe thành hai vùng nhìn thấy. Người đi bộ ở trước cột, gần như hòa vào nền tối; đèn bên phải sáng hơn.
- Nhận xét nhãn: Bus vis 0.66, mask gồm hai phần tách rời và không phủ lên cột; box chung bao cả hai phần là hợp lý. Person vis 1.00 nhưng tương phản rất thấp: không nên nhầm chỉ số visibility hình học với độ dễ quan sát. Box đỏ hỗ trợ tìm đúng người.
- Cần cải thiện kịch bản: Thu thêm các ca ánh sáng thấp và che khuất từng phần, phân nhóm theo mức tương phản và visibility để QC độc lập; kiểm tra các trường hợp vật cản tạo mask rời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh ngã đường có vạch qua đường, trời tối hơn nhiều ảnh khác; xe buýt và người đi bộ có tương phản thấp. Ô tô đỏ lộ một phần bên phải đầu bus, đèn xe chiếu sáng đường.
- Nhận xét nhãn: Bus vis 0.99, person vis 1.00; box khớp vị trí nhưng người tối khó nhận ra bằng mắt. Car bên phải vis 0.46, mask bám phần xe lộ ra. Một nhãn car dưới bánh/thân bus có vis 0.00 hiển thị, cần đối chiếu dữ liệu gốc trước khi giữ.
- Cần cải thiện kịch bản: Tăng đa dạng mức mưa, phản sáng và chiếu sáng tại vạch qua đường; rà soát riêng nhóm car rất ít pixel nhìn thấy.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường cong dưới cầu với nhiều dầm và trụ phía xa, mặt đường ướt phản sáng. Xe buýt lớn ở trung tâm, người đi bộ gần giữa; có vật thể nhỏ ở xa phía trái.
- Nhận xét nhãn: Bus và person có mask/box phù hợp, person vis 1.00. Car nhỏ ở xa bên trái có vis 1.00 theo overlay nhưng kích thước rất nhỏ; cần xem ảnh gốc phóng to để quyết định khả năng sử dụng cho detection.
- Cần cải thiện kịch bản: Bổ sung phân bố khoảng cách rộng hơn, quy định ngưỡng kích thước tối thiểu cho QC detection và giữ riêng nhóm vật thể xa để đánh giá.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đường tối sát tường, vật cản lớn bên trái che phần đuôi bus. Người đi bộ gần rìa bóng tối, khó tách khỏi thân xe; ánh đèn tạo vùng phản chiếu mạnh dưới chân.
- Nhận xét nhãn: Bus vis 0.80, mask giới hạn ở phần xe nhìn thấy sau vật cản. Person vis 1.00, box đỏ chứa toàn thân nhưng RGB rất tối; chưa thấy lỗi hình học rõ, cần đánh giá khả năng nhận diện riêng.
- Cần cải thiện kịch bản: Đa dạng mức chiếu sáng và màu nền ở đường hẹp; thêm các trường hợp vật thể bị che một phần để tránh đồng nhất visibility người ở 1.00.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường đô thị cạnh nhà cao tầng, xe buýt lớn chắn ngang; người đi bộ chính gần đầu xe, một người khác đứng trên vỉa hè ngoài cùng bên phải, xa hơn.
- Nhận xét nhãn: Bus vis 0.98; hai người có box đỏ riêng biệt, bám đúng vị trí và kích thước tương ứng. Không gộp người ở vỉa hè với người gần xe. Người chính vis 1.00.
- Cần cải thiện kịch bản: Tăng số cảnh nhiều người ở vỉa hè và trên đường, đa dạng khoảng cách cũng như trang phục; bổ sung phương tiện nền.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ với cột đèn sáng phía phải, đèn tín hiệu phía xa; xe buýt chắn ngang, người đi bộ gần bánh sau ở nửa trái. Mặt đường có vùng ánh sáng loang.
- Nhận xét nhãn: Bus vis 0.98, person vis 1.00; box/mask đúng đối tượng và tách người trước xe. Không thấy nhãn gán nhầm vào cột hoặc vùng phản sáng.
- Cần cải thiện kịch bản: Đa dạng trạng thái tín hiệu, độ sáng đèn và góc nhìn tại nút giao; bổ sung phương tiện từ đường nhánh và người ở khoảng cách xa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường cạnh tường đá bên phải, vùng đèn chiếu trắng mạnh lên tường; xe buýt nằm ngang ở giữa, người gần đầu xe bên phải, bên trái có vỉa hè và cột đèn.
- Nhận xét nhãn: Bus vis 0.98, person vis 1.00; box/mask chính khá sát. Một nhãn car màu xanh rất mỏng dưới đuôi bus, khó phân biệt phần xe thật với vùng tối từ RGB; cần kiểm tra instance và diện tích pixel.
- Cần cải thiện kịch bản: Bổ sung các mức phản sáng tường khác nhau, nhiều kích thước xe nền và tiêu chí rà soát các nhãn chỉ còn một dải pixel dưới xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Thiên lệch bố cục và đối tượng: 30/30 ảnh có xe buýt nằm ngang và một người đi bộ chính nhìn thấy toàn thân (vis 1.00 trên overlay); chỉ ảnh 16 và 28 có thêm người ngoài nhân vật chính. Bus thường lớn, kiểu xe và trang phục nhân vật lặp lại. (2) Chất lượng quan sát không đồng đều: phản sáng mặt đường, bóng tối, vùng sáng trên tường và đèn xe; đặc biệt ảnh 24, 25, 27 có người rất tối dù visibility hình học cao. Dấu hiệu mặt đường ẩm xuất hiện nhiều nhưng mưa đang rơi không rõ trong phần lớn ảnh. (3) Nhãn car cực nhỏ hoặc bị che gần hết xuất hiện ở một số ảnh (05, 07, 08, 13, 21, 25, 30); ảnh 26 có car rất xa. Các nhãn này khó xác nhận bằng RGB, cần QC theo diện tích mask và visibility. Nhãn bus/person chính nhìn chung khớp, chưa có bằng chứng về lỗi hệ thống của toàn bộ nhãn.
- Tình huống còn thiếu: Người bị che một phần thực sự (khác với người đứng trước bus hoặc chỉ tối), nhiều người đi bộ, đa dạng ngoại hình/trang phục, bus nhìn từ góc trước/sau hoặc chéo và ở nhiều khoảng cách, xe nền có kích thước và loại khác nhau, giao thông đông hơn, cảnh không có người để đối chứng, mưa lớn/sương rõ hơn, bối cảnh ban ngày/ngược sáng và các vị trí dừng xe hợp lý. Đã có cảnh đường cong, giao lộ, hầm và dưới cầu, nhưng các biến thể về đối tượng còn hạn chế.
- Đề xuất kịch bản cho lần chạy sau: Giữ một phần S-01 làm baseline, tạo các nhóm biến thể có kiểm soát: (a) nhiều góc camera và khoảng cách, bus đa dạng loại/màu và hướng; (b) đa dạng người, số lượng và mức che khuất, tách nhóm vis thấp/vừa/cao; (c) thay đổi đèn, độ mưa và sương, có nhóm ngoài trời và trong hầm, ví dụ thử mức mưa 20/42/70 và sương 0/12/35 trên thang CARLA 0–100 (giá trị đề xuất, chưa chạy); (d) nhiều mật độ xe, cảnh đối chứng không có người, kiểm tra vị trí xe không giao cắt hình học bất hợp lý. Cố định seed cho từng nhóm đối chứng, ghi metadata cấu hình; xuất RGB, instance/class mask, objects.json và overlay đồng bộ. QC riêng nhãn car rất nhỏ, vùng mask rời, đối tượng cắt biên; không tự động coi vis 1.00 là ảnh dễ, cũng không loại nhãn vis thấp chỉ dựa vào giá trị làm tròn.


> Phạm vi review: đối chiếu trực quan 30 ảnh RGB và 30 ảnh overlay (960 × 540) từ Day17_Data.zip; visibility được đọc từ chữ trên overlay, không tính lại. ZIP chỉ có RGB và overlay, không có objects.json, mask instance/class gốc hay cấu hình chạy. Các nhãn nhỏ và nhận xét về mask là đánh giá trực quan, chưa xác nhận bằng dữ liệu gốc; không kết luận chính xác lượng mưa, vận tốc hoặc lỗi hình học 3D từ ảnh tĩnh. Các đề xuất là phương án cho lần chạy sau, không phải kết quả mô phỏng đã thực hiện.
