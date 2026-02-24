# RULES cho game Vô Cực Tiên Đồ React - Enforce bởi Cascade

## 1. Core Gameplay Loop (Idle Tu Tiên)
- Người chơi offline vẫn tăng tu vi (dựa timestamp last login).
- Tu vi tăng auto theo exp/s (tăng dần theo cảnh giới + buff linh thú/đan dược).
- Đột phá cảnh giới: yêu cầu tu vi max + item (đan dược/thiên tài địa bảo), xác suất thành công (70-30% tùy cấp), fail → tâm ma (mất exp hoặc debuff tạm thời).
- Phi thăng: độ kiếp (9 sét?), thành công → cảnh giới mới, reset một phần progress nhưng unlock feature mới.

## 2. Hệ Thống Cảnh Giới (dựa game gốc)
- Luyện Khí (1-9 tầng) → Trúc Cơ → Kim Đan → Nguyên Anh → Hóa Thần/Phân Thần → Hợp Thể → Luyện Hư → Đại Thừa → Độ Kiếp → Tiên Nhân → Tiên Vương → Vô Cực...
- Mỗi cảnh giới có: tu vi max, exp/s base, thuộc tính buff (Chân Khí → công, Thể Phách → máu...).

## 3. Tài Nguyên & Item
- Linh thạch (tiền tệ cơ bản), Tiên thảo, Đan dược (tăng exp, đột phá), Pháp bảo (tăng stat), Linh thú (companion, tăng exp/s, combat bí cảnh).
- Luyện đan: kết hợp nguyên liệu → random chất lượng (thường/tốt/hoàn mỹ).

## 4. Feature Đặc Trưng
- Tán gẫu: chat room multi-player (fake NPC nếu single player), trêu ghẹo, song tu (buff exp).
- Bí cảnh: auto battle, drop item, có loại thời gian (build căn cốt/thể phách).
- Linh thú: summon, nuôi dưỡng, chuyển sinh (lên sao/chuyển).

## 5. UI/UX Rules
- Theme: tối giản + tiên hiệp (gradient tím, particle khí, icon pháp bảo).
- Progress bar: luôn visible (tu vi, đột phá countdown nếu có).
- Notification: popup breakthrough success/fail, event random.
- Save: auto save mỗi 30s + on breakthrough.

## 6. Balance Guidelines
- Early: nhanh lên Kim Đan (vui vẻ).
- Mid: cần farm bí cảnh + luyện đan.
- Late: độ kiếp khó, cần optimize linh thú + pháp bảo.

Khi propose hoặc code, TUÂN THỦ 100% các rule này trừ khi Thi yêu cầu thay đổi rõ ràng.
