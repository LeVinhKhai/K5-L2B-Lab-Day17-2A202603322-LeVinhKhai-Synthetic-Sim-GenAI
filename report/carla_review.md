# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, trời đen nhưng đèn đường yếu. Mặt đường ướt nhẹ, có vệt phản chiếu, nhưng không thấy hạt mưa hay vệt mưa nào. Nền: nhà gạch đỏ nhiều tầng bên trái, nhà hai tầng bên phải. Xe buýt nằm ngang chắn hết làn, đầu xe quay sang phải. Ước lượng theo chiều cao box (242 px, FOV 90°) thì xe chỉ cách camera khoảng 5 m, không phải 10–12 m. Người đi bộ đi ngang trước bánh trước, thấy toàn thân. Không có xe nào khác trong khung, dù `objects.json` liệt kê 16 actor. So với S-01: có buýt và người như yêu cầu, nhưng sai khoảng cách, thiếu mưa và mật độ quá thấp.
- Nhận xét nhãn: Box bus [224,73,579,242] ôm sát cả gương chiếu hậu, mask phủ kín thân xe, vis 0.986. Box person 42×128 sát dáng người, vis 1.0, giữ. 14 actor còn lại có `bbox: null` (bị che hết hoặc ngoài khung) nên không vẽ là đúng, nhưng khi export nên bỏ hẳn để không lẫn vào tập train. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt xa hơn, khoảng 10–12 m như kịch bản (hiện khoảng 5 m). Spawn thêm xe chạy ở làn đối diện để trong khung có xe con nhìn thấy được.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm. Đèn đường cao hắt vệt sáng dài trên mặt đường ướt, nên đây là ảnh có cảm giác mưa rõ nhất lô, dù vẫn không có vệt mưa. Đầu buýt gần như chạm bức tường đá ốp lục giác, đuôi xe lấn lên vỉa hè bên trái: vị trí khó xảy ra ngoài đời. Tán cây trên vỉa hè che một phần cửa sổ sau. Người đứng sát bánh trước, nửa thân dưới chồng lên lốp, áo nâu lẫn vào bóng gầm xe.
- Nhận xét nhãn: Bus vis 0.938, khớp với phần tán cây che. Box 659×271 vẫn bao trọn xe, đúng định nghĩa "phần nhìn thấy" vì cây chỉ che phần giữa thân. Person 48×145 sát. Người lẫn màu với bánh xe nên đây là mẫu khó cho detector, nên giữ. 39 actor còn lại đều null, không thiếu nhãn.
- Cần cải thiện kịch bản: Khi spawn xe buýt, kiểm tra waypoint có lane type là Driving, để thân xe không lấn vỉa hè hay đâm vào tường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, cột đèn cao hai bên. Khối nhà ở xa hơi mờ, tức sương (fog 12) có thể hiện ở hậu cảnh. Mặt đường bóng ướt nhưng không thấy mưa rơi. Buýt nằm ngang giữa khung, người đi giữa hai bánh và khá nhỏ (40×120). Không có xe nào khác dù đây là ngã tư.
- Nhận xét nhãn: Box bus và person đều sát (vis 0.987 / 0.999). 5 actor còn lại null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư nên có xe chờ đèn hoặc xe rẽ (traffic manager), như vậy mới tận dụng được bối cảnh. Tăng precipitation lên khoảng 70 để thấy vệt mưa dưới đèn đường.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm. Thân cây ven đường che phần đuôi buýt. Người đứng ngay sau thân cây, trước bánh sau, gần như chìm vào bóng (độ sáng trung bình vùng người khoảng 25/255). Bên phải, sau đầu buýt, có xe thể thao đỏ đang đỗ: một trong số ít ảnh có xe con nhìn thấy rõ. Mặt đường ướt, có ánh đèn tường phản chiếu.
- Nhận xét nhãn: Bus vis 0.926 do thân cây. Box vẫn ôm phần đuôi lộ ra sau cây, đúng. Person 44×123 sát, nhưng vis = 1.0 trong khi mắt người rất khó thấy: visibility chỉ đo che khuất hình học, không đo độ tối. Car 16 [774,227,129,39] sát, vis 1.0, giữ.
- Cần cải thiện kịch bản: Thêm thuộc tính độ sáng hoặc tương phản (ví dụ cờ `low_light`) vào nhãn để cân bằng hoặc lọc mẫu. Giữ ảnh này làm ca người khuất sau vật cản tĩnh.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt gần nhất lô: box 713×316, ước lượng khoảng 4 m, chiếm gần 3/4 khung. Bánh xe không có bóng đổ chạm đất, nhìn như xe lơ lửng. Bên phải là vỉa hè lát gạch, chậu hoa và quầy hàng màu đỏ, phía xa là nhà cao tầng. Người đứng giữa hai bánh, quay mặt về camera, đứng yên chứ không băng qua đường. Mặt đường ướt nhẹ, không thấy mưa.
- Nhận xét nhãn: Bus và person sát. Car 4 [444,295,77,5], vis 0.012, chỉ 55 px: đây là gầm của xe con nhìn qua khe dưới gầm buýt. Box cao 5 px là nhãn rác, cần lọc. Quầy hàng đỏ là đồ vật tĩnh, không phải xe, nên không tính là thiếu nhãn.
- Cần cải thiện kịch bản: Lùi buýt ra 10–12 m. Kiểm tra độ cao z khi spawn để bánh xe chạm mặt đường. Cho người đi bộ có vận tốc ngang (đang băng qua) thay vì đứng yên.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Giao lộ tối. Bên phải là nhà mái đỏ và hàng rào, bên trái là cột đèn. Mặt đường gần như khô, rất ít phản chiếu, không khớp với mưa 42. Đầu buýt sát mép phải khung, người đi trước bánh trước. Không có xe hay người nào khác.
- Nhận xét nhãn: Box sát (bus vis 0.985, person 1.0). 10 actor null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thời tiết không đồng nhất giữa các frame, có ảnh ướt có ảnh khô. Cố định `wetness` và `precipitation_deposits` ở mức cao (khoảng 60–80) để mọi frame đều có vũng nước.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm. Tòa nhà gạch đỏ bên phải, cây và cột đèn bên trái. Một xe con đen đỗ ở mép trái khung. Dưới gầm buýt có vệt đèn hậu đỏ phản chiếu trên mặt đường ướt: có một xe con đứng ngay sau buýt, đúng ý "xe con phía trước bị buýt che" của S-01. Người đi trước bánh trước.
- Nhận xét nhãn: Car 12 [0,233,207,71] vis 0.935 chạm mép trái ảnh, nên gắn `truncated`. Car 7 [428,283,82,18] vis 0.183 là phần xe nhìn qua gầm buýt: box dẹt, ít thông tin, nên lọc hoặc ít nhất gắn occluded. Bus và person sát.
- Cần cải thiện kịch bản: Đây là frame gần đúng tinh thần kịch bản nhất. Nên ghi thêm các frame sau, khi xe con bị che lăn bánh và ló đầu ra khỏi đuôi buýt (vis 0.3–0.7).

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Dưới cầu hoặc trong hầm: trụ bê tông lớn bên trái, tường gạch men trắng với đèn huỳnh quang chói bên phải. Trong hầm không có mưa nên lệch với S-01, dù mặt đường vẫn ướt loang lổ. Buýt hơi chéo, đuôi gần camera hơn đầu. Người đứng trước bánh sau, cạnh trụ. Ánh đèn hậu đỏ hắt lên trụ.
- Nhận xét nhãn: Bus và person sát. Car 2 [240,286,38,9] vis 0.031, chỉ 185 px, nằm dưới gầm buýt: lọc.
- Cần cải thiện kịch bản: Loại các điểm spawn có mái che khỏi kịch bản mưa, hoặc tách thành một kịch bản riêng "hầm, đèn huỳnh quang".

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Buýt rất gần (box 614×275, khoảng 4,6 m). Đầu xe dính sát mặt tiền tòa nhà trắng bên phải, nhìn như xuyên vào tường. Bên trái là khu nhà xa hơi mờ sương, trên mặt đường có vạch vàng hình tròn. Người đi trước bánh trước. Mặt đường ướt nhẹ.
- Nhận xét nhãn: Box sát, mask buýt kết thúc đúng ở mép nhà. 6 actor còn lại null, không có xe hay người khác thấy được, không thiếu nhãn.
- Cần cải thiện kịch bản: Khi spawn, kiểm tra bounding box của buýt có chồng lên mesh công trình không. Nếu chồng thì spawn lại hoặc dịch xe ra giữa lòng đường.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong gần bùng binh, có dải cỏ và bó vỉa, nhà gỗ và cây phía sau. Khá tối (độ sáng trung bình khoảng 70). Buýt hơi xoay. Người đứng chồng lên bánh sau, áo nâu lẫn với lốp. Mặt đường khá khô, không thấy mưa.
- Nhận xét nhãn: Box bus 604×255 và person 45×129 sát. Frame này chỉ có 5 actor, tức gần như không có giao thông nền.
- Cần cải thiện kịch bản: Bối cảnh đường cong tốt cho độ đa dạng. Nhưng cần đảm bảo spawn đủ 40 xe và 20 người như cấu hình, vì frame này chỉ có 5 actor.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Giao lộ. Bên phải là tường gạch và cây lá vàng, cột đèn đen. Hậu cảnh mờ sương. Người đi giữa hai bánh. `objects.json` chỉ có 3 actor (buýt, người, 1 xe con bị che): không có xe hay người nền nào.
- Nhận xét nhãn: Box sát. Actor null duy nhất là xe con bị buýt che hoàn toàn, không vẽ là đúng.
- Cần cải thiện kịch bản: Traffic manager không chạy ở frame này. Phải bật lại spawn NPC và kiểm tra số actor ≥ 40 trước khi ghi frame.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Buýt rất gần (box 680×302, khoảng 4,2 m). Bên phải là dãy chung cư có cửa garage. Người đứng trước bánh sau, thân chồng lên lốp và logo CARLA. Ảnh khá sáng (trung bình 103), đường ướt nhẹ.
- Nhận xét nhãn: Person 52×146 sát, bus đúng. 36 actor nhưng chỉ 2 thấy được, không thiếu nhãn.
- Cần cải thiện kịch bản: Buýt quá gần camera nên cần đẩy ra xa. Ngoài ra nên random góc xoay buýt (±20–30°) để không phải frame nào cũng thấy xe đúng ngang.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, có đèn đường. Đèn gắn trên tường đá bên phải bị cháy sáng (overexposed) ngay cạnh đầu xe. Phía xa là nhà dân. Đường ướt, có phản chiếu. Người nhỏ (36×113) đứng trước bánh trước.
- Nhận xét nhãn: Car 17 [222,235,23,29] vis 0.265 là xe phía sau đuôi buýt lộ một góc nhỏ, khoảng 20 px, đúng ngưỡng: có thể giữ nếu gắn occluded. Car 2 [256,284,80,6] vis 0.028 dưới gầm: lọc. Bus và person sát.
- Cần cải thiện kịch bản: Chỉnh exposure hoặc gamma của camera (hoặc giảm cường độ đèn tường) để không cháy sáng. Vị trí này lặp lại ở ảnh 30, cần đổi điểm spawn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm. Tường gạch ốp bên phải, cột đèn bên trái. Một xe thể thao đỏ đỗ ngay sau đầu buýt, cùng kiểu với xe ở ảnh 04. Người đi trước phần đuôi buýt. Mặt đường khá khô.
- Nhận xét nhãn: Car 14 [779,227,181,59] vis 0.968: mép phải box chạm đúng mép ảnh (779 + 181 = 960), nên gắn `truncated`. Box sát. Bus và person sát.
- Cần cải thiện kịch bản: Đa dạng hóa blueprint xe con (màu, kiểu dáng). Hiện các xe nhìn thấy được lặp lại vài mẫu.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá bên phải, cây và nhà xa bên trái. Người vừa bước qua đầu xe buýt, đứng sát mép đầu xe: đây là thời điểm "người ló ra từ sau xe", gần với ca nguy hiểm nhất. Đường ướt.
- Nhận xét nhãn: Person 38×122 vis 0.999: đứng sát xe nhưng không hề bị che. 43 actor nhưng chỉ 2 thấy được. Box sát.
- Cần cải thiện kịch bản: Ghi thêm các frame trước đó, khi người còn khuất một nửa sau đầu xe (vis 0.3–0.6). Đó mới đúng là ca hiếm mà S-01 cần.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư có vườn cây, ghế băng, thùng rác. Có người thứ hai: một phụ nữ áo xanh đứng trên vỉa hè bên phải, khác hẳn mẫu người áo nâu lặp lại ở các ảnh khác. Người chính đứng trước bánh trước. Ảnh khá sáng.
- Nhận xét nhãn: Person 7 [759,187,53,187] sát, vis 1.0. Person 3 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Frame đa dạng nhất về người đi bộ. Nên spawn walker gần camera (trong bán kính khoảng 30 m) để 20 walker cấu hình thực sự xuất hiện trong khung.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Buýt gần (box 656×298, khoảng 4,3 m). Bên phải là tường gạch và cây. Người đứng trước bánh sau, đi sang trái. Vạch vàng phản chiếu trên mặt đường ướt. Chỉ có 3 actor trong frame.
- Nhận xét nhãn: Box sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bật spawn giao thông nền. Đổi blueprint người đi bộ, vì đây vẫn là mẫu người áo nâu xuất hiện ở hầu hết các ảnh.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Buýt gần (726×292). Trên mặt đường có mũi tên quay đầu. Hàng rào gỗ và cây bên phải. Người đi giữa hai bánh. Mặt đường ướt, sáng.
- Nhận xét nhãn: Box sát. 28 actor, chỉ 2 thấy được.
- Cần cải thiện kịch bản: Buýt đậu ngang ngay trên làn có mũi tên quay đầu là bất hợp lý. Nên đặt buýt đang quay đầu (xoay 30–60°) cho hợp với vạch đường.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu đang đỏ, dãy nhà gạch có ban công sáng đèn. Người đi trước bánh trước, đi nghiêng nên box hẹp (27×126). Đường ướt, có vũng nước.
- Nhận xét nhãn: Person rộng 27 px, vẫn trên ngưỡng 20 px nên giữ. Box sát. Bus vis 0.988.
- Cần cải thiện kịch bản: Đèn đỏ mà không có xe dừng chờ, nên thêm vài xe dừng ở vạch để có mật độ và che khuất tự nhiên.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới đường ray trên cao. Trụ bê tông tròn sát đầu buýt, tường gạch đỏ bên phải. Người ngay trước bánh trước. Bánh trước không có bóng đổ chạm đất, nhìn như lơ lửng. Có mái che nên không có mưa.
- Nhận xét nhãn: Box sát. 16 actor, 2 thấy được.
- Cần cải thiện kịch bản: Lại thêm một frame có mái che (cùng nhóm với 08, 22, 23, 24, 26). Giới hạn các frame này dưới khoảng 10% lô mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Một xe con đen bật đèn pha, lộ nửa đầu xe phía sau đuôi buýt. Phía xa là kết cấu cầu và nhà. Người đứng trước bánh sau, box người chồng lên box xe con. Đường ướt, có phản chiếu đèn pha.
- Nhận xét nhãn: Car 4 [49,234,129,77] vis 0.58 sát, nên gắn occluded. Car 2 [307,294,6,2] vis 0.001, 9 px: rác, lọc. Bus và person sát.
- Cần cải thiện kịch bản: Ca "xe ló ra từ sau buýt" rất tốt. Nhân thêm biến thể (xe ló từ đầu xe, xe đang chạy ra).

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm. Trụ bê tông lớn che đuôi buýt (vis 0.862), đèn huỳnh quang trần, tường gạch men trắng. Đầu xe sát tường. Người đứng trước bánh trước, khá tối (khoảng 35/255). Không có mưa.
- Nhận xét nhãn: Box bus bắt đầu từ x = 230, tức không tính phần đuôi bị trụ che: đúng định nghĩa phần nhìn thấy. Person sát.
- Cần cải thiện kịch bản: Cũng như 08: loại hầm khỏi kịch bản mưa, hoặc gom vào một kịch bản riêng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Sáng nhất lô (trung bình 114), dưới kết cấu cầu. Bên phải là nhà gạch có cửa kính xanh, bên trái là hàng rào cây và ghế. Đuôi buýt lấn lên vỉa hè. Người đi giữa hai bánh. Không thấy mưa. Chỉ có 3 actor.
- Nhận xét nhãn: Box sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Có mái che và không có giao thông nền. Đây là frame nên lọc khỏi lô "đêm mưa", hoặc chạy lại ở điểm spawn ngoài trời.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm, đèn trần vàng, không có mưa: không khớp với S-01. Trụ bê tông che khoảng 1/3 thân xe buýt. Người đứng sát chân trụ, trong vùng tối (độ sáng khoảng 5/255), gần như không nhìn thấy. Bánh trước không chạm đất rõ ràng.
- Nhận xét nhãn: Bus vis 0.66, box bao cả phần ở hai bên trụ. Person 53×150 khớp dáng, nhưng vis 1.0 trong khi mắt thường gần như không thấy. Nên giữ làm ca khó và gắn cờ `low_light`.
- Cần cải thiện kịch bản: Nếu giữ ca hầm thì gom vào kịch bản riêng. Muốn đúng S-01 thì chọn điểm spawn ngoài trời để có mưa thật.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh ngoài trời tối nhất lô (trung bình 40). Vạch qua đường ở tiền cảnh, bùng binh cỏ, nhà mái đỏ. Người gần như chỉ là một bóng đen (độ sáng khoảng 10). Xe con đỏ bật đèn sau đầu buýt. Buýt đỗ ngay sau vạch qua đường; người đi trước buýt nhưng không đi trên vạch.
- Nhận xét nhãn: Person vis 1.0 nhưng gần như vô hình, đúng về hình học nhưng là mẫu rất khó. Car 6 [664,235,57,36] vis 0.457 sát. Car 2 3×3 px: lọc.
- Cần cải thiện kịch bản: Cho người băng qua đúng trên vạch kẻ, và tăng đèn đường hoặc bật đèn pha xe ego để người còn nhận ra được.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu có kết cấu gỗ và thép. Trụ bên trái, bồn hoa gạch đỏ bên phải. Người đi giữa hai bánh. Phía xa dưới cầu có một xe rất nhỏ. Mặt đường ướt.
- Nhận xét nhãn: Car 4 [113,230,9,4] vis 1.0 nhưng chỉ 9×4 px, dưới ngưỡng 20 px: lọc. Bus và person sát.
- Cần cải thiện kịch bản: Tiếp tục là frame có mái che. Cần lọc box nhỏ hơn 20 px ngay trong bước export.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Hẻm rất tối (trung bình 31). Khối tường đen bên trái che nửa sau xe buýt (vis 0.797), tường đá bên phải. Người đứng ngay mép tường, độ sáng khoảng 7, gần như vô hình. Có một vệt sáng trên mặt đường dưới chân người. Người có khuất, nhưng khuất bởi tường chứ không phải bởi xe buýt.
- Nhận xét nhãn: Bus box bắt đầu từ x = 342, đúng phần nhìn thấy. Person 29×131 vis 1.0, nhưng về mặt nhận thức gần như không thể thấy. Giữ làm ca khó và gắn cờ ánh sáng yếu.
- Cần cải thiện kịch bản: Tăng đèn đường hoặc bật đèn pha xe ego. Muốn ca người khuất đúng nghĩa thì cho người khuất sau buýt chứ không phải sau tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố chung cư có garage. Người chính vừa bước ra khỏi đầu xe buýt. Có người thứ hai (áo ca rô) trên vỉa hè bên phải, ở xa hơn: tạo được độ sâu. Đường ướt nhẹ.
- Nhận xét nhãn: Person 29 [904,207,40,92] sát, cách mép phải 16 px, chưa bị cắt. Person 3 và bus sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Frame tốt. Nên có thêm người ở nhiều khoảng cách khác nhau và có cả người đi ngược chiều.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và cột đèn. Người đứng chồng lên bánh sau. Dưới gầm có vệt đỏ phản chiếu, là đèn hậu của xe con bị buýt che. Đường ướt.
- Nhận xét nhãn: Xe con chính có vis 0, không vẽ box là đúng. Person 40×131 và bus sát.
- Cần cải thiện kịch bản: Thêm frame xe con đó lộ ra một phần (vis 0.2–0.6) để mô hình học được ca xe bị che.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải với đèn tường cháy sáng, gần như cùng địa điểm với ảnh 13. Cột đèn bên trái, nhà xa. Người đứng trước bánh trước. Đường ướt.
- Nhận xét nhãn: Car 2 [295,278,81,11] vis 0.094, chỉ thấy qua gầm buýt: lọc. Bus và person sát.
- Cần cải thiện kịch bản: Nền lặp với ảnh 13. Nên tăng số điểm spawn khác nhau (dùng nhiều spawn point hoặc nhiều town) để tránh trùng địa điểm.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố cục gần như giống hệt nhau, không đa dạng.** Cả 30/30 ảnh đều là cùng một chiếc Fuso Rosa trắng đậu ngang, nằm giữa khung (tâm box x ≈ 376–588). Xe chỉ cách camera khoảng 4–6 m (ước lượng từ chiều cao box 216–316 px với FOV 90°, thân xe cao khoảng 2,6 m), không phải 10–12 m như kịch bản. 28/30 ảnh chỉ có đúng một người đi bộ, cùng một mẫu người áo nâu, luôn đứng trước xe, vis ≈ 1.0, cao 113–163 px. Chỉ ảnh 16 và 28 có thêm người thứ hai. Các địa điểm cũng lặp (13 và 30 gần như cùng bức tường có đèn), và có 7 ảnh nằm dưới cầu hoặc trong hầm (08, 20, 22, 23, 24, 26, 27).
  2. **Thời tiết và mật độ không đạt cấu hình.** Mưa 42 hầu như không nhìn thấy: không có vệt hay hạt mưa, mặt đường chỉ ướt ở mức khác nhau, có ảnh gần như khô (06, 10, 14). Các ảnh trong hầm thì mưa không có tác dụng. Về mật độ, `objects.json` có 3–43 actor mỗi frame (4 frame chỉ có 3 actor: 11, 17, 23, 24), nhưng số xe con nhìn thấy được chỉ 0–2, trái với cấu hình "tối đa 40 xe, 20 người". Xe con chính "phía trước" thường bị buýt che hoàn toàn.
  3. **Nhãn đúng hình học nhưng có rác và thiếu thông tin cần thiết.** Đối chiếu `instance/` cho thấy bbox, lớp và số pixel khớp 100% với mask. Vấn đề nằm ở chỗ có 8 box xe rất nhỏ hoặc gần như bị che hết cần lọc: 05 (77×5, vis 0.012), 07 (82×18, 0.18), 08 (38×9), 13 (80×6), 21 (6×2), 25 (3×3), 26 (9×4), 30 (81×11), và ca ranh giới ở 13 (23×29, 0.27). Phần lớn là xe nhìn qua khe dưới gầm buýt. Ngoài ra, visibility chỉ đo che khuất hình học, nên các người gần như vô hình vì quá tối (24, 25, 27, độ sáng 5–10/255) vẫn có vis = 1.0. Thiếu cờ `truncated` cho xe chạm mép ảnh (07, 14), và rất nhiều actor `bbox: null` (tới 41/43) bị để lẫn trong file nhãn.
- Tình huống còn thiếu:
  - Người **khuất một phần sau xe buýt** hoặc vừa ló ra (vis 0.2–0.7): đây là trọng tâm của S-01 nhưng không có ảnh nào. Ảnh 15 và 28 chỉ có người đã bước ra hẳn.
  - Trẻ em, nhiều người băng qua cùng lúc, người cầm ô hay đi xe hai bánh, người băng đúng vạch qua đường.
  - Xe buýt ở góc xoay khác (đang rẽ, quay đầu, đi cùng chiều), ở khoảng cách 10–20 m, và xe buýt đang chạy.
  - Xe con ló ra từ sau buýt (chỉ có ảnh 21), giao thông đông và xe dừng chờ đèn đỏ (19).
  - Mưa lớn thấy rõ (vệt mưa, giọt nước trên ống kính), sương mù dày, ngược sáng hoặc lóa đèn pha xe đối diện.
- Đề xuất kịch bản cho lần chạy sau:
  1. Dùng nhiều seed và spawn point (hoặc thêm Town05/Town10HD). Loại điểm có mái che khỏi kịch bản mưa, hoặc tách thành kịch bản S-01b "hầm".
  2. Thời tiết: `precipitation` 70–90, `precipitation_deposits` 60–80, `wetness` 80, `fog_density` 10–30, mặt trời −20° đến −30° để ra đêm thật. Bật đèn pha xe ego.
  3. Xe buýt: khoảng cách random 8–20 m, góc yaw random trong khoảng ±45° so với phương ngang. Kiểm tra va chạm với mesh tĩnh và độ cao z khi spawn để không xuyên tường, không lơ lửng, không lấn vỉa hè.
  4. Người đi bộ: random blueprint (có trẻ em), 1–4 người mỗi frame. Cho người xuất phát từ sau đuôi hoặc đầu buýt và đi ngang với tốc độ 1–1,5 m/s. Ghi frame liên tục để có đủ các mức visibility 0.2–1.0.
  5. Bật Traffic Manager và kiểm tra trước khi ghi: ít nhất 40 xe trong bán kính 80 m, ít nhất 20 walker trong bán kính 40 m.
  6. Khi export nhãn: bỏ actor `bbox: null`, lọc box nhỏ hơn 20 px hoặc vis < 0.1, gắn `occluded` khi vis < 0.7, gắn `truncated` khi box chạm mép ảnh, và thêm chỉ số độ sáng vùng vật để đánh dấu ca `low_light`.
