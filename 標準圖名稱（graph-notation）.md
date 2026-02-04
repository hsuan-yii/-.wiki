<img width="2232" height="400" alt="image" src="https://github.com/user-attachments/assets/59eb6235-a138-4f8b-b4c4-e60745fab199" />

## Euler circuit 判斷定理
一個連通圖有 Euler circuit
⇔ 每個頂點的 degree 都是**偶數**
<img width="599" height="176" alt="image" src="https://github.com/user-attachments/assets/2cb462ca-9105-451d-953f-5102f83f931e" />
<img width="599" height="176" alt="image" src="https://github.com/user-attachments/assets/2cb462ca-9105-451d-953f-5102f83f931e" />


## Hamiltonian 漢米爾頓
點的訪問，目標是走訪圖中所有頂點，但每點只能停留一次。

定義
* * 漢米爾頓路徑 (Hamiltonian Path)：經過圖中每一個頂點恰好一次的路徑。
* * 漢米爾頓迴路 (Hamiltonian Cycle)：起點與終點相同，經過每一個頂點恰好一次（最後回到起點）。

***

* 平面圖 (Planar Graph)：可以畫在平面上，且除了頂點外，邊與邊之間完全不相交。
* 非平面圖 (Nonplanar Graph)：至少有一對邊在非頂點處產生交叉，且這種交叉是結構性的，無法透過重新排列頂點來消除。
***
* bipartite 二分圖：頂點集可以分成兩組，使得每一條邊的兩個端點分別屬於不同的組。
* 割點 (Cut Vertex)：如果移除某個點（以及與它相連的邊）後，會使原本連通的圖變成「不連通」（分裂成兩個或多個區塊），那個點就是割點。
* 割邊 (Cut Edge / Bridge)：如果移除某條邊後，會使圖變得不連通，那條邊就是割邊。