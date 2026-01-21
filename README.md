# ke-hoach-giai-doan-1
# GIAI ĐOẠN 1 – NỀN TẢNG (FOUNDATION PHASE)
## Sơ đồ kiến trúc tổng thể (Module Diagram)
<img width="494" height="770" alt="Ảnh màn hình 2026-01-21 lúc 8 52 07 CH" src="https://github.com/user-attachments/assets/15cc740c-ea2b-45f3-ad8d-6f582338ec3f" />

## Tổng quan
- Thời gian: ~18 ngày (4 tuần)
- Nhân sự: 2 Dev + 1 PM
- Mục tiêu:
  - Có kiến trúc nền tảng ổn định
  - Combat loop cơ bản
  - Data-driven
  - Save/Load
  - Game flow + Build automation

---

## Phân vai
- **Dev A (Core/System)**: Bootstrap, Data, Combat, Spawner
- **Dev B (Flow/Tooling)**: Save/Load, Game Flow, Build
- **PM**: Điều phối, review kiến trúc, kiểm soát rủi ro

---

## Timeline chi tiết

### Tuần 1 – Khởi tạo & Data (Ngày 1–5)
**Mục tiêu:** Project sạch + Data Layer hoàn chỉnh

**Dev A**
- DEV-001: GameBootstrap, setup project, Git, folder
- DEV-002: Data Layer (schema, loader)

**Dev B**
- Support test Data
- Chuẩn bị cấu trúc Scene / Flow

**PM**
- Kickoff
- Review kiến trúc & data schema

**Milestone 1**
- Game chạy được
- Data load OK
- Không hard-code

---

### Tuần 2 – Combat Core (Ngày 6–9)
**Mục tiêu:** Combat loop chạy độc lập

**Dev A**
- DEV-003: Combat System (Attack, HP, Death)

**Dev B**
- Test combat, log bug

**PM**
- Review logic combat

**Milestone 2**
- Combat chạy không cần UI

---

### Tuần 3 – Spawner & Save (Ngày 10–14)
**Mục tiêu:** Điều phối combat + dữ liệu an toàn

**Dev A**
- DEV-004: Spawner & Wave
- Support tích hợp Save

**Dev B**
- DEV-005: Save / Load System
- Test save + migration

**PM**
- Review wave flow
- Review rủi ro save

**Milestone 3**
- Wave chạy trọn vẹn
- Save/Load ổn định

---

### Tuần 4 – Game Flow & Build (Ngày 15–18)
**Mục tiêu:** Game loop hoàn chỉnh + build được

**Dev B**
- DEV-006: Game Flow / Scene Manager
- DEV-007: Build Automation

**Dev A**
- Bugfix, refactor nhỏ

**PM**
- Review flow
- Final acceptance

**Milestone 4**
- Hoàn thành Giai đoạn 1
- Sẵn sàng sang Giai đoạn 2

---

## Checklist hoàn thành
- [ ] GameBootstrap đúng vai trò
- [ ] Data-driven 100%
- [ ] Combat & Wave độc lập
- [ ] Save/Load versioned
- [ ] Game Flow rõ ràng
- [ ] Build tự động
"""

