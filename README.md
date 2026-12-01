# Track 1 · Day 17 — Product Discovery: Finding and Validating Pain Points

## 1. Thông tin cá nhân và nhóm

- **Họ và tên:** Hà Lê Duy
- **Mã học viên:** `2A202603851`
- **Email:** 26ai.duyhl2@vinuni.edu.vn
- **GitHub:** `duyhale95`
- **Ngày bắt đầu làm:** `01/12/2026`
- **Tên nhóm:** `[Điền tên nhóm]`
- **Case đã chọn:** Case 5 — Ghi chú: Gom việc từ ghi chú *(dùng xuyên suốt Ngày 17–19)*

**Thành viên nhóm (3 người):**

| STT | Họ và tên | Mã học viên |
|---|---|---|
| 1 | Hà Lê Duy | `2A202603851` |
| 2 | Bùi Quang Hiếu | `2A202603639` |
| 3 | Nguyễn Thiên Bảo | `2A202603861` |

---

## 2. Chặng 1 — Problem Hypothesis Brief

### 1. Solution — Gỡ solution khỏi hình thức cụ thể

**Case đã chọn:** Case 5 — Ghi chú: Gom việc từ ghi chú

**Solution directive (nguyên văn):**

> Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: 1. Tìm những câu có dạng việc cần làm. 2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ. 3. Gom thành danh sách việc cần làm, xếp theo hạn. 4. Đặt nhắc việc cho từng mục.

| Thành phần | Solution đã mô tả |
|---|---|
| **Trigger** | Mỗi tối, tự chạy |
| **Input** | Ghi chú chữ, ảnh chụp, tin nhắn thoại trong ngày |
| **AI action** | Nhận ra việc cần làm và đoán hạn |
| **Output** | Danh sách việc có hạn, kèm nhắc việc |
| **User control** | Người dùng sửa, xoá hoặc bỏ nhắc từng mục |

**Capability trung tính:**

Giúp người dùng chuyển các mẩu thông tin ghi vội trong ngày (chữ, ảnh chụp hoặc giọng nói) thành những đầu việc rõ ràng, có mốc thời gian và dễ xem lại đúng lúc mà không phải tự lục lại từng ghi chú cũ.

---

### 2. Change — Chuỗi thay đổi được kỳ vọng

**Chuỗi thay đổi:**

`Solution` → **Các đầu việc và hạn chót lẫn trong ghi chú rời rạc được tách thành một danh sách có nhắc việc (Output)** → **Người dùng mở xem nhanh và xác nhận/chỉnh sửa danh sách thay vì tự lục lại ghi chú, ảnh chụp hay tin nhắn tự gửi (Hành vi thay đổi)** → **Giảm thời gian tìm lại việc cũ, hạn chế bỏ sót việc hoặc trễ hạn (Outcome)**

**Các thay đổi được kỳ vọng:**

1. Các đầu việc và mốc thời gian bị chôn vùi trong ghi chú chữ, ảnh chụp hoặc đoạn ghi âm trong ngày được gom thành danh sách có thứ tự hạn chót rõ ràng *(Output)*.
2. Thay vì phải tự nhớ mình đã ghi ở đâu và lục tìm thủ công, người dùng rà soát nhanh danh sách và bỏ/sửa các mục không cần thiết *(Hành vi thay đổi)*.
3. Người dùng tốn ít công sức tìm lại việc đã ghi hơn và giảm tình trạng quên việc hoặc làm sát/quá hạn *(Outcome)*.

---

### 3. Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Người hay ghi nhanh việc cần làm trong ngày** *(học viên / người đi làm)* | Ghi vội việc cần làm bằng note điện thoại, chụp ảnh màn hình, ghi âm hoặc nhắn tự gửi (Zalo Cloud của tôi, Messenger) khi đang di chuyển hoặc bận việc | Đầu việc nằm rải rác nhiều định dạng và nhiều chỗ; lúc cần làm phải lục lại mất thời gian hoặc quên luôn tới khi sát hạn | Tìm lại đúng việc cần làm nhanh hơn và không bỏ sót đầu việc đã ghi vội |
| **Đồng đội cùng nhóm / người giao việc** | Giao việc hoặc trao đổi nhanh qua chat, bảng, cuộc họp khiến người nhận phải ghi vội lại | Việc bị bỏ sót hoặc trễ hạn làm ảnh hưởng tiến độ chung, phải nhắn hỏi/nhắc lại nhiều lần | Nhận được phản hồi đúng hạn, giảm công sức theo dõi nhắc nhở |
| **Người thân / người nhờ việc cá nhân** | Nhờ mua đồ, đóng tiền, gửi giấy tờ hoặc hẹn lịch cá nhân qua tin nhắn/lời nói | Đầu việc lặt vặt bị trôi trong ngày và bị quên | Việc cá nhân được xử lý đúng lúc, tránh phiền toái phát sinh |

- **Actor nhóm chọn để điều tra trước:** Người dùng có thói quen ghi nhanh việc cần làm (bằng ghi chú chữ, ảnh chụp hoặc tin nhắn tự gửi/thoại) trong sinh hoạt hoặc công việc hằng ngày và sau đó phải tự tìm lại để xử lý.
- **Vì sao chọn nhánh này thay vì actor khác:** Đây là người trực tiếp thực hiện cả hai hành vi tạo ghi chú vội lẫn tìm lại việc cần làm, đồng thời khớp trực tiếp với tiêu chí tuyển người phỏng vấn trong vòng 7 ngày gần đây ở Chặng 2–3.

---

### 4. Situation & Job — User đang cố làm gì trong tình huống nào?

- **Tình huống bắt đầu:** Trong lúc đang bận, di chuyển hoặc nghe trao đổi, người dùng ghi vội một việc cần làm bằng ghi chú chữ, ảnh chụp hoặc tin nhắn tự gửi; sau đó đến lúc rảnh hoặc gần tới lúc xử lý thì cần mở lại để làm.
- **User muốn hoàn thành việc gì:** Xem lại chính xác việc cần làm và mốc thời gian liên quan để xử lý cho xong, không bị sót.
- **Hiện tại họ làm như thế nào:** Tự nhớ lại xem hôm trước mình lưu ở app nào (Zalo Cloud, Notes, thư viện ảnh chụp màn hình, chat cá nhân) rồi lướt tìm thủ công từng mục.
- **Điểm bắt đầu gặp vướng mắc:** Khi đã có quá nhiều ghi chú/ảnh chụp/tin nhắn trôi qua trong vài ngày, việc nhớ lại vị trí lưu và lục tìm đúng câu chữ hoặc bức ảnh cũ tốn thời gian, thậm chí quên luôn là mình từng ghi.

**Mô tả Situation & Job:**

> Khi cần xử lý lại một việc từng ghi vội trong những ngày gần đây, người dùng đang cố xác định đúng đầu việc và thời hạn của nó bằng cách tự nhớ vị trí đã lưu rồi lướt tìm lại trong các ghi chú, ảnh chụp hoặc tin nhắn tự gửi.

**JTBD Hypothesis:**

> Khi cần xử lý một việc từng ghi vội trước đó bằng chữ, ảnh chụp hoặc tin nhắn tự gửi, tôi muốn thấy ngay đầu việc đó cùng mốc thời gian cần làm, để hoàn thành đúng hạn mà không phải tự lục lại nhiều chỗ hay lo bị bỏ sót.

---

### 5. Pain — Hai giả thuyết cạnh tranh

**Pain Hypothesis A:**

> Khi cần xử lý lại một việc từng ghi vội trước đó, người dùng gặp khó khăn trong việc tìm lại đúng đầu việc và hạn chót vì ghi chú chữ, ảnh chụp và tin nhắn tự gửi nằm rải rác, bị trôi giữa nhiều thông tin khác, dẫn đến mất thời gian lục tìm hoặc quên việc cho tới khi sát/quá hạn.

**Pain Hypothesis B — cách giải thích cạnh tranh:**

> Khi đã ghi lại một việc cần làm, người dùng vẫn bỏ sót hoặc làm trễ không phải vì khó tìm lại ghi chú, mà vì họ không có thói quen xem lại danh sách việc trong ngày hoặc chủ động trì hoãn việc đó, dẫn đến kể cả khi tìm thấy ngay hoặc có nhắc nhở thì việc vẫn bị đẩy lùi.

- **Giả thuyết nhóm chọn để điều tra trước:** **A**
- **Lý do chọn:** Giả thuyết A bám sát vấn đề phân mảnh dữ liệu khi ghi nhanh mà Case 5 đặt ra. Tuy nhiên, bộ câu hỏi ở Chặng 2 được giữ trung tính hoàn toàn để kiểm tra xem trên thực tế người dùng vướng ở khâu tìm lại (A) hay nằm ở thói quen/trì hoãn (B).

---

### 6. Evidence Map — Điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | Người tham gia kể được cụ thể một lần trong 7 ngày qua đã ghi vội việc cần làm (note/ảnh/tin nhắn tự gửi) và sau đó phải tìm lại | Có ghi lại nhưng thực tế chưa từng phải tìm lại vì nhớ sẵn trong đầu hoặc làm ngay lúc đó |
| **Pain có ý nghĩa** | Người dùng mất nhiều thời gian lướt tìm, không nhớ mình lưu ở app nào, hoặc tìm ra quá muộn | Tìm lại trong vài giây bằng thanh tìm kiếm / pin chat và không thấy phiền |
| **Workaround tồn tại** | Tự ghim tin nhắn, tự chuyển sang app nhắc việc khác, chụp màn hình để riêng, hoặc đặt báo thức thủ công | Không cần bất kỳ cách xoay xở phụ nào, cách lưu hiện tại đã đủ dùng |
| **Consequence tồn tại** | Bị trễ việc, quên hẳn đầu việc, phải làm gấp sát hạn hoặc tốn thời gian tìm lặp lại nhiều lần | Chỉ là bất tiện nhỏ, không gây trễ hạn hay ảnh hưởng đáng kể nào |
| **Pattern có lặp** | Tình huống ghi vội rồi phải lục tìm lặp lại nhiều lần trong tuần | Chỉ là sự cố hiếm gặp do một ngày đặc biệt bận |

---

### 7. Chốt Problem Hypothesis và Solution Parking Lot

**Problem Hypothesis nhóm mang sang Chặng 2:**

> Người hay ghi nhanh việc cần làm bằng chữ, ảnh chụp hoặc tin nhắn tự gửi gặp khó khăn khi cần xử lý lại vì các mẩu thông tin bị phân mảnh và trôi lẫn trong nhiều ứng dụng, khiến họ mất công lục tìm hoặc bỏ sót tới sát/quá hạn.

**Điều gì phải đúng để giả thuyết đứng vững:**

1. Người dùng thực sự có hành vi ghi vội việc cần làm rồi sau đó phải quay lại tìm.
2. Việc tìm lại gây ra trở ngại rõ rệt (tốn thời gian, quên vị trí lưu, bỏ sót hoặc trễ hạn), chứ không chỉ là phiền toái nhẹ.
3. Tình huống này lặp lại thường xuyên trong sinh hoạt/công việc hằng tuần.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**

1. Người dùng tìm lại rất nhanh (nhờ search, pin, thói quen chỉ lưu đúng 1 chỗ) nên khâu tìm lại không phải điểm nghẽn.
2. Việc bị bỏ sót/trễ hạn xảy ra vì thói quen không mở ra xem hoặc trì hoãn (Pain B), chứ không phải do không tìm thấy ghi chú.
3. Họ hầu như không dùng lại các ghi chú/ảnh chụp đó sau khi đã ghi.

**Solution Parking Lot *(tạm gác lại trong lúc phỏng vấn, ít nhất 5 hướng, có hướng không dùng AI)*:**

| STT | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | AI đọc ghi chú chữ, ảnh chụp, tin nhắn thoại mỗi tối để trích xuất việc cần làm, đoán hạn và đặt nhắc việc | AI |
| 2 | Thêm nút gắn cờ "Việc cần làm" và chọn giờ nhắc nhanh 1 chạm ngay khi tạo note hoặc chụp ảnh | Không sử dụng AI |
| 3 | Hỗ trợ cú pháp ngắn (ví dụ `#todo`) để tự động gom toàn bộ dòng đánh dấu vào một tab Việc cần làm riêng | Không sử dụng AI |
| 4 | Tạo mẫu ghi chú nhanh tách sẵn 2 ô: *Nội dung ghi nhanh* và *Việc cần làm + hạn* | Không sử dụng AI |
| 5 | Tự động gom toàn bộ ảnh chụp màn hình và file ghi âm trong ngày vào một hộp chờ xử lý cuối ngày | Không sử dụng AI |
| 6 | Nút chia sẻ 1 chạm từ tin nhắn tự gửi / app ghi chú sang ứng dụng lịch hoặc nhắc việc mặc định trên điện thoại | Không sử dụng AI |

---

## 3. Chặng 2 — Conversation Guide

### 1. Chốt Big 3

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|
| **1. *(Câu hỏi “đáng sợ”)* Người dùng có thực sự gặp khó khi tìm lại việc đã ghi vội không, hay tìm rất nhanh và bỏ sót vì lý do khác?** | Lần gần nhất họ ghi việc rồi tìm lại (lưu ở đâu, tìm bằng cách nào, mất bao lâu) | Họ tìm lại được ngay trong vài giây nhờ pin/search, hoặc thừa nhận dù tìm thấy ngay nhưng vẫn lười xem lại / trì hoãn (Pain B) |
| **2. Trong lúc ghi lại và tìm lại việc đó, điểm vướng thật sự nằm ở bước nào?** | Khoảnh khắc bị khựng lại hoặc tốn công nhất trong câu chuyện gần nhất | Không có khâu nào gây khó khăn rõ rệt; mọi thứ diễn ra bình thường |
| **3. Họ đang dùng workaround gì để khỏi quên việc và hậu quả thực tế nếu không xử lý kịp là gì?** | Cách tự xoay xở hiện tại (báo thức, ghim chat, chép lại) và chi phí/hậu quả đã xảy ra | Không cần workaround nào, hoặc hậu quả rất nhỏ và không đáng để thay đổi thói quen |

---

### 2. Conversation Guide — Phiên bản 1 *(Trước phỏng vấn)*

#### Tiêu chí tuyển người

> Trong **7 ngày gần đây** đã ghi lại một việc cần làm (bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi) rồi sau đó phải tìm lại.

#### Recruitment check *(chỉ để sàng lọc, không tính là evidence chính)*

> “Trong khoảng 7 ngày gần đây, có lần nào bạn ghi nhanh một việc cần làm bằng note, ảnh chụp hoặc tin nhắn tự gửi rồi sau đó phải mở ra tìm lại không?”

#### Lời mở đầu *(trung tính, không nhắc AI hay tính năng gom việc)*

> “Chào bạn, tụi mình đang tìm hiểu thói quen mọi người ghi lại và xử lý các đầu việc hằng ngày. Buổi trao đổi khoảng 15 phút, không có câu trả lời đúng hay sai — mình chỉ muốn nghe lại đúng một lần bạn làm gần đây thôi. Để mình tập trung lắng nghe và ghi chép chính xác cho bài học, mình xin phép ghi âm lại cuộc trò chuyện và cam kết chỉ dùng nội bộ cho bài lab. Bạn đồng ý chứ?”

#### Story opener *(Event — neo vào “lần gần nhất”)*

> “Bạn kể mình nghe về **lần gần nhất** bạn ghi nhanh một việc cần làm rồi sau đó phải quay lại tìm nó đi? Lúc đó là việc gì và bạn đang ở đâu khi ghi lại?”

#### Big 3 Questions *(đi đúng mạch Event → Behavior → Workaround → Consequence)*

| Điều cần học | Câu hỏi sẽ dùng *(không dẫn dắt, không hỏi ý kiến)* |
|---|---|
| 1. Họ lưu ở đâu, tìm lại thế nào và có thực sự khó tìm không? *(câu hỏi “đáng sợ”)* | “Từ lúc bạn ghi lại việc đó cho tới khi cần mở ra làm, bạn đã lưu nó ở đâu và lúc tìm lại bạn đã thao tác những bước nào?” |
| 2. Điểm vướng thật sự nằm ở bước nào? | “Trong lần tìm lại và xử lý việc đó, có đoạn nào làm bạn bị khựng lại, mất thời gian hoặc thấy phiền nhất không? Kể mình nghe đúng lúc đó chuyện gì xảy ra?” |
| 3. Workaround và hậu quả thực tế là gì? | “Lúc đó bạn đã xoay xở bằng cách nào để xử lý xong? Cuối cùng việc đó tốn thêm của bạn khoảng bao lâu hoặc có kéo theo hậu quả gì không?” |

#### Probe bank *(chỉ dùng khi cần đào sâu câu chuyện thật)*

- **Đào Behavior (hành vi thật):**
  - “Lúc ghi lại, bạn dùng chữ, ảnh chụp hay ghi âm?”
  - “Khi cần tìm lại, bạn mở ứng dụng nào đầu tiên?”
  - “Chuyện gì xảy ra tiếp theo?”
- **Đào Friction (chỗ vướng thật):**
  - “Đoạn nào làm bạn mất nhiều thời gian nhất?”
  - “Vì sao lúc đó bạn lại không tìm thấy ngay / bị khựng ở bước đó?”
- **Đào Workaround (cách tự xoay xở):**
  - “Ngoài cách đó ra, bình thường bạn có làm thêm bước nào để khỏi quên việc nữa không?”
  - “Kể thêm cho mình nghe về cách bạn tự xử lý đó đi?”
- **Đào Consequence (hậu quả & tần suất):**
  - “Việc đó có làm bạn bị trễ hạn hay bỏ sót chi tiết nào không?”
  - “Lần gần nhất trước đó nữa chuyện tương tự xảy ra là khi nào?”

#### Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen / nhận xét xã giao | **Deflect** | Cảm ơn ngắn rồi quay lại hành vi thực tế: *“Ừ cảm ơn bạn, vậy cụ thể hôm đó lúc tìm lại việc ấy bạn đã mở ứng dụng nào đầu tiên?”* |
| Câu chung chung hoặc lời hứa tương lai (*“Thường thì…”, “Nếu có thì chắc mình sẽ…”*) | **Anchor** | Kéo về quá khứ cụ thể: *“Lần gần nhất chuyện đó thực sự xảy ra là khi nào vậy bạn?”* |
| Ý tưởng hoặc feature request (*“Ước gì có app…”*) | **Dig** | Đào nhu cầu gốc và cách xử lý hiện tại: *“Điều đó giúp bạn giải quyết bước nào? Hiện tại khi chưa có nó thì bạn đang xử lý ra sao?”* |

#### Tự rà soát trước phỏng vấn *(Gate 2)*

- [x] Không có câu nào làm lộ solution directive (không nhắc AI đọc note mỗi tối, đoán hạn hay tự đặt nhắc việc).
- [x] Không có câu nào hỏi ý kiến hoặc dự đoán tương lai (“bạn có muốn/sẽ dùng không”).
- [x] Story opener đã neo rõ vào “lần gần nhất”.
- [x] Ba câu hỏi chính nối trực tiếp với Big 3 theo đúng chuỗi `Event → Behavior → Workaround → Consequence`.
- [x] Có ít nhất một câu hỏi “đáng sợ” có khả năng làm giả thuyết yếu đi (trụ 1).
- [ ] Đã kiểm tra interviewee đáp ứng tiêu chí tuyển 7 ngày gần đây *(kiểm tra khi ghép cặp Chặng 3)*.
- [ ] Đã phân công rõ thành viên nào phỏng vấn ai *(phân công trong nhóm trước Chặng 3)*.

---

### 3. Conversation Guide — Phiên bản cuối *(Sau phỏng vấn — Chặng 4)*

> `[Cập nhật sau khi hoàn thành Chặng 3: ghi rõ những điểm nhóm đã sửa so với Phiên bản 1 dựa trên lỗi hoặc tín hiệu thực tế từ các lượt phỏng vấn]`

---

## 4. Chặng 4 — Practice Reflection

> `[Cập nhật sau khi hoàn thành Chặng 3]`

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   `[Điền sau Chặng 3]`
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   `[Điền sau Chặng 3]`
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   `[Điền sau Chặng 3]`

*(Ghi chú: Interview Record của lượt Hà Lê Duy làm interviewer được lưu tại [interview/notes.md](interview/notes.md).)*

---

## 5. AI Support Log

**Họ và tên:** Hà Lê Duy · **Mã học viên:** `2A202603851`

| STT | Công cụ AI | Mục đích sử dụng | Kết quả AI hỗ trợ | Cách kiểm tra, chỉnh sửa của bản thân |
|---|---|---|---|---|
| 1 | Trợ lý AI (IDE) | Rà soát toàn bộ template Lab Ngày 17 theo `Lab.md`, `Gate1.md`–`Gate4.md` và hoàn thiện bộ câu hỏi không dẫn dắt cho Case 5 | Hỗ trợ dựng khung Problem Hypothesis Brief (tách Pain A vs Pain B, 6 hướng Solution Parking Lot) và Conversation Guide theo chuỗi `Event → Behavior → Workaround → Consequence` | Tự chốt chọn **Case 5 — Ghi chú: Gom việc từ ghi chú** đúng tiêu chí tuyển 7 ngày, kiểm tra lại toàn bộ câu hỏi để không nhắc AI/nhắc việc và sửa lại những chỗ trước đó AI làm nhầm case hoặc hỏi mớm từ khóa |
| 2 | `[Bổ sung sau Chặng 3–4 nếu có]` | `[...]` | `[...]` | `[...]` |
