
<img width="1124" height="354" alt="image" src="https://github.com/user-attachments/assets/1582bb3b-f346-4210-a392-fddadabb28d3" />

## 1️⃣ Binary Tree（BT，二元樹）
### 結構規則：
* 每個節點最多兩個子節點（左、右）
* 沒有數值大小規則
* 節點怎麼放都可以

### 定理：
* 第 $i$ 層，最多有 $2^{i-1}$ 個節點
* 有 $n$ nodes -><br>
最大高度： $n$  level<br>
最小高度： $log(n+1)$ 取天花板<br>
* 有 $h$ levels -><br>
最多點：(2^ $h$ ) -1<br>
最少點： $h$ <br>

* n0 = leves<br>
n2 = degree-2 nodes<br>
**n0 = n2 + 1**<br>

### 用途：
* 表示結構（例如運算式樹、語法樹）
👉 只管「形狀」，不管大小順序

***
## 2️⃣ Binary Search Tree（BST，二元搜尋樹）
* 一定是 Binary Tree
* 多一個關鍵規則（重點）：
> 左子樹所有值 < 根節點<br>
> 右子樹所有值 > 根節點

### 用途：
* 快速搜尋、插入、刪除資料
👉 管形狀，也管數值大小順序

***

## 3️⃣ 滿二元樹（Full Binary Tree）：
* 每個非葉節點恰好有兩個子節點。
<img width="396" height="362" alt="image" src="https://github.com/user-attachments/assets/89cc20f7-27da-4e1c-b204-e4491f7b380e" />

## 4️⃣ 完全二元樹（Complete Binary Tree）：
* 除了最底層外，每一層的節點都達到最大數；最底層的節點集中在左側。
<img width="407" height="342" alt="image" src="https://github.com/user-attachments/assets/c455512b-e97f-47c5-8603-50e897411a1f" />

## 5️⃣ 完美二元樹（Perfect Binary Tree）：
* 是一個滿二元樹，且所有葉節點深度相同；節點數 = $2^{(h+1)} – 1$ ， $h$ 為高度。
<img width="403" height="402" alt="image" src="https://github.com/user-attachments/assets/0de3841b-8189-40a7-a82b-8134fee77fc1" />

## 6️⃣ 平衡二元樹（Balanced Binary Tree）：
* 任一節點的兩個子樹高度差不超過 1。如：AVL 樹（Adelson‑Velsky and Landis Tree）、紅黑樹（Red‑Black Tree）。
