# DEAP

## 一、DEAP 的「3 個規則」
### 規則 1｜結構
* 用 完全二元樹
* 左半邊 = Min-Heap
* 右半邊 = Max-Heap
<img width="269" height="131" alt="image" src="https://github.com/user-attachments/assets/a6259818-3dc8-479c-abd8-1f2b7fcc8ce4" />

## 規則 2｜根的位置
* Min = index 1
* Max = index 2
<br>（很多課本 index 從 1 開始）

## 規則 3｜對應節點（correspondent）
* 左邊每個節點，在右邊都有一個「對應位置」
* 必須滿足：
左邊值 ≤ 對應右邊值

