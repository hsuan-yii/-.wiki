**核心思想是：將原問題拆解成多個子問題，先解決並記錄子問題的解，當需要時直接查詢，從而提升效率。這種方法通常用於遞迴解法會產生大量重複計算的情況**
### ✅ 1. 最佳子結構（Optimal Substructure）
* 可以分解為重複出現的子問題

### ✅ 2. 子問題重複出現（Overlapping Subproblems）
*  問題的最優解可以由子問題的最優解組合而成

## DP 常見兩種寫法（一定會考）
1️⃣ Top-down（遞迴 + 記憶）
* 像遞迴
* 用 memo 存結果
* 好理解

2️⃣ Bottom-up（表格慢慢填）
* 不用遞迴
* 通常比較快
* 比賽常用

### DP Time Complexity = 狀態數 × 每個狀態花的時間

## 經典範例
* 費波那契數列 (Fibonacci Sequence): $F(n) = F(n-1) + F(n-2)$，用陣列儲存已計算的值
* 最短路徑問題 (Shortest Path): 如 Floyd-Warshall 演算法
* 背包問題 (Knapsack Problem): 給定物品重量和價值，求在容量限制下的最大總價值
* 最長公共子序列 (Longest Common Subsequence, LCS): 求兩個序列的最長公共子序列長度