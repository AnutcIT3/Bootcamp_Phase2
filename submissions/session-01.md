# Session 01 - Deep Diving in Cardano

* **Student:** AnutcIT3 (https://github.com/AnutcIT3)
* **Submitted:** 2026-12-17
* **Commit:** `<replace with the real commit URL>`

## 1. Summary

Cardano là nền tảng blockchain thế hệ thứ ba được phát triển theo triết lý **research-first** (nghiên cứu khoa học, bình duyệt và chứng minh hình thức trước khi lập trình), ra mắt mainnet vào tháng 09/2017. Buổi học cung cấp cái nhìn tổng quan về kiến trúc 4 tầng của một Cardano node, cơ chế đồng thuận Proof of Stake **Ouroboros Praos** với tính năng liquid staking (không khóa ADA, không slashing), mô hình kế toán **EUTXO**, kiến trúc xây dựng dApp trên Cardano (Next.js, MeshJS, Aiken) và lộ trình nâng cấp quan trọng giai đoạn 2026–2027 (PV11 van Rossem, PV12 Dijkstra với Leios và Peras).

## 2. Topic notes

### Cardano Genesis & Kiến trúc Node

* **5 thực thể phát triển chính:** Input Output (IO), Cardano Foundation, EMURGO, Intersect, và PRAGMA.
* **5 kỷ nguyên chạy song song:** Byron (Nền tảng), Shelley (Phi tập trung), Goguen (Native token & Smart contract), Basho (Mở rộng), Voltaire (Quản trị on-chain CIP-1694).
* **4 tầng của Node:** Network (P2P) → Consensus (Ouroboros) → Ledger (EUTXO, staking, governance) → Plutus / UPLC (Thực thi smart contract).
* **Hard Fork Combinator (HFC):** Cho phép nâng cấp giao thức tại một slot xác định mà không làm gián đoạn hay dừng mạng.

### Ouroboros Praos & Staking

* **Đơn vị thời gian:** $1\text{ slot} = 1\text{ giây}$; $1\text{ epoch} = 432.000\text{ slot} = 5\text{ ngày}$. Trung bình $20\text{ giây}$ có 1 block (hệ số active slot $5\%$).
* **Bảo mật & Chọn block:** Sử dụng hàm ngẫu nhiên có thể kiểm chứng **VRF** để bầu chọn slot leader một cách bí mật, và khóa **KES** xoay vòng định kỳ để bảo vệ lịch sử chuỗi.
* **Staking:** Là cơ chế **liquid staking** (không khóa ADA, không bị slashing, ADA không rời khỏi ví). Phần thưởng lần đầu về sau khoảng $15\text{--}20\text{ ngày}$ (epoch $N+3/N+4$), sau đó đều đặn mỗi $5\text{ ngày}$.

### Mô hình EUTXO & Kiến trúc dApp

* **EUTXO:** Mở rộng từ UTXO của Bitcoin, mỗi output gồm `Address + Value + Datum`.
* **Smart Contract Validator:** Nhận 3 tham số `(Datum, Redeemer, ScriptContext)` và trả về đúng/sai. Cho phép tính trước phí giao dịch và kiểm tra off-chain trước khi gửi.
* **Kiến trúc dApp:** Frontend (Next.js) $\rightarrow$ Off-chain (MeshJS) $\rightarrow$ Provider (Blockfrost/Koios) $\rightarrow$ Ví CIP-30 (Lace/Eternl) $\rightarrow$ On-chain Validator (Aiken).

### Roadmap 2026–2027

* **PV11 – van Rossem (18/07/2026):** Đang chạy trên mainnet; hard fork đầu tiên được phê chuẩn hoàn toàn qua quản trị on-chain.
* **PV12 – Dijkstra (2026–2027):** Hướng tới Linear Leios (CIP-164) để tăng thông lượng block và Peras (CIP-140) để rút ngắn thời gian chốt giao dịch.

## 3. Work completed

```text
Read the Session 01 material (Deep Diving in Cardano).
Reviewed the differences between Cardano EUTXO and Ethereum Account model.
Prepared the devlog and answered review questions for Session 01.
Set up / prepared wallet (Lace/Eternl) on Preprod testnet for Session 02.
```

## 4. Devlog (3 điều học được & 1 điều thắc mắc)

### 3 điều học được:

1. **Triết lý Liquid Staking và không Slashing của Cardano:** Khi ủy quyền ADA cho một Stake Pool, đồng ADA vẫn nằm trong ví, có thể chi tiêu bình thường và nếu pool gặp sự cố offline cả epoch thì người dùng chỉ không nhận được phần thưởng chứ không bị mất gốc (không bị cắt tài sản ký quỹ).
2. **Sự tách biệt trong mô hình EUTXO:** Việc tách bạch `Datum` (trạng thái khóa), `Redeemer` (hành động mở khóa) và `ScriptContext` (bối cảnh giao dịch) giúp giao dịch có thể kiểm tra logic off-chain trước, đảm bảo phí giao dịch dự đoán trước được.
3. **Cách vận hành của Hard Fork Combinator & Governance:** Cardano nâng cấp qua các phiên bản giao thức (Protocol Version) không gây downtime, và PV11 (van Rossem) là cột mốc đánh dấu việc tự trị hoàn toàn trên chuỗi (on-chain governance).

### 1 điều còn thắc mắc:

* Trong mô hình EUTXO, tài liệu có nêu đánh đổi là *"cần thiết kế tránh nhiều người tranh cùng một UTXO"* (concurrency issue). Khi xây dựng một dApp thực tế có lượng người dùng tương tác cao cùng lúc (như sàn DEX hoặc ứng dụng Vesting nhiều người gọi), trên Aiken/MeshJS có những mẫu thiết kế (design pattern) nào phổ biến để xử lý vấn đề này?

## 5. Trả lời câu hỏi ôn tập

1. **Một epoch Cardano dài bao nhiêu slot và bao nhiêu ngày?**
   * Dài $432.000$ slot, tương đương $5$ ngày.
2. **Vì sao Cardano dùng VRF để chọn slot leader thay vì công bố danh sách trước?**
   * Để giữ bí mật người tạo block cho đến khi block được phát ra, ngăn chặn kẻ tấn công nhắm mục tiêu (DDoS) vào slot leader trước khi họ kịp tạo block.
3. **Bạn delegate 1.000 ADA cho một pool và pool đó offline cả epoch. Bạn có mất ADA không?**
   * Không mất. Cardano không có cơ chế slashing; bạn vẫn giữ nguyên $1.000$ ADA, chỉ là không nhận được phần thưởng staking của epoch đó.
4. **Datum, Redeemer và ScriptContext khác nhau thế nào? Cho một ví dụ.**
   * **Datum:** Dữ liệu/trạng thái gắn liền với UTXO đang bị khóa ở địa chỉ script (ví dụ: người thụ hưởng = B, thời gian mở khóa = ngày X).
   * **Redeemer:** Thông tin/hành động do người muốn tiêu UTXO cung cấp (ví dụ: yêu cầu "Claim" rút tiền).
   * **ScriptContext:** Toàn bộ bối cảnh giao dịch do mạng cung cấp (danh sách input, output, chữ ký, khoảng thời gian hợp lệ) để validator kiểm tra xem chữ ký có đúng của B và thời gian có sau ngày X hay không.
5. **Hard fork van Rossem đặc biệt ở điểm nào so với các hard fork trước?**
   * Đây là hard fork đầu tiên được đề xuất và phê chuẩn **hoàn toàn thông qua quản trị on-chain** (CIP-1694), đồng thời bổ sung các built-in mới cho Plutus giúp smart contract chạy nhanh và rẻ hơn.