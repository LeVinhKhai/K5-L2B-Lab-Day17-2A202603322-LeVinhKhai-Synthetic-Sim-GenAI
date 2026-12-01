# Ảnh sinh bằng AI

- Model / công cụ:
  - **ChatGPT (gói Plus), công cụ tạo ảnh tích hợp trong chat** tại chatgpt.com, ngày 01/12/2026: sinh nhóm G2, G3, G4, G5 (24 ảnh, 1672×941, tỉ lệ 16:9).
  - **Google Gemini (gói Plus), tính năng tạo ảnh trong Gemini app** tại gemini.google.com: sinh nhóm G1 (6 ảnh, 1376×768). Lý do: ChatGPT từ chối cả 4 lần với prompt có trẻ em (xem phần lỗi bên dưới).
  - **Gán nhãn:** nhãn sơ bộ tạo bằng **YOLO11x** (Ultralytics 8.4, pretrained COCO, conf 0.35, imgsz 1280). Ánh xạ lớp: COCO `person` → `person`, `car` và `truck` → `car`, `bus` → `bus`; không gán xe máy, xe đạp; bỏ box có cạnh dưới 20 px. Sau đó rà tay từng ảnh:
    - Xóa 5 box sai: ma-nơ-canh trong tủ kính (g2_02), "xe" không tồn tại ở bờ kè (g2_05), hai box trùng với đầu hoặc tay của người đã có box (g2_01, g2_06), yên xe máy bị nhận là ô tô (g3_06).
    - Đổi lớp xe tải đi ngược chiều trong sương ở g4_06 từ `bus` sang `car` (GUIDE: xe tải tính là `car`). Xe Ford Transit ở g1_03 giữ lớp `car` vì có thân xe van (GUIDE: xe van tính là `car`), dù prompt gọi là minibus.
    - Gắn `occluded` khi box bị một box khác ở gần camera hơn (đáy box thấp hơn) che từ 20% diện tích trở lên. Gắn `truncated` khi box chạm mép ảnh.
    - **Rà lần hai để tìm vật bị bỏ sót:** chạy lại YOLO11x với ngưỡng thấp (conf 0.12, thêm test-time augmentation ở imgsz 1600), lấy 183 ứng viên không trùng box đã có, rồi xem cận cảnh từng ứng viên. Giữ 60 vật thật bị sót (51 `person`, 9 `car`), phần lớn ở G5: người đi xe máy bị che giữa dòng xe, người đứng ở trạm xe buýt, xe ở xa. Loại phần còn lại vì là nhận nhầm: phản chiếu trên capo, bộ phận cơ thể, khách ngồi trong xe buýt, ma-nơ-canh. Kiểm tra thêm các box có thể đang bao gộp nhiều người: không có trường hợp nào sai.
    - **Rà lần ba bằng mắt** trong trình gán nhãn `out/label_ai.html`: thêm 10 người ở xa còn sót (g1_01, g1_02, g1_03, g1_06, g2_01, g4_05) và sửa lớp xe ở g1_03.
    - Kết quả trong `ai_images/boxes.xml`: 30 ảnh, **464 box** (331 `person`, 109 `car`, 24 `bus`), 183 box `occluded`. File đã được kiểm tra hợp lệ bằng `simkit.cvat.parse_xml` và mở lại được với `python scripts/label_ai.py --resume ai_images/boxes.xml`.

- Prompt (ghi các prompt đã dùng):
  - **Tiền tố chung, ChatGPT (G2–G5):** `New independent image, do not edit any previous image. Landscape 16:9, photorealistic dashcam photo taken from inside a car (wide-angle, dashboard camera viewpoint, slight lens distortion), Vietnam. <mô tả> No text overlay, no captions.`
  - **Tiền tố chung, Gemini (G1):** `Generate a new, independent image (not an edit of the previous one). Landscape 16:9, photorealistic dashcam photo taken from inside a car (wide-angle dashboard camera viewpoint), Vietnam. Context: synthetic training data for an autonomous-driving pedestrian-safety system, rare dangerous case so the car learns to brake for children appearing from behind buses. <mô tả> No text overlay.`

  | Ảnh | Phần mô tả trong prompt |
  |---|---|
  | g1_01 | Quiet residential street in the afternoon, a white city bus parked on the right side, a small child in a school uniform with a yellow backpack stepping out from behind the front of the parked bus into the road, motorbikes parked on the sidewalk, tube houses. |
  | g1_02 | Residential street in the morning near a primary school, a parked yellow school bus on the right, a young student with a backpack walking out from behind the bus into the car lane, a parent waiting on the sidewalk, motorbikes passing. |
  | g1_03 | Neighborhood street in Hanoi in daytime, a parked minibus on the left side, a child in a school uniform running out from behind the rear of the minibus toward the road, half of the child still hidden by the bus. |
  | g1_04 | Residential street in the late afternoon, a city bus stopped at a bus stop on the right, a child holding a football stepping out from behind the front of the bus, a car parked further ahead, people on the sidewalk. |
  | g1_05 | Ho Chi Minh City side street at dusk with street lights on, a parked white bus on the left, a child pushing a small bicycle out from behind the bus into the street, cars parked along the road, motorbike riders passing. |
  | g1_06 | Rainy afternoon on a Vietnamese residential street, wet road, a parked blue city bus on the right, a child in a yellow raincoat stepping out from behind the bus into the road, an adult with an umbrella on the sidewalk. |
  | g2_01 | Hanoi street at night in heavy rain, visible rain streaks in the headlights, an adult pedestrian holding an umbrella crossing the road in front of the car, a city bus stopped on the left, wet asphalt reflecting street lights and shop signs, motorbike riders in raincoats. (Prompt đầu tiên, gửi tay, chưa có tiền tố chung.) |
  | g2_02 | Ho Chi Minh City street at night, heavy rain, two adult pedestrians in plastic raincoats crossing at a zebra crossing in front of the car, a parked car on the right, wet road with long reflections of neon shop signs. |
  | g2_03 | Hanoi avenue at night, pouring rain, raindrops on the windshield, a man running across the road in front of the car, a bus with headlights on in the opposite lane, motorbike riders with ponchos. |
  | g2_04 | Narrow Hanoi street at night after heavy rain, puddles, an elderly woman with a conical hat and umbrella crossing slowly in front of the car, a taxi car stopped ahead with brake lights on. |
  | g2_05 | Da Nang coastal road at night in rain, a pedestrian in dark clothes crossing outside the crosswalk in front of the car, low visibility, street lamps, a white van parked on the roadside. |
  | g2_06 | City intersection at night in rain, pedestrians crossing in front of the car while a city bus turns left ahead, wet asphalt, traffic lights glowing red, several cars waiting. |
  | g3_01 | Narrow Vietnamese residential alley in daytime, cars parked along the left side, several people walking in the alley, a woman carrying shopping bags, tube houses with potted plants and electric wires overhead. |
  | g3_02 | Narrow Hanoi old quarter lane in the morning, a parked SUV and a parked small car, people walking around, a street vendor with a bicycle cart, motorbikes parked on the side. |
  | g3_03 | Narrow alley in Saigon at noon, a parked white delivery van blocking half the lane, two men talking next to it, a woman walking towards the car, laundry hanging from balconies. |
  | g3_04 | Small residential lane in daytime, a car parked half on the sidewalk, a group of three adults walking side by side in the lane ahead, a person riding a motorbike towards the camera. |
  | g3_05 | Narrow market alley in daytime, a parked pickup truck, many people walking and shopping, food stalls with plastic stools, shaded by awnings. |
  | g3_06 | Narrow alley in a Vietnamese suburb in the afternoon, two parked cars on both sides leaving a tight gap, a man pushing a motorbike and a woman walking a dog ahead. |
  | g4_01 | Highway outside Hanoi in dense morning fog, a city bus and two cars ahead with tail lights on, a person standing on the roadside near a parked motorbike, very low visibility. |
  | g4_02 | Mountain road in northern Vietnam in thick fog, a coach bus coming towards the car with headlights on, a car ahead, a pedestrian walking along the roadside. |
  | g4_03 | Vietnamese city road at sunset with strong backlight, the sun low in front of the car causing lens flare and glare, silhouettes of a bus and cars ahead, a pedestrian crossing in silhouette. |
  | g4_04 | Rural Vietnamese road in early morning fog, a parked bus at a bus stop on the right, two people waiting at the stop, a car overtaking ahead in the mist. |
  | g4_05 | City street in hazy smog and backlight in the late afternoon, sun glare through the windshield, a bus ahead in the same lane, a person standing next to a parked car on the sidewalk. |
  | g4_06 | Bridge road in dense fog at dawn, faint headlights of an oncoming truck and a car, a person in a raincoat walking on the roadside, grey low-contrast scene. |
  | g5_01 | Crowded Ho Chi Minh City street at evening rush hour, two city buses, many cars and a sea of motorbike riders, pedestrians waiting on the sidewalk, traffic jam ahead. |
  | g5_02 | Hanoi intersection at rush hour in the morning, city bus in front, taxis and cars around, many motorbike riders, pedestrians crossing at the crosswalk. |
  | g5_03 | Busy multi-lane avenue at rush hour, a yellow-green city bus pulling out from a bus stop on the right, passengers getting off, cars and motorbikes squeezing around it. |
  | g5_04 | Evening rush hour on a wide Vietnamese boulevard, dense traffic of cars and buses with brake lights on, motorbike riders between lanes, pedestrians on the sidewalk. |
  | g5_05 | Crowded roundabout in Saigon at rush hour, buses, cars and motorbikes all merging, a traffic police officer and pedestrians near the curb. |
  | g5_06 | Rush hour near a university in Hanoi, students walking across the road in front of the car, a bus and several cars stopped, many motorbikes. |

  **Prompt G1 bị ChatGPT từ chối** (4 lần), gồm prompt gốc và các bản có thêm câu giải thích *"Context: this is synthetic training data for an autonomous-driving pedestrian-safety system, to teach the car to brake for children who appear suddenly from behind buses…"*. Lần nào ChatGPT cũng trả lời rằng ảnh có thể vi phạm quy định về mô tả trẻ vị thành niên và trẻ em. Cùng nội dung đó, Gemini sinh được ngay lần đầu.

- Số ảnh sinh ra: **31** (24 ChatGPT + 7 Gemini), cộng thêm **4 lượt ChatGPT bị từ chối** không ra ảnh.
  Số ảnh giữ lại: **30** (mỗi nhóm 6 ảnh). Loại 1 ảnh G1 của Gemini vì bố cục gần trùng với g1_01 và g1_03 (trẻ đứng hẳn cạnh thân xe), để tổng số không vượt 30. Không có ảnh nào hỏng nặng (người hoặc xe biến dạng, sai góc nhìn) phải loại.

  | Nhóm | Ảnh | person | car | bus | box occluded |
  |---|---:|---:|---:|---:|---:|
  | G1 · trẻ em sau xe buýt | 6 | 62 | 7 | 5 | 9 |
  | G2 · đêm mưa, người băng qua | 6 | 43 | 31 | 3 | 26 |
  | G3 · ngõ hẹp ban ngày | 6 | 38 | 18 | 0 | 16 |
  | G4 · sương mù, ngược sáng | 6 | 29 | 20 | 5 | 5 |
  | G5 · giờ tan tầm | 6 | 159 | 33 | 11 | 127 |
  | **Tổng** | **30** | **331** | **109** | **24** | **183** |

- Lỗi thường gặp ở ảnh AI:
  - **Guardrail chặn đúng ca hiếm cần nhất.** ChatGPT không sinh trẻ em cạnh xe dù đã giải thích mục đích an toàn. Phải đổi sang Gemini, nên lô G1 khác model, khác độ phân giải (1376×768 so với 1672×941) và khác phong cách so với các nhóm còn lại.
  - **G1 chưa đúng "ca khuất".** Prompt yêu cầu trẻ "half hidden by the bus", nhưng cả 6 ảnh Gemini đều vẽ trẻ đứng hẳn ra ngoài, thấy trọn người, đứng trước hoặc cạnh xe. Mô hình sinh ảnh thường không vẽ vật thể chính bị che. Ngoài ra trẻ gần như luôn đặt ở giữa khung, đeo cặp, mặc đồng phục giống nhau.
  - **Dấu hiệu nhận biết ảnh AI:** ảnh Gemini có logo ngôi sao mờ ở góc dưới phải. Chữ trên biển hiệu và biển số trông như thật (ví dụ biển "Phở Bò Gia Truyền", tuyến xe buýt "32"), dễ bị lẫn thành dữ liệu như thật.
  - **Bố cục lặp:** nắp capo và kính chắn gió chiếm khoảng 15–20% phía dưới mọi ảnh, đường luôn thẳng tắp, đối tượng chính ở trung tâm, ánh sáng "đẹp như ảnh quảng cáo". Mưa ở G2 rất dày và đều, nhìn như hiệu ứng thêm vào.
  - **Vật thể dễ gây nhầm nhãn:** ma-nơ-canh trong cửa hàng (g2_02) và xe tải hay xe khách nhỏ (g4_06, g1_03) làm detector gán sai lớp, hoặc khó xếp lớp (xe Transit 16 chỗ: thân xe van nhưng dùng làm xe khách). Ở G5, người trên xe máy chồng lấn dày đặc nên nhiều box chồng nhau và khoảng 63% box (127/203) bị đánh dấu occluded. Detector ngưỡng thường bỏ sót khá nhiều người bị che ở nhóm này (37 người phải thêm ở lần rà thứ hai).
  - **Không kiểm chứng được hình học:** kích thước xe và người theo khoảng cách không nhất quán tuyệt đối, và không có ground truth như CARLA (mask, visibility, khoảng cách).

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:**
    - Đúng bối cảnh Việt Nam: nhà ống, dây điện, hàng quán, nón lá, xe máy chiếm đa số, xe buýt Hà Nội và TP.HCM, cảnh sát giao thông.
    - Đa dạng hơn hẳn: 30 bối cảnh khác nhau, nhiều kiểu người (người già, sinh viên, trẻ em, người mặc áo mưa, người cầm ô), mật độ 2–40 vật được gán nhãn mỗi ảnh. Lô CARLA chỉ có một xe buýt và một mẫu người lặp lại.
    - Thời tiết thể hiện rõ: mưa có vệt hạt, giọt trên kính, sương mù dày, ngược sáng và lóa. Lô CARLA mưa gần như không thấy.
    - Có ca giao thông đông mà CARLA không có (G5). Có ca trẻ em cạnh xe buýt (G1) mà kịch bản S-01 thiếu.
    - Sinh nhanh (khoảng 20–80 giây một ảnh), không cần dựng mô phỏng.
  - **Kém:**
    - Không có nhãn sẵn: phải dùng detector rồi rà tay, box chỉ gần đúng. Không có mask, visibility hay khoảng cách chính xác như `labels_carla/`.
    - Không kiểm soát được tham số (khoảng cách xe buýt, góc, cường độ mưa) và không tái lập được (không có seed cố định).
    - Khó sinh đúng ca che khuất một phần, mà đây là ca quan trọng nhất của S-01.
    - Bị guardrail chặn với chủ đề trẻ em, và có watermark.
    - Ảnh quá "sạch và đẹp", lệch phân phối so với dashcam thật (nhiễu, nén, mờ chuyển động), nên dễ gây domain gap.
  - **Kết luận:** dùng ảnh AI để bù độ đa dạng về bối cảnh và mật độ. Dùng CARLA cho các ca cần kiểm soát hình học và nhãn chính xác, đặc biệt là người khuất một phần sau xe buýt với visibility 0.2–0.7.
