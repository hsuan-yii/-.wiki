## 1. 指令格式 (Instruction Formats)

MIPS 指令長度固定為 32-bit，主要分為三種類型：
* R-type (Register)：用於算術與邏輯運算（如 add, sub, and）。
> 包含：op (6), rs (5), rt (5), rd (5), shamt (5), funct (6)。
* I-type (Immediate)：用於含有常數的運算、載入/儲存、或是分支跳躍（如 addi, lw, sw, beq）。
> 包含：op (6), rs (5), rt (5), immediate (16)。
* J-type (Jump)：用於大範圍的跳躍（如 j, jal）。
> 包含：op (6), address (26)。

## 2. 五階段管線 (The 5-stage Pipeline)

這是 MIPS 最常考的設計重點，將指令執行分為五個步驟以提高吞吐量：
* IF (Instruction Fetch)：從記憶體讀取指令。
* ID (Instruction Decode)：解碼指令並讀取暫存器內容。
* EX (Execute)：使用 ALU 進行運算或計算地址。
* MEM (Memory Access)：存取資料記憶體（僅 lw, sw 常用）。
* WB (Write Back)：將結果寫回暫存器。

## 3. 管線冒險 (Pipeline Hazards)

當指令在管線中並行時，會遇到三種主要問題：
* Structural Hazard (結構冒險)：硬體資源衝突（例如同時存取同一個記憶體埠）。
* Data Hazard (資料冒險)：後面的指令需要前面指令還沒寫回的結果。
> 解法：Forwarding (旁路/前饋) 或插入 Stall (氣泡)。
* Control Hazard (控制冒險)：遇到分支指令時，不知道下一條指令該抓誰。
> 解法：Branch Prediction (分支預測) 或 Delayed Branch。

## 4. 暫存器慣例 (Register Convention)

MIPS 有 32 個通用暫存器（$0$ 到 $31$）：
* $zero ()：恆為 0，不可修改。
* $v0 - $v1：函數返回值。
* $a0 - $a3：函數參數。
* $t0 - $t9：暫時變數（Caller-saved，呼叫者自行保管）。
* $s0 - $s7：存儲變數（Callee-saved，被呼叫者需負責恢復原值）。
* $sp：Stack Pointer（堆疊指標）。
* $ra：Return Address（返回地址）。

## 5. 定址模式 (Addressing Modes)

MIPS 支援多種尋找資料的方式：
* Immediate addressing：運算元就在指令中（如 addi）。
* Register addressing：運算元在暫存器中。
* Base (Displacement) addressing：Address = Register + Offset（如 lw, sw）。
* PC-relative addressing：用於分支（beq），以 PC 為基準加權跳躍。
* Pseudo-direct addressing：用於 j 指令。