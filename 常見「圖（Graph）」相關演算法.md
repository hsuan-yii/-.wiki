**Greedy = 用某個評分標準，選當下最好的**<br>
<img width="397" height="340" alt="image" src="https://github.com/user-attachments/assets/9e47f69c-3b4b-4442-a8de-d6010cc60360" />


## 一、圖的遍歷
### 1️⃣ DFS（Depth-First Search）
> **Time complecity: Θ(V + E)**
<img width="846" height="393" alt="image" src="https://github.com/user-attachments/assets/8323db50-613d-488a-ad7c-f5eded95d5bb" />

### 2️⃣ BFS（Breadth-First Search）
> **Time complecity: O(V^2)或Θ(E log V))**
<img width="830" height="407" alt="image" src="https://github.com/user-attachments/assets/3d66dea8-fb2f-4123-82ce-bed533d1151c" />

## 二、單源最短路徑 (Single-Source Shortest Path)
### 3️⃣ Dijkstra
* 非負的加權圖
* 每次選擇「距離起點最近」的尚未處理節點
> **Time complecity: <br>
(a) 用 Array（沒 heap）：O(V^2)<br>
(b) 用 Binary Heap（最常考）：Θ(E log V))**<br>
(c) 用 Fibonacci Heap：Θ(E + V log V)**<br>
<img width="587" height="296" alt="image" src="https://github.com/user-attachments/assets/8a69ea4e-6e5d-4364-b12f-6708e18e6f58" />

## 三、最小生成樹（MST）
* 是一個無環圖，包含了所有原圖中的節點，並且連接這些節點的邊數正好是節點數減一。
### 6️⃣ Prim
* 策略：從某一個頂點開始，每次選擇與當前樹相連且權重最小的邊，擴展到新的頂點。
> 1. 初始化：首先，選擇一個起始節點，將其視為最小生成樹的一部分，同時初始化一個空的最小生成樹。
> 2. 找到最小邊：在已經選中的節點和未選中的節點之間，選擇一條權重最小的邊，並將其添加到最小生成樹中。這個邊的一個端點必須是已選中的節點，另一個端點必須是未選中的節點。
> 3. 重複步驟2：持續執行步驟2，直到最小生成樹包含了所有節點。<br>
> **Time complecity: O(V^2)或O(E + V log V)**
<img width="907" height="484" alt="image" src="https://github.com/user-attachments/assets/76009dda-b7d4-4da3-9561-ecb45c92a9e0" />

### 7️⃣ Kruskal
* 策略：將邊按權重從小到大排序，每次選擇權重最小且不會形成「環（Cycle）」的邊。
> 1. 初始化：首先，將所有的邊按照權重升序排序，同時初始化一個空的最小生成樹。
> 2. 依次選擇最小權重的邊：從排序後的邊中選擇權重最小的邊，然後將其添加到最小生成樹中。
> 3. 檢查是否形成循環：在添加新邊之後，檢查是否形成了循環。如果形成循環，則捨棄該邊，以確保生成樹的連通性，然後繼續選擇下一個最小權重的邊。
> 4. 重複步驟2和步驟3：持續執行步驟2和步驟3，直到最小生成樹包含所有節點或所有邊已經被考慮完。
> **Time complecity: O(E log E)**
<img width="861" height="433" alt="image" src="https://github.com/user-attachments/assets/f26ff707-b949-493f-83d4-a659f22760db" />

## 四、連通性 / 結構分析
* 1. 連通圖（Connected Graph）：一個連通圖是一個圖，其中每一對節點都有至少一條路徑相連。**從圖中的任何一個節點出發，可以到達圖中的任何其他節點**。
* 2. 連通分量（Connected Component）：一個連通分量是一個連通圖中的極大連通子圖，無法將其擴展為更大的連通子圖，而且**該連通分量中的任意節點都不能透過邊連接到其他連通分量中的節點**。連通分量可以是單一節點（孤立點）或包含多個節點。
* 3. 強連通分量（Strongly Connected Component）：強連通分量是在有向圖中定義的概念，**任兩個節點之間都可以互相達到**。
* 4. Articulation Point（割點）：讓一張無向圖維持連通，不可或缺的點。只要從一張無向圖上移除了關節點（以及與之相連的邊），就會讓這張圖分離成更多部分，變得不連通。
<img width="716" height="262" alt="image" src="https://github.com/user-attachments/assets/b8cee854-3139-4eea-82fc-1e47c4703baf" />

