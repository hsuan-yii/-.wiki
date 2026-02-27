1. 基本定義公式<br>
這是最直覺的定義，用於已知總週期數與總指令數時：<br>

$$\text{CPI} = \frac{\text{CPU Clock Cycles}}{\text{Instruction Count (IC)}}$$

2. 加權平均公式<br>
當程式包含多種不同類型的指令（如 R-format, Load, Store 等）且各有不同的週期數時，使用加權平均法計算：<br>

$$\text{Average CPI} = \sum_{i=1}^{n} (\text{CPI}_i \times \frac{IC_i}{IC_{total}})$$
* $\text{CPI}_i$：第 $i$ 類指令所需的週期數。
* $\frac{IC_i}{IC_{total}}$：第 $i$ 類指令佔總指令數的比例（權重）。

3. CPU 執行時間公式 (Performance Equation)<br>
這是將 CPI 整合進效能評估的完整公式，用來計算執行一個程式所需的總秒數：<br>

$$\text{CPU Time} = IC \times \text{CPI} \times \text{Clock Cycle Time}$$  $$\text{CPU Time} = \frac{IC \times \text{CPI}}{\text{Clock Rate}}$$