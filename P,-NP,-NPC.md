<img background="#000000" width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/270d188d-b731-4e99-88a7-3f664f744bcb" />

## P
* 問題可以利用 deterministic algorithm，並在「多項式時間內」解決。

> Polynomial time：可以在多項式時間內解決的問題。<br>
> Deterministic Algorithm：一般在寫程式的時候，都可以明確地知道下一步要做什麼。Ex: 迴圈跑幾次， 下一個要呼叫哪些函式等等。

## NP
* 指的是還沒有找到 Polynomial Time 的解，也不確定有沒有 Polynomial Time 的解，但是你一旦提供一個解，這個解可以在 Polynomial Time 內被驗證的問題。

## NP Complete
* 指的也是還沒有找到 Polynomial Time 的解，但可以在 Polynomial Time 內被驗證的問題。
但是 NPC 的問題是 NP 裡面比較難的問題，所以如果能夠證明 NPC 的問題有 P 的解，那 NP 的問題就都可以找到 P 的解。

## NP Hard
* 指的也是還沒有找到 Polynomial Time 的解，但是**不確定是不是能在 Polynomial Time 內被驗證的問題**。
* NP Hard 的問題又比 NPC 難。