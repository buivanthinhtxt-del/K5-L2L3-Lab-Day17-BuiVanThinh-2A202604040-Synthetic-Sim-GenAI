# Ảnh sinh bằng AI

- **Model / công cụ:**
  - `gemini-3.1-flash-image` (13 ảnh giữ lại: `g2_01`–`g2_03`, `g2_05`, `g3_01`–`g3_03`, `g4_02`–`g4_04`, `g5_01`–`g5_03`).
  - `Google Flow` (Image mode, tỷ lệ 16:9, 12 ảnh giữ lại: `g1_01`–`g1_05`, `g2_04`, `g3_04`–`g3_05`, `g4_01`, `g4_05`, `g5_04`–`g5_05`).
  - *(Thử nghiệm trước đó với `stable-diffusion-v1-5` trên Google Colab nhưng chất lượng kém, xe/người biến dạng và sai góc nhìn nên đã loại bỏ hoàn toàn.)*

- **Prompt (ghi các prompt đã dùng):**
  - **G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ):**
    - `g1_01`–`g1_02`: `Photorealistic first-person car dashcam view through windshield on a Vietnamese city street, blue/green city bus parked at right curb, schoolboy/schoolgirl with backpack stepping out from behind the parked bus, motorbikes ahead, no UI.`
    - `g1_03`–`g1_05` (đã chỉnh lại prompt để đúng hướng bị xe buýt che khuất): `Real car dashcam photograph through windshield, Vietnamese street, a blue/yellow/green city bus parked/stopped on the curb or opposite lane, a schoolboy/child stepping out from in front of or behind the far side of the bus, half/partially occluded by the bus body, eye-level, no UI.`
  - **G2 (Đêm mưa, người băng qua đường):**
    - `g2_01`–`g2_05`: `Realistic first-person car dashcam photograph through rain-covered windshield on a Hanoi city street at night in heavy rain, wet asphalt reflecting streetlights and headlights, Vietnamese pedestrian(s) in raincoat or holding umbrella crossing a crosswalk/road, cars and city bus nearby, no UI.`
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ):**
    - `g3_01`–`g3_05`: `Strict first-person car dashcam point of view looking forward through windshield, narrow Vietnamese residential alley in daytime, cars parked tightly along both sides, local pedestrians walking with bags and motorbike/scooter riders navigating the tight gap, no UI.`
  - **G4 (Sương mù hoặc ngược sáng):**
    - `g4_01`–`g4_03` (Sương mù): `First-person car dashcam view on a Vietnamese road in thick dense morning fog, low visibility, passenger bus and silver sedan ahead with glowing red taillights and yellow fog lights, pedestrian walking near roadside/crosswalk, no UI.`
    - `g4_04`–`g4_05` (Ngược sáng): `First-person car dashcam view on a Vietnamese city avenue facing harsh low-angle sun glare and strong backlighting, lens flare on windshield, city bus and cars ahead in dark silhouette with glowing brake lights, backlit pedestrians crossing, no UI.`
  - **G5 (Giờ tan tầm đông đúc):**
    - `g5_01`–`g5_05`: `Photorealistic first-person car dashcam photograph at a crowded Vietnamese city intersection/avenue during late afternoon or dusk rush hour, city bus, sedans/taxis, dense motorbike riders with headlights on, pedestrians crossing zebra crosswalk, no UI.`

- **Số ảnh sinh ra:** 37 ảnh (gồm 10 ảnh thử nghiệm `stable-diffusion-v1-5` + 15 ảnh `gemini-3.1-flash-image` + 12 ảnh `Google Flow`). **Số ảnh giữ lại:** 25 ảnh (đủ 5 nhóm, mỗi nhóm 5 ảnh `g1_01`–`g5_05`; đã loại bỏ 10 ảnh hỏng từ `stable-diffusion-v1-5` và thay thế 2 ảnh `g1_01`, `g1_02` bị sai hướng che khuất).

- **Lỗi thường gặp ở ảnh AI:**
  1. **Hiểu nhầm quan hệ che khuất / hướng chuyển động:** Khi prompt ghi *"stepping out from behind a parked bus"*, model ở `g1_01` và `g1_02` đặt em bé đi ngang ngay phía sau đuôi xe buýt (lộ thiên 100% giữa camera và xe buýt) thay vì bị thân xe buýt che khuất điểm mù; phải đổi prompt sang mô tả rõ *half occluded by the front corner* hoặc *far side behind the bus* ở `g1_03`–`g1_05`.
  2. **Biến dạng vật thể & sai góc camera ở model nhẹ:** Với `stable-diffusion-v1-5`, xe ô tô và xe máy hay bị méo khung, bánh xe biến dạng, người thiếu/nhòe chi tiết và góc nhìn bị nâng cao như camera trên cầu vượt/drone thay vì góc dashcam.
  3. **Chữ trên biển hiệu & watermark nhỏ:** Một số biển hiệu tiếng Việt hoặc biển số xe bị sai chính tả/ký tự lạ; vài ảnh từ Google Flow có logo `AI` nhỏ ở góc dưới bên phải (`g1_04`, `g4_05`).

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn CARLA:**
    - **Bối cảnh Việt Nam chân thực & đa dạng:** Thể hiện đúng ngõ hẹp, nhà ống, dây điện, biển hiệu tiếng Việt, xe buýt Việt Nam và mật độ xe máy dày đặc giờ tan tầm — những thứ CARLA Town03 không có.
    - **Thời tiết & ánh sáng phong phú:** Tái tạo rõ rệt hạt mưa trên kính lái, phản quang mặt đường đêm, sương mù dày đặc làm mờ hậu cảnh và lóa ngược sáng gắt (trong khi lô CARLA chủ yếu chỉ có mặt đường ẩm bóng).
    - **Đa dạng tác nhân:** Người đi bộ có đủ độ tuổi (trẻ em mặc đồng phục, người lớn mặc áo mưa, cầm ô, đội nón lá) và nhiều loại ô tô/xe buýt khác nhau.
  - **Kém CARLA:**
    - **Không có nhãn tự động:** Phải tự gán thủ công toàn bộ bounding box (`boxes.xml`), không có sẵn instance/semantic mask hay chỉ số `visibility` chính xác từng pixel như `labels_carla/`.
    - **Khó kiểm soát hình học và kịch bản chính xác:** Không thể đặt tọa độ, khoảng cách (10–12 m), góc xoay hay mức độ che khuất theo tham số cố định; đôi khi model hiểu sai ngữ cảnh không gian.
    - **Nguy cơ lỗi vật lý/chi tiết giả:** Vẫn có xác suất sinh chữ sai, biển số ảo hoặc chi tiết thừa ở nền xa, đòi hỏi người làm dữ liệu phải kiểm duyệt kỹ trước khi đưa vào tập huấn luyện.
