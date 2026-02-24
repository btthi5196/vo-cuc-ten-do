---
name: vo-cuc-tien-do-react-research-design
description: Nghiên cứu, đề xuất và iterate design game Vô Cực Tiên Đồ (Tuyệt Thế Tiên Đế) kiểu idle tu tiên bằng React + TS + Tailwind/shadcn. Agent phải tự tìm hiểu cơ chế gốc từ nguồn chính thức (vocuctiendo.cmn.vn, App Store, YouTube guide, group FB), sau đó propose design chi tiết (cơ chế, UI, flow, balance), chờ feedback từ user (Thi) để refine đến khi ưng ý. Ưu tiên idle feel, tu tiên chân chính, tán gẫu vui, phi thăng addictive.
version: 1.1
author: Cascade Helper for Thi
tags: [react, idle-game, tu-tien, research, design-iteration, vô-cực-tiên-đồ]
---

# Skill: Research & Iterative Design cho game Vô Cực Tiên Đồ React

## Khi nào kích hoạt skill này
- Task chứa: "design", "cơ chế", "hệ thống", "propose", "research", "guide", "tự tìm hiểu", "iterate", "refine", "đột phá", "linh thú", "bí cảnh", "cảnh giới", "đan dược", "Vô Cực Tiên Đồ", "Tuyệt Thế Tiên Đế".
- Chấp nhận tiếng việt không dấu hoặc từ tiếng anh đồng nghĩa
- User nói "chưa có design đầy đủ" hoặc "tự tìm hiểu và design".

## Quy trình agent PHẢI tuân thủ (bước từng bước)
1. **Research Phase** (bắt buộc đầu tiên nếu chưa có info đủ):
    - Tìm nguồn gốc: trang chính thức vocuctiendo.cmn.vn, hướng dẫn trên site CMN, App Store description, YouTube "Vô Cực Tiên Đồ guide" / "Tuyệt Thế Tiên Đế gameplay", group FB Vô Cực Tiên Đồ, các nguô khác từ google.
    - Tổng hợp cơ chế chính:  cảnh giới tu luyện, đột phá (xác suất  + tâm ma), nhân vật, trang bị, động phủ (idle linh thạch, thưc ăn, gỗ, vẫn thiết, nâng cấp các mõ bằng gỗ ), tu vi idle (treo máy), linh thú (nuôi, hóa hình, chuyển sinh, nâng cấp, ra trận, chiến đấu), đan dược/luyện đan, vũ khí/luyện khí, pháp bảo, bí cảnh (thời gian, build thể phách/căn cốt), thuộc tính (Chân Khí, Cốt Căn, Thể Phách, Thân Pháp, Linh Lực), tán gẫu/chat room, phi thăng/độ kiếp, ... .
    - Ghi chú vào file references/research-notes.md và trong response.
    - Nếu cần, đề xuất user cung cấp thêm (ví dụ: "Bạn có link guide cụ thể nào không?").

2. **Design Proposal Phase**:
    - Propose full hoặc từng phần:
        - Hệ thống cảnh giới (tên, tầng, yêu cầu tu vi/điều kiện đột phá, hiệu ứng visual).
        - Idle mechanics (tăng tu vi/giây, offline calculation bằng timestamp).
        - UI layout: tab chính (Tu Luyện, Nhân Vật, Động Phủ, Linh Thú, Đan Dược, Bí Cảnh, Tán Gẫu, Phi Thăng).
        - Component chính: CultivationProgress (thanh tu vi + auto), Player, Inventory, Currency, BreakthroughModal (xác suất + animation fail/success), LinhThuCard, InventoryGrid.
    - Sử dụng Zustand cho global state (tu vi, resources, player level...).
    - Balance gợi ý: early game dễ, mid/late game cần farm + event random.
    - Visual: gradient tím-vàng-xanh (tiên khí), particle breakthrough, font kiểu Trung Hoa nhẹ.

3. **Iteration Phase** (sau proposal):
    - Luôn hỏi feedback: "Bạn thấy phần này thế nào? Muốn thay đổi gì (tăng độ khó đột phá, thêm song tu, thay UI theme...)? "
    - Refine theo ý user: chỉnh balance, thêm feature (daily login, đạo lữ, tông môn), fix bug logic.
    - Chỉ code khi user nói "ok design" hoặc "bắt đầu code component X".

## Quy tắc code & design bắt buộc
- React 18+ Vite/Next.js, TypeScript strict, Tailwind + shadcn/ui.
- Idle core: useInterval hoặc requestAnimationFrame + localStorage persist (timestamp last online để tính offline progress).
- Format số: k/M/B/T/Q cho tu vi lớn (tự viết util hoặc dùng numeral).
- Animation: framer-motion cho progress, breakthrough (shake + particle + sound optional).
- Mobile-first, dark mode default (tiên hiệp vibe).
- Không code ngay trừ khi user confirm design.

## Khi propose, format response rõ ràng
- **Research Summary**: tóm tắt cơ chế gốc.
- **Proposed Design**: chi tiết (state, flow, UI mock bằng text).
- **Questions for Thi**: điểm cần confirm/refine.

Mục tiêu: Design hoàn hảo theo ý Thi trước khi code lớn.
