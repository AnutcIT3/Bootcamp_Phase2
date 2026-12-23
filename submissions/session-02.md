# Session 02 - Wallet, Token & Governance on Cardano

* **Student:** AnutcIT3 (https://github.com/AnutcIT3)
* **Submitted:** 2026-12-22
* **Commit:** `<replace with the real commit URL>`

## 1. Summary

Buổi học chuyển từ tầng giao thức (Buổi 01) sang góc nhìn người dùng thực tế trên Cardano: giải phẫu cấu trúc địa chỉ ví (tách biệt Payment credential và Stake credential), cách tạo và sử dụng ví non-custodial (Lace/Eternl) trên mạng testnet Preprod, cơ chế Native Token và hai chuẩn NFT (**CIP-25**, **CIP-68**), cũng như cách tham gia quản trị phi tập trung on-chain theo **CIP-1694** thông qua staking và DRep.

## 2. Topic notes

### Địa chỉ & Ví Cardano

* **Cấu trúc Base Address:** Gồm **Payment credential** (quyền tiêu tiền) và **Stake credential** (quyền nhận thưởng staking và biểu quyết). Nhờ sự tách biệt này, một ví HD có thể sinh nhiều địa chỉ nhận tiền dùng chung một stake key.
* **Tiền tố nhận diện:** `addr1…` (mainnet), `addr_test1…` (testnet), `stake1…` / `stake_test1…` (địa chỉ stake/reward).
* **Ví non-custodial:** **Lace** (Input Output phát triển, gọn nhẹ) và **Eternl** (cộng đồng phát triển, nhiều tùy chọn nâng cao). Cả hai đều hỗ trợ chuẩn **CIP-30** (kết nối dApp) và **CIP-95** (governance).

### Native Token & NFT (CIP-25 vs CIP-68)

* **Native Token:** Là "công dân hạng nhất" của ledger, định danh bởi `Policy ID` (hash của minting policy) và `Asset name`. Chuyển token tuân theo luật của ledger (kèm `min-UTXO` khoảng $1\text{--}2\text{ ADA}$), không cần gọi smart contract nên tránh được rủi ro bug từ contract như ERC-20.
* **Chuẩn CIP-25:** Metadata đặt ở metadata giao dịch (label `721`). Đơn giản, phù hợp cho ảnh sưu tầm tĩnh, nhưng smart contract không đọc được và muốn sửa phải mint lại.
* **Chuẩn CIP-68:** Tách thành Reference token (`100`, khóa ở script với metadata nằm trong Datum) và User token (`222` NFT / `333` FT / `444` RFT). Smart contract đọc được qua reference input và cập nhật được Datum theo luật script.

### Staking, DRep & Quản trị CIP-1694

* **Delegate độc lập:** Ủy quyền stake (cho SPO) và ủy quyền vote (cho DRep / `Always Abstain` / `Always No Confidence`) là hai việc độc lập; ADA không rời ví và có thể đổi bất cứ lúc nào (lần đầu cọc $2\text{ ADA}$ đăng ký stake key).
* **Luật hiện hành:** Từ Plomin (PV10), muốn rút thưởng staking cần phải delegate vote (đề xuất CIP-181 trong Dijkstra phase 1 dự kiến bỏ yêu cầu này).
* **3 nhánh quản trị:** **Constitutional Committee (CC)**, **DReps**, và **SPOs** kiểm soát lẫn nhau với 7 loại governance action (điển hình: hard fork van Rossem PV11 đã được phê chuẩn hoàn toàn on-chain và kích hoạt ngày 18/07/2026).

## 3. Work completed

```text
Read the Session 02 material (Wallet, Token & Governance on Cardano).
Created a non-custodial wallet on Preprod testnet, backed up seed phrase securely, and claimed tADA from faucet.
Executed a 5 tADA transfer on Preprod and inspected inputs, outputs, change, and fees on preprod.cardanoscan.io.
Delegated stake to a testnet pool and delegated voting power to a DRep on Preprod.
Checked Node.js LTS environment and kept at least 100 tADA on Preprod for Session 03.
```

### Bằng chứng thực hành (Preprod Transaction Hashes)

* **Giao dịch gửi 5 tADA:** `<điền transaction hash gửi 5 tADA trên Preprod>`
* **Giao dịch delegate (stake/DRep):** `<điền transaction hash delegate trên Preprod>`

## 4. Devlog (3 điều học được & 1 điều thắc mắc)

### 3 điều học được:

1. **Tách biệt Payment và Stake credential:** Giúp một ví HD dù dùng nhiều địa chỉ nhận tiền khác nhau vẫn tự động gộp chung stake và nhận thưởng trên cùng một stake key.
2. **Native Token & sức mạnh của CIP-68:** Việc chuyển token không cần chạy smart contract giúp giảm rủi ro và tối ưu phí. Với các ứng dụng cần cập nhật trạng thái động (như vật phẩm game nâng cấp được), chuẩn **CIP-68** giải quyết triệt để hạn chế của **CIP-25** bằng cách đưa metadata vào Datum.
3. **Tính linh hoạt của quản trị CIP-1694:** Người nắm ADA có toàn quyền đổi DRep bất cứ lúc nào nếu DRep bỏ phiếu ngược quan điểm mà không làm mất quyền staking hay phần thưởng.

### 1 điều còn thắc mắc:

* Với chuẩn **CIP-68**, chi phí thực tế (min-UTXO và phí giao dịch) khi khóa Reference token và cập nhật Datum thường xuyên cho các dApp game hoặc hệ thống thực tế có lượng người dùng lớn trên mainnet chênh lệch như thế nào so với CIP-25?

## 5. Trả lời câu hỏi ôn tập

1. **Payment credential và Stake credential khác nhau thế nào?**
   * **Payment credential** quyết định ai có quyền tiêu ADA; **Stake credential** quyết định ai có quyền nhận thưởng staking và biểu quyết. Nếu hai địa chỉ dùng chung stake credential thì số dư của cả hai được gộp chung khi tính stake và phần thưởng.
2. **Vì sao việc chuyển Native Token trên Cardano ít rủi ro hơn smart contract?**
   * Vì Native Token nằm trực tiếp ở tầng ledger, việc chuyển tuân theo luật của ledger chứ không thực thi code smart contract bên thứ ba.
3. **Làm game có vũ khí NFT nâng cấp được thì nên chọn chuẩn nào?**
   * Chọn **CIP-68** vì metadata nằm trong Datum của Reference token, cho phép smart contract đọc qua reference input và cập nhật trạng thái theo luật script.
4. **Nếu DRep bỏ phiếu ngược ý mình thì phải làm sao?**
   * Bạn có thể delegate sang một DRep khác (hoặc `Always Abstain` / `Always No Confidence`) bất cứ lúc nào; chỉ tốn phí giao dịch, có hiệu lực từ epoch kế tiếp và không ảnh hưởng phần thưởng staking.
5. **3 nhánh nào cần cùng thông qua một hard fork trên Cardano?**
   * Constitutional Committee (**CC**), Delegate Representatives (**DReps**), và Stake Pool Operators (**SPOs**).