# 記憶體管理單元 (MMU, Memory Management Unit)
* 直接內建在 CPU 晶片內部的。
## 四大核心重點整理：

### 1. 位址轉換 (Address Translation)

**這是 MMU 最基本、也是最重要的功能。**
* 虛擬位址 (Virtual Address, VA)： 程式碼使用的邏輯位址。
* 實體位址 (Physical Address, PA)： 記憶體條（DRAM）上真正的物理位置。
* 運作方式： 當 CPU 發出一個 VA，MMU 會查找硬體中的「頁表 (Page Table)」，將 VA 對應到 PA。

### 2. TLB：加速轉換的「快取中的快取」

**因為頁表通常存放在主記憶體中，每次轉換都要存取一次記憶體會太慢，所以 MMU 內建了一個硬體緩衝區：TLB (Translation Lookaside Buffer)。**

* 功能： 存放最近使用過的「虛擬 $\rightarrow$ 實體」位址對應關係。
* 命中 (TLB Hit)： 直接在 MMU 內部完成轉換，速度極快。
* 缺失 (TLB Miss)： 必須去查主記憶體的頁表，並將結果更新回 TLB。

### 3. 記憶體保護與權限控制 (Memory Protection)

**MMU 不只負責「找位址」，還負責「當保全」。**

* 權限檢查： 頁表項中包含 R/W/X 位元（可讀、可寫、可執行）。如果程式試圖寫入一個「唯讀」區域，MMU 會觸發 Segmentation Fault 或 Page Fault。
* 模式區分： 防止使用者模式 (User Mode) 的程式存取核心模式 (Kernel Mode) 的受保護記憶體。

### 4. 支援分頁機制與分段 (Paging & Segmentation)

**MMU 是實現現代作業系統記憶體管理技術的硬體基礎：**

* 分頁 (Paging)： 將記憶體切割成固定大小的頁面（通常是 4KB），有效解決外部碎裂問題。
* 隨選分頁 (Demand Paging)： 結合 OS，MMU 可以在資料不在記憶體時觸發缺頁中斷，將資料從硬碟調入。
* 多級頁表： 為了節省存放頁表的空間，MMU 支援多層結構（如 4-level paging in x86-64）。

***
# Page Fault（分頁錯誤）
## 1. 核心運作流程 (The Process)
* 當 CPU 存取一個無效的分頁表項（Valid-Invalid Bit 為 Invalid）時，會發生以下步驟：

> 1. 陷阱 (Trap)：CPU 向作業系統發出中斷。
> 2. 檢查：OS 檢查該位址是否合法。如果不合法（存取禁區），則發出 Segmentation Fault；如果合法但不在記憶體中，則執行分頁換入。
> 3. 尋找空閒框 (Free Frame)：在實體記憶體中找一個空格。
> 4. 磁碟 I/O：將所需的資料從硬碟讀取到記憶體中。
> 5. 更新分頁表：將該分頁標記為 "Valid"，並填入正確的實體位址。
> 6. 重啟指令：重新執行剛才被中斷的指令。

## 2. 兩大類型

並非所有的 Page Fault 都會拖慢系統，它們通常分為：
* Minor Page Fault (次要分頁錯誤)：資料其實已經在記憶體中了（例如被其他程序共享），只需要更新分頁表指向它即可。速度極快。
* Major Page Fault (主要分頁錯誤)：資料真的不在記憶體，必須從硬碟（HDD/SSD）讀取。這是系統變慢的主因，因為磁碟速度遠慢於記憶體。

## 3. 分頁置換演算法 (Replacement Algorithms)

當實體記憶體滿了，OS 必須踢出一個舊的分頁來騰出空間。常見的演算法包括：
<img width="1143" height="407" alt="image" src="https://github.com/user-attachments/assets/069b5a5b-7887-448c-8497-87483f4b6471" />

## 4. 效能殺手：Thrashing (抖動)

如果一個程序頻繁發生 Page Fault，導致作業系統花在「換入換出」的時間比「執行程式」的時間還多，這就叫 Thrashing。
* 徵兆：CPU 利用率低下，但磁碟 I/O 爆滿。
* 解決方案：增加實體記憶體、減少執行中的程序，或優化程式的 Locality (局部性)。

## 5. Page Fault 好處：
* 虛擬記憶體大於實體記憶體：你可以跑一個 64GB 的遊戲，但電腦只有 16GB RAM。
* 延遲載入 (Lazy Loading)：程式啟動時不需要把全部程式碼塞進記憶體，用到哪、載到哪。