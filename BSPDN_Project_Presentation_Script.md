# 45-minute Project Presentation 完整中文講稿

**Adjoint-Guided Two-Stage Backside PDN Synthesis with Spacing-Aware TSV Placement**

本講稿適用於同學間的研究分享，保留英文專有名詞、數學推導與演算法的設計動機，並以自然的口語敘述說明每個步驟之間的關係。

| 章節 | 預計時間 |
|---|---:|
| Introduction & Previous Work | 3 min |
| Preliminaries & Problem Formulation | 8 min |
| Methodology — Circuit Modeling | 4 min |
| Methodology — nTSV Assignment | 17 min |
| Methodology — Backside PG Routing | 9 min |
| Experimental Results | 3 min |
| Conclusion | 1 min |
| **Total** | **45 min** |

---

# 1. Introduction

## 1.1 Motivation

隨著半導體製程技術的進步，在相同的晶片面積下，我們可以放入更多的 instances，因此晶片的 power density 也隨之增加。

這樣的發展帶來了兩個主要的 Physical Design 問題。

第一個是 **Power Integrity**。隨著電流需求增加，電流流經具有電阻的 Power Delivery Network（PDN）時，會產生更大的 IR drop，進而影響 instances 的實際操作電壓。

第二個是 **Routing Congestion**。在傳統的 Frontside PDN 架構中，power、ground 和 signal nets 必須共用晶片正面的金屬繞線資源。為了改善 power integrity，我們可能需要使用更多的金屬資源建立 PDN，但同時也會壓縮 signal routing 的空間，增加 routing congestion 以及滿足 DRC 的難度。

## 1.2 Backside Power Delivery Network

為了解決上述問題，近年來提出了 Backside Power Delivery Network，也就是將 power delivery network 從晶片正面移到 silicon substrate 的背面。

透過將 power routing 與 signal routing 分離，可以釋放正面的金屬繞線資源，同時改善供電路徑。

以 imec 提出的 backside technology 為例，instances 透過 Buried Power Rails（BPRs）取得電源，而 BPR 則透過 nanoscale Through-Silicon Vias（nTSVs）與背面的金屬網路連接。

不過，這樣的架構也帶來了新的設計挑戰。

由於 nTSV 的製程與幾何限制，nTSVs 之間必須維持一定的 spacing。此外，BPR 與 nTSV 本身具有較高的電阻，因此 nTSV 的數量及位置分布，會直接影響 instances 的 IR drop。

## 1.3 Previous Work and Research Gap

過去的研究主要透過預先定義的 backside network，或者同時考慮 backside metal straps 與 nTSV assignment，來完成 BSPDN synthesis。

然而，當 nTSV 的位置受到預定義的 routing topology 限制時，可能無法將 nTSV 放置在電性表現較佳的位置。

因此，我們希望探討的是：

**能不能先根據 instance power demand 與電路的電性表現，決定 nTSV 的數量及位置，再根據這些 nTSV 建立 backside power network？**

基於這個想法，我們提出一個 two-stage BSPDN synthesis framework，將 nTSV assignment 與 backside PG routing 分成兩個階段進行最佳化。

---

# 2. Preliminaries

## 2.1 nTSV Spacing Constraints

在介紹演算法之前，首先要了解 nTSV 的幾何限制。

由於 nTSV spacing 通常大於 standard-cell row height，所以當我們放置一個 nTSV 時，不只需要考慮同一條 BPR 上的其他 nTSVs，也需要考慮鄰近 BPR 上的 nTSVs。

在本研究中，我們將 nTSV 的 minimum center-to-center spacing 設定為 2.5 倍的 row height。

假設兩個 nTSVs 所在的 BPR 相隔 $k$ 個 row heights，那麼根據幾何關係，可以得到兩個 nTSVs 在水平方向上所需要維持的最小距離：

$$
d_k=\sqrt{\max(0,S_{\mathrm{TSV}}^2-(kH)^2)}
$$

其中，$H$ 是 standard-cell row height，$S_{\mathrm{TSV}}$ 是 minimum nTSV spacing。

因此，nTSV assignment 並不是單獨決定每條 rail 上的 nTSV 位置，而是需要考慮相鄰 rails 之間的 spacing interaction。這也是後續演算法需要進行 global legalization 的原因。

## 2.2 Power Integrity and Effective Instance Voltage Drop

接著介紹本研究使用的電性評估指標。

在傳統 IR drop analysis 中，我們可能會分別觀察 VDD pin 的 voltage drop，以及 VSS pin 的 voltage rise。

然而，對一個 instance 而言，真正影響其電路操作的是 VDD 與 VSS 之間的有效電壓差。

因此，我們將 instance 的 effective voltage 定義為：

$$
V_i^{\mathrm{eff}}=V_i^{\mathrm{DD}}-V_i^{\mathrm{SS}}
$$

而 Effective Instance Voltage Drop（EIVD）則定義為 nominal supply voltage 與實際有效電壓之間的差值：

$$
E_i=(V_{\mathrm{DD}}-V_{\mathrm{SS}})-V_i^{\mathrm{eff}}
$$

展開後，可以得到：

$$
E_i=(V_{\mathrm{DD}}-V_i^{\mathrm{DD}})+(V_i^{\mathrm{SS}}-V_{\mathrm{SS}})
$$

也就是 supply-pin voltage drop 加上 ground-pin voltage rise。

舉例來說，如果 nominal supply voltage 為 0.8 V，而某個 instance 的 VDD pin 為 0.76 V、VSS pin 為 0.02 V，那麼該 instance 的實際有效電壓只有 0.74 V，因此 EIVD 為 60 mV。

這也是為什麼我們後續會同時考慮 power network 與 ground network，而不只是分別最佳化兩者。

## 2.3 Circuit Analysis and Matrix Representation

為了在最佳化過程中取得電路的電性反饋，我們需要先了解如何將 resistive circuit 轉換成矩陣形式。

對一個電阻網路中的任意 node，根據 Kirchhoff's Current Law（KCL），可以建立該 node 的電流平衡方程式。

將所有 node 的方程式整合後，就可以得到：

$$
\mathbf G\mathbf v=\mathbf i
$$

其中：

- $\mathbf G$：Conductance matrix
- $\mathbf v$：Node voltage 或依模型定義的 voltage-loss vector
- $\mathbf i$：對應的 Current vector

當已知電路的 conductance matrix 以及 current vector，就可以透過求解線性方程組得到每個 node 的電壓。

### Circuit Solving Methods

最直觀的方式是直接計算反矩陣：

$$
\mathbf v=\mathbf G^{-1}\mathbf i
$$

但當電路規模變大時，直接計算反矩陣會造成較高的時間與記憶體成本。

另一種方式是使用 LU factorization，將矩陣分解為 lower triangular matrix 與 upper triangular matrix：

$$
\mathbf G=\mathbf L\mathbf U
$$

接著透過 forward substitution 和 backward substitution 求解。

此外，當 conductance matrix 滿足適當條件時，也可以使用 Conjugate Gradient（CG）等 iterative solver。

這些方法的目的都是求出相同的電路解，只是在 computational complexity、memory usage，以及適用的矩陣結構上有所不同。

## 2.4 Voltage Response and Sensitivity

接下來介紹一個與後續方法有關的重要概念。

假設我們已經知道原始電路的 node voltages，現在希望在某個 node 新增一個 voltage source，是否可以利用原有的電路資訊，估計新增電源對其他 nodes 的電壓影響，而不需要重新建立整個電路？

首先，我們可以在目標 node 注入一個 unit test current，並求解：

$$
\mathbf G\mathbf z=\mathbf e_j
$$

其中，$\mathbf e_j$ 表示在第 $j$ 個 node 注入單位電流。

求解後得到的 $\mathbf z$，代表在該 node 注入單位電流時，所有 nodes 的 voltage response。

其中：

$$
R_{\mathrm{th},j}=z_j
$$

代表由該 node 觀察到的 Thevenin equivalent resistance。

而 $z_i$ 則代表 node $i$ 對 node $j$ 電流注入的 transfer impedance。

如果我們現在透過電阻 $R_a$，將一個電壓源 $V_a$ 連接至 node $j$，則新增電源提供的電流可以表示為：

$$
I_a=\frac{V_a-V_j}{R_a+R_{\mathrm{th},j}}
$$

因此，其他 node 的電壓變化量為：

$$
\Delta V_i=z_i I_a
$$

這個概念說明了，我們可以利用原始電路的 voltage response，分析電路結構改變對其他 nodes 的影響。

後續會進一步利用 sensitivity analysis 和 adjoint method，作為 nTSV placement 與 metal resource allocation 的最佳化指引。

## 2.5 Problem Formulation

了解上述幾何與電性條件後，接著定義本研究所要解決的問題。

給定已完成 placement 的 design、instances 的 power demand、BPR geometry，以及 power pad locations，我們希望決定：

- 每條 rail 上的 nTSV 數量。
- 每個 nTSV 的位置。
- Backside metal 的連接方式與資源分配。

同時，設計結果必須滿足 nTSV spacing constraints、PG connectivity，以及 backside routing DRC。

最佳化的主要目標是降低 instance-level EIVD，尤其是 worst-case EIVD。

換句話說，我們希望在有限的 nTSV 與金屬資源下，建立一個合法且具有良好 power integrity 的 BSPDN。

---

# 3. Methodology — Circuit Modeling

## 3.1 Motivation of Circuit Modeling

在前面的 Preliminaries 中，已經介紹如何將電路轉換成矩陣形式，並透過數值方法求解電路中的 node voltages。

接下來要介紹的是，在我們提出的方法中，如何建立適合最佳化演算法使用的 circuit model。

為了降低整個供電路徑上的 IR drop，我們希望利用 instance power demand 與 IR drop distribution 作為 guidance，決定供電資源的分配方式。

因此，我們將 BSPDN synthesis 分成兩個主要的最佳化階段：

1. nTSV Assignment
2. Backside PG Routing

然而，在進行 nTSV assignment 時，backside routing network 尚未建立，因此我們無法直接取得完整的 3D resistive network。

如果每次調整 nTSV 的位置，都需要預測完整的 backside network topology，並重新求解整個 3D 電路，將產生非常龐大的計算成本。

因此，我們希望透過 circuit partitioning 與 equivalent circuit modeling，在保留重要電性特徵的情況下，降低電路求解的複雜度。

## 3.2 Layer-wise Circuit Partitioning

首先，我們根據 BSPDN 的供電架構，將電路分成三個部分：

- BPR network
- nTSV connections
- Backside routing network

其中，nTSV 是 BPR 與 backside network 之間的橋樑，而且 nTSV 必須放置在 BPR 上。

由於 BPR 與 nTSV 具有較高的電阻，其電壓損失在整體供電路徑中占有重要的比例。

因此，nTSV 的數量與位置分布，會直接影響 BPR 上的供電距離、電流分布，以及 nTSV 本身所承載的電流。

基於這個特性，在 nTSV assignment 階段，我們先著重於 BPR 與 nTSV 的電性最佳化，再於第二階段進行 backside routing network 的最佳化。

## 3.3 From 3D BSPDN to 1D Circuit

為了加速 nTSV assignment 過程中的電路求解，我們將原本的 3D 電路簡化成以 BPR 為單位的 1D resistive circuit。

首先，將每個 instance 視為一個具有固定電流需求的 current source，其 current demand 可以根據 instance power 與 nominal supply voltage 得到：

$$
I_i=\frac{P_i}{V_{\mathrm{DD}}-V_{\mathrm{SS}}}
$$

接著，根據相鄰 nodes 之間的距離計算 BPR segment 的電阻：

$$
R_{p,p+1}=r_{\mathrm{BPR}}(\xi_{p+1}-\xi_p)
$$

而每個 nTSV 則可以視為一個 ideal voltage source 串聯一個等效電阻的供電支路。

在這個簡化模型中，我們先以 nTSV resistance 表示供電支路的主要電阻；若有適當的 backside network resistance estimation，也可以將其納入等效阻抗。

透過這種建模方式，每條 BPR 都可以獨立形成一個一維電路，並建立相對應的 conductance matrix。

由於電路只包含相鄰 nodes 之間的 BPR connections，以及 nTSV supply branches，因此其 conductance matrix 具有 tridiagonal structure，可以利用線性時間的求解方法進行電路分析。

這樣一來，我們就能快速取得每條 rail 的 voltage distribution，並在後續 nTSV 位置最佳化過程中，即時提供電性反饋。

---

# 4. Stage I — nTSV Assignment

## 4.1 Overview

接下來正式進入 two-stage BSPDN synthesis 的第一個階段，也就是 nTSV assignment。

這個階段的核心概念是：**如何從沒有 nTSV 的設計建立初始解，再逐步改善初始解的電性表現與幾何合法性。**

由於 nTSV spacing constraints 的限制，如果在 rail 上放置太少的 nTSVs，可能會導致供電路徑過長，使電性表現不佳。

相反地，如果放置過多的 nTSVs，雖然可能降低電壓損失，卻也會壓縮後續 nTSV 移動與 legalization 的空間，甚至使得整體 placement 難以滿足 spacing constraints。

因此，我們將 nTSV assignment 分成三個步驟：

| 步驟 | 主要目的 |
|---|---|
| Step 0 — Initialization | 決定 nTSV 數量與初始位置 |
| Step 1 — Intra-Rail Optimization | 最佳化每條 rail 上的 nTSV 位置 |
| Step 2 — Legalization and Refinement | 解決 spacing violations，並改善 instance EIVD |

## 4.2 Step 0 — nTSV Count Estimation and Initialization

### 4.2.1 Electrical Count Estimation

首先，我們希望根據每條 rail 的 current demand 與 power distribution，決定適當的 nTSV 數量。

這邊會透過兩種不同的 estimation，分別建立電性與幾何上的 nTSV count 估計範圍。

首先介紹電性評估方式。

假設有一條長度為 $L_r$、總電流需求為 $I_r$ 的 BPR，並且在這條 rail 上放置 $N$ 個 nTSVs。

為了建立一個 reference circuit，我們假設：

- BPR 上的電流密度為均勻分布。
- 每個 nTSV supply branch 的等效電阻相同。
- nTSVs 均勻分布在 rail 上。

在這些假設下，每個 nTSV 所負責供電的區域大小相同，每個區域的長度為：

$$
\frac{L_r}{N}
$$

因此，每個 nTSV 所承載的電流也相同：

$$
I_{\mathrm{TSV}}=\frac{I_r}{N}
$$

首先，nTSV 本身所造成的電壓損失為：

$$
V_{\mathrm{TSV}}=\frac{I_rR_{\mathrm{TSV}}}{N}
$$

接著觀察 BPR 上的電流分布。

*（搭配 current waveform 示意圖）*

圖中的橫軸代表 BPR 上的位置，縱軸代表流經 BPR segment 的電流大小。

每個 nTSV 會從中心位置向左右兩個方向供電。在均勻負載的假設下，流經 BPR 的電流會隨著供電距離增加而線性減少。

在 nTSV 旁邊，每一側的電流大小為：

$$
\frac{I_r}{2N}
$$

而到達供電區域的邊界時，電流會降為零。

因此，每個 half-span 上的平均電流為：

$$
I_{\mathrm{avg}}=\frac{I_r}{4N}
$$

而 half-span 的電阻為：

$$
R_{\mathrm{BPR}}=r_{\mathrm{BPR}}\frac{L_r}{2N}
$$

將兩者相乘，可以得到 BPR 的最大電壓損失：

$$
V_{\mathrm{BPR}}=\frac{I_rr_{\mathrm{BPR}}L_r}{8N^2}
$$

最後，將 nTSV 與 BPR 上的電壓損失相加：

$$
\boxed{V_{\mathrm{est}}(N)=\frac{I_rR_{\mathrm{TSV}}}{N}+\frac{I_rr_{\mathrm{BPR}}L_r}{8N^2}}
$$

從這個公式可以觀察到，隨著 nTSV 數量增加，nTSV 上的電壓損失會以 $1/N$ 的趨勢下降，而 BPR 上的電壓損失則會以 $1/N^2$ 的趨勢下降。

因此，我們可以利用這個公式，根據每條 rail 的 current demand、rail length 與 voltage-drop target，估計初始所需的 nTSV 數量。

### 4.2.2 Geometric Count Estimation

接著介紹第二個評估方式，也就是幾何上的 nTSV count estimation。

前面的 electrical estimation 告訴我們，從電性的角度大約需要多少個 nTSVs。

然而，我們還需要考慮，在 spacing constraints 的限制下，每條 rail 大約可以容納多少個 nTSVs。

首先，找出會與 target rail 產生 nTSV spacing interaction 的所有鄰近 rails。

接著，假設在每個水平週期 $T$ 內，每條 spacing-interacting rail 都放置一個 nTSV，並形成 staggered periodic placement。

我們會枚舉這些 nTSVs 的相對排列順序，計算每種排列所需要的最小水平距離，同時檢查週期內與相鄰週期之間的 spacing constraints。

在所有合法的排列組合中，找出最短的可行週期 $T_{\min}$。

根據這個週期以及 rail 的長度，可以得到幾何上的 nTSV count cap：

$$
N_{\mathrm{cap},r}=1+\left\lfloor\frac{L_r}{T_{\min}}\right\rfloor
$$

透過這個方式，可以避免在初始化階段放置過多的 nTSVs，為後續的位置最佳化與 legalization 保留適當的空間。

### 4.2.3 Load-Aware Candidate Generation

在取得 nTSV count 的估計範圍後，接下來要決定 nTSVs 的初始位置。

如果只是將 nTSVs 均勻放置在 rail 上，並沒有考慮真實的 instance power distribution。

因此，我們使用 cumulative power distribution 來產生 nTSV candidates。

首先，按照 instances 在 BPR 上的位置，將其 power demand 進行累積。

接著，根據預計放置的 nTSV 數量 $N$，將累積 power 分成 $N$ 個等量區間，並在每個區間選擇一個 nTSV candidate。

這樣一來，在 power demand 較高的區域，會自然產生較密集的 nTSV candidates；而在 power demand 較低的區域，nTSV 分布則會相對稀疏。

但是，目前所得到的 candidates 尚未考慮 nTSV spacing constraints。

因此，我們需要調整這些位置，使其符合幾何限制，同時盡可能維持原本 load-aware placement 的特性。

### 4.2.4 Intra-Rail Spacing Projection

為了得到符合 intra-rail spacing constraints 的 nTSV placement，我們建立一個 least-squares optimization problem。

假設原本的 nTSV candidate 位置為 $x_j^0$，調整後的位置為 $x_j$。

我們希望最小化實際位置與原始 candidate 位置之間的位移：

$$
\min_{\mathbf x}\sum_{j=1}^{N}(x_j-x_j^0)^2
$$

同時滿足：

$$
x_{j+1}-x_j\geq d_0
$$

其中，$d_0$ 代表同一條 rail 上兩個 nTSVs 之間的最小間距。

接著，透過以下變數代換：

$$
y_j=x_j-(j-1)d_0
$$

原本的 spacing constraint 就可以轉換成：

$$
y_{j+1}\geq y_j
$$

因此，原本具有 spacing constraints 的最佳化問題，可以轉換成一個 isotonic regression problem。

我們可以使用 Pool Adjacent Violators Algorithm（PAVA），在 $O(N)$ 的時間複雜度內求得符合 intra-rail spacing constraints，且與原始 candidates 位移差距最小的位置組合。

### 4.2.5 Electrical Evaluation and Count Update

最後，根據 PAVA 調整後的 nTSV placement，建立對應的 1D circuit model，並計算 rail 上的 worst-case voltage loss。

如果 worst-case voltage loss 仍然超過設定的 threshold，而且 nTSV 數量尚未達到 geometric count cap，我們就增加該 rail 上的 nTSV 數量，再重新執行 candidate generation、spacing projection 與 electrical evaluation。

透過這樣的 iterative process，我們可以根據實際 power distribution，決定每條 rail 上適當的 nTSV 數量，以及符合 intra-rail spacing constraints 的初始位置。

完成這個步驟後，就已經從原本沒有 nTSV 的設計，建立了一個具有電性考量的初始 placement。

## 4.3 Step 1 — Adjoint-Guided Intra-Rail Optimization

### 4.3.1 Optimization Objective

在 Step 0 中，我們已經決定每條 rail 的 nTSV 數量及初始位置。

接下來，在固定 nTSV 數量的情況下，我們希望進一步調整每個 nTSV 的位置，降低 rail 上的 worst-case voltage loss。

最直接的 objective function 是：

$$
\max_p v_p
$$

其中，$v_p$ 代表 node $p$ 的 voltage loss。

然而，max function 在最大值切換的位置可能不可微分，因此不利於後續的 gradient-based optimization。

為了取得一個平滑且可微分的 objective function，我們使用 Log-Sum-Exp（LSE）近似原本的 worst-case voltage loss：

$$
J_r(\mathbf v)=\frac{1}{\beta}\log\left(\sum_p\exp(\beta v_p)\right)
$$

其中，$\beta$ 控制 LSE function 與 max function 之間的近似程度。

透過這個方式，不只是 worst node，其他 voltage loss 較高的 nodes 也能對 objective function 產生影響。

### 4.3.2 Objective Gradient

接下來，我們希望根據目前的電路狀態，決定每個 nTSV 應該往哪個方向移動，以及移動多少距離。

首先定義：

$$
\mathbf q_r=\frac{\partial J_r}{\partial\mathbf v_r}
$$

對於每個 node，其 gradient 可以表示為：

$$
q_p=\frac{\exp(\beta v_p)}{\sum_k\exp(\beta v_k)}
$$

這個值代表各 instance node 的 voltage loss 對 objective function 的影響程度。

從公式可以觀察到，voltage loss 越大的 node，其 gradient weight 也會越大，因此後續最佳化會更重視這些電性表現較差的位置。

### 4.3.3 Derivation of Location Sensitivity

現在，我們已經知道每個 node voltage 對 objective function 的影響程度。

但是，我們真正想要最佳化的變數並不是 node voltage，而是 nTSV 的位置。

因此，接下來需要推導 nTSV location 與 objective function 之間的關係。

首先，對一條 rail 而言，其電路方程式可以表示為：

$$
\mathbf G_r(\mathbf x_r)\mathbf v_r=\mathbf i_r
$$

其中，$\mathbf x_r$ 代表 rail 上所有 nTSV 的位置。

當 nTSV 位置發生變化時，與該 nTSV 相鄰的 BPR segments 長度會改變，進而改變 conductance matrix。

在固定 current demand 與 circuit topology 的條件下，對第 $j$ 個 nTSV 的位置 $x_{r,j}$ 進行微分：

$$
\frac{\partial\mathbf G_r}{\partial x_{r,j}}\mathbf v_r+
\mathbf G_r\frac{\partial\mathbf v_r}{\partial x_{r,j}}=0
$$

重新整理後，可以得到：

$$
\frac{\partial\mathbf v_r}{\partial x_{r,j}}=
-\mathbf G_r^{-1}\frac{\partial\mathbf G_r}{\partial x_{r,j}}\mathbf v_r
$$

接著，利用 chain rule，可以將 objective function 對 nTSV 位置的 sensitivity 表示為：

$$
\begin{aligned}
\gamma_{r,j}
&=\frac{\partial J_r}{\partial x_{r,j}}\\
&=\mathbf q_r^T\frac{\partial\mathbf v_r}{\partial x_{r,j}}
\end{aligned}
$$

將前面的電路推導結果代入：

$$
\gamma_{r,j}=-\mathbf q_r^T\mathbf G_r^{-1}
\frac{\partial\mathbf G_r}{\partial x_{r,j}}\mathbf v_r
$$

如果直接利用這個公式，針對每個 nTSV 分別求解 voltage sensitivity，將需要較高的計算成本。

因此，我們引入 adjoint parameter：

$$
\mathbf G_r^T\boldsymbol\lambda_r=\mathbf q_r
$$

根據這個 adjoint equation，可以得到：

$$
\boldsymbol\lambda_r^T=\mathbf q_r^T\mathbf G_r^{-1}
$$

最後，將其代入原本的公式：

$$
\boxed{\gamma_{r,j}=-\boldsymbol\lambda_r^T
\frac{\partial\mathbf G_r}{\partial x_{r,j}}\mathbf v_r}
$$

這就是我們用來評估每個 nTSV 移動方向的 location sensitivity。

透過一次 forward solve 與一次 adjoint solve，我們就可以計算同一條 rail 上所有 nTSVs 的 location sensitivity，而不需要針對每個 nTSV 分別重新求解電路。

此外，由於移動一個 nTSV 主要影響其相鄰的 BPR segments，因此 $\partial\mathbf G_r/\partial x_{r,j}$ 只涉及局部的 conductance entries。

### 4.3.4 Sensitivity-Guided Displacement

在得到每個 nTSV 的 sensitivity 之後，接下來要決定實際的 nTSV displacement。

首先，將所有 nTSVs 的位移表示為：

$$
\mathbf p_r=[p_{r,1},p_{r,2},\ldots,p_{r,N}]^T
$$

利用 sensitivity，可以對 objective function 的變化量進行 first-order approximation：

$$
\Delta J_r\approx\boldsymbol\gamma_r^T\mathbf p_r
$$

但是，如果只考慮這個 linear term，演算法可能會傾向讓 nTSVs 產生過大的位移。

因此，我們加入一個 quadratic displacement penalty，建立 Equation (13) 的 objective function：

$$
\min_{\mathbf p_r}\boldsymbol\gamma_r^T\mathbf p_r+
\frac{1}{2\eta}\|\mathbf p_r\|_2^2
$$

第一項代表預估的電性改善量，第二項則用來控制 nTSV 的移動距離。

由於這是一個 convex quadratic objective，若暫時不考慮 constraints，其最佳解位於一階微分為零的位置：

$$
\nabla_{\mathbf p_r}J=\boldsymbol\gamma_r+\frac{\mathbf p_r}{\eta}=0
$$

因此：

$$
\boxed{\mathbf p_r^*=-\eta\boldsymbol\gamma_r}
$$

從這個式子可以看出兩個特性。

第一，nTSV 會傾向往 objective function 下降的方向移動。

第二，sensitivity magnitude 越大的 nTSV，會具有越大的 preferred displacement。

也就是說，在有限的移動空間下，演算法會優先考慮能夠帶來較大電性改善的 nTSVs。

### 4.3.5 Displacement Constraints

然而，nTSVs 並不能自由地移動。

因此，在求解 displacement 時，需要同時滿足以下限制：

| Constraint | 目的 |
|---|---|
| Core bounds | 確保 nTSV 不會移動到 core 外 |
| Same-rail spacing | 維持同一條 rail 上的 nTSV spacing |
| Topology intervals | 避免單次移動超出所使用的 circuit topology |
| Movement limit | 限制單次 iteration 的最大移動距離 |

其中，topology interval 是這個方法中需要特別考慮的部分。

### 4.3.6 Topology-Aware Sensitivity

在前面的 location sensitivity 推導中，我們假設 nTSV 移動時，電路的 topology 維持不變，只有 BPR segment resistance 發生變化。

但是，當 nTSV 移動並跨過 instance connection 時，電路中的 node 關係就會發生改變。

尤其是當 nTSV 與 instance connection 位於相同位置時，nTSV 向左移動與向右移動，會產生不同的 circuit topologies。

因此，左右兩個方向的 sensitivity 也可能不同。

*（搭配 original topology、left topology、right topology 三張示意圖）*

針對這種特殊情況，我們分別評估左側與右側的 one-sided sensitivity，再根據兩個方向的電性表現以及可行移動範圍，決定適當的移動方向。

因此，我們在 displacement optimization 中加入 topology interval constraints，使得 sensitivity 所預測的電性變化與實際使用的 circuit topology 保持一致。

### 4.3.7 Backtracking and Electrical Validation

透過 sensitivity 所得到的 displacement，主要是根據 first-order approximation 進行預測。

因此，並不能保證調整後的 nTSV placement 一定會改善實際的 voltage loss。

為了避免接受不良的移動結果，我們使用 backtracking mechanism 進行電性驗證。

首先，根據求得的 displacement 更新 nTSV locations：

$$
\mathbf x_r^{\mathrm{trial}}=\mathbf x_r+\alpha\mathbf p_r
$$

其中，$\alpha$ 為 step size。

接著，利用新的 nTSV locations 建立電路，並重新求解實際的 voltage distribution。

如果新的結果符合 electrical acceptance conditions，就接受這次移動。

如果沒有達到預期的改善，就縮小 step size：

$$
\alpha\leftarrow\rho\alpha,\qquad 0<\rho<1
$$

並再次進行電路計算。

透過這個方式，可以避免因為 sensitivity approximation 或者過大的 displacement，造成電性表現變差。

### 4.3.8 Algorithm 1 — Overall Intra-Rail Optimization

最後，利用 Algorithm 1 整合前面所介紹的所有步驟。

每次 iteration 中，我們首先進行 forward solve，取得目前的 rail voltage distribution。

接著計算 objective gradient，並進行 adjoint solve，取得 adjoint parameter。

根據這些資訊，可以計算所有 nTSVs 的 location sensitivity。

同時，檢查是否有 nTSV 與 instance connection 重疊的特殊情況，並處理對應的 topology-dependent sensitivity。

接著，根據 sensitivity 與 displacement constraints，求出每個 nTSV 的移動方向及位移量。

最後，透過 backtracking 進行實際的電路驗證，並更新 nTSV placement 與 circuit model。

這個過程會持續進行，直到達到 convergence condition 或 iteration limit。

完成 Step 1 後，每條 rail 都已經具有固定的 nTSV 數量，以及經過電性最佳化的位置分布。

## 4.4 Step 2 — Global Legalization and Refinement

完成 Step 1 後，各條 rail 已經獨立完成位置最佳化。

然而，由於前面的演算法主要考慮 intra-rail spacing，因此不同 rails 之間的 nTSVs 仍然可能存在 spacing violations。

因此，Step 2 的目的是解決剩餘的 same-rail 與 inter-rail spacing violations，並進一步改善 instance-level EIVD。

我們將這個步驟分成兩個部分：

- Global Legalization
- EIVD-Guided Refinement

### 4.4.1 Critical Region and Conflict Prioritization

首先，根據 Step 1 所得到的 nTSV placement，分別計算 VDD rails 與 VSS rails 的 voltage distribution。

接著，重建每個 instance 的 EIVD，找出電性表現較差的 critical instances，以及其所在的 critical regions。

同時，檢查目前所有 nTSVs 之間的 spacing constraints，建立 conflict pair list。

在 legalization 的過程中，我們會優先處理與 critical instances 或 critical regions 相關的 conflict pairs。

這樣做的原因是，legalization 不可避免地會改變 nTSV 的位置，因此我們希望優先處理對整體 power integrity 較重要的區域。

### 4.4.2 Split-and-Ripple Movement

為了解決一個 nTSV conflict pair，我們首先對這兩個 nTSVs 產生一個 primary split movement，將它們往不同方向推開。

然而，當這兩個 nTSVs 發生移動時，可能會與鄰近的 nTSVs 產生新的 spacing violations。

因此，我們會根據 primary split 的移動方向，進一步將受到影響的鄰近 nTSVs 向外推開。

這個由主要移動所衍生的連鎖移動，稱為 ripple movement。

*（搭配 before、primary split、ripple movement 三個階段的示意圖）*

因此，一次完整的 legalization trial 包含：

- 原始 conflict pair 的 primary split。
- 所有由 primary split 所引發的 ripple movements。

### 4.4.3 Trial Evaluation and Selection

對於同一個 conflict pair，我們可以產生不同的 split-and-ripple trials。

但這些 trials 所造成的電性影響可能不同。

因此，我們使用前面所得到的 location sensitivities，根據 Equation (16) 評估每個 trial 所造成的預估 objective change。

概念上可以表示為：

$$
\Delta J_{\Omega}\approx\sum_{j\in\mathcal M}\gamma_{\Omega,j}\Delta x_j
$$

其中，$\mathcal M$ 包含一次 trial 中所有受到 primary split 與 ripple movements 影響的 nTSVs。

透過這個方式，我們可以快速排序不同的 trials，再針對具有較佳預估結果的 candidates 進行完整的電路評估。

最後，在滿足幾何條件並能減少 spacing conflicts 的候選解中，根據電性評估規則選擇適當的 trial，更新 nTSV placement。

接著重新檢查 conflict pairs，並重複這個過程，直到所有 spacing violations 都被解決，或者演算法無法繼續找到可接受的 legalization trial。

需要注意的是，legalization 階段的第一優先目標是取得合法的 nTSV placement，因此某些必要的移動可能會造成暫時性的電性退化。

### 4.4.4 EIVD-Guided Refinement

當所有 nTSVs 都符合 spacing constraints 後，接下來進行 refinement。

這個階段不再以解決 spacing violations 為主要目的，而是希望進一步改善 critical instances 的電性表現。

我們主要觀察以下三個 EIVD metrics：

- Worst-case EIVD
- Top-100 mean EIVD
- Top-1% mean EIVD

在 refinement 中，我們同樣使用 location sensitivity 決定 nTSV 的 preferred movement direction。

與 legalization 不同的是，這邊的 primary movement 只會選擇一個 nTSV 進行移動。

如果該 nTSV 的移動會影響其他 nTSVs 的 spacing，則透過 ripple movements 調整鄰近 nTSVs 的位置，以維持整體 placement 的合法性。

最後，利用實際電路計算評估這次移動是否能夠改善 critical instances 的 EIVD。

完成 Step 2 後，我們就得到一個固定 nTSV 數量、符合 spacing constraints，且經過電性最佳化的 nTSV placement。

---

# 5. Stage II — Backside PG Routing

## 5.1 Routing Objectives

完成 nTSV assignment 後，接下來進入第二個階段，也就是 backside PG routing。

這個階段主要有兩個目標。

第一個是 **Connectivity**，也就是確保每個 nTSV 都具有一條連接至相同 net power pad 的供電路徑。

第二個是 **Electrical Performance**，也就是在有限的金屬資源下，建立額外的供電路徑，降低 backside network 上的 voltage loss。

因此，我們先建立一個基本且具有完整 connectivity 的 backside network，再根據電性分析結果進行 metal resource optimization。

## 5.2 Global Planning — Pad-Based Hanan Grid

首先，根據 design 中所有 power pads 的水平與垂直座標，建立 Hanan grid。

接著，在 BM1 與 BM2 上分別建立垂直及水平方向的 power metal，形成整體 backside network 的 backbone。

其中：

- BM1 用於垂直方向的連接。
- BM2 用於水平方向的連接。

透過這個 backbone，可以建立基本的 pad connectivity，同時將整個 design 劃分成數個 routing regions。

## 5.3 Band-Based Routing Structure

接著，根據 BPR 的位置，每四條相鄰 rails 建立一個 routing band。

由於相鄰 rails 之間的距離為一個 row height，因此每個 band 的第一條 rail 到第四條 rail 之間的距離為三個 row heights。

對於位於 band 內的每個 nTSV，我們會建立一條具有 full-band height 的 BM1 corridor。

這些 BM1 corridors 作為 nTSVs 與水平 BM2 metal 之間的 access segments。

透過這個方式，可以增加後續建立 nTSV-to-pad connections 時的 routing flexibility。

## 5.4 BM2 Track Assignment

由於 BM2 metal 必須與 routing tracks 對齊，因此接下來需要決定每條選定的 BM2 track 應該配置為 VDD 還是 VSS。

在進行 track assignment 時，首先需要確保每個 nTSV corridor 至少能夠連接到一條相同 net 的 BM2 sub-trunk，再透過 backbone 連接至 power pad。

同時，也需要考慮 VDD 與 VSS 之間的金屬資源競爭，以及不同 track assignments 所造成的電性差異。

透過這個步驟，我們可以建立具有完整 connectivity 的 initial backside network。

## 5.5 BM1 Corridor Extension

在完成基本的 connectivity 後，接下來希望透過新增供電路徑來降低 backside network 上的 voltage loss。

首先觀察目前每個 nTSV 所連接的供電路徑。

如果一個 nTSV 只有單一供電路徑，該路徑上的 metal segments 可能承載較大的電流。

因此，我們可以將 BM1 corridor 進一步延伸，使其連接至其他相同 net 的 BM2 sub-trunks，建立額外的 nTSV-to-pad paths。

透過增加供電路徑，可以讓電流分散到不同的 metal segments，進而降低供電網路的等效電阻。

不過，在有限的金屬資源下，我們並不希望只是無差別地增加 metal。

因此，接下來需要根據電性分析結果，決定哪些 metal candidates 值得被加入網路中。

## 5.6 IR-Guided Metal Extension and Fill

在這個階段，我們固定原本的 nTSV access straps 與 pad straps，再針對 BM1 與 BM2 上剩餘的 routing gaps 產生可使用的 metal candidates。

對於每個 candidate，主要有三種可能的決策：

- 不使用該位置。
- 配置為 VDD metal。
- 配置為 VSS metal。

首先，根據可用的 metal resource budget，建立 interleaved initial routing。

在初始配置中，我們盡可能將 metal 分散於各個 gaps，並交錯配置 VDD 與 VSS nets，建立一個具有適當金屬資源分布的初始解。

接著，再透過 electrical guidance 最佳化 metal 的位置與 net assignment。

## 5.7 EIVD Optimization Objective

在 PG routing 階段，我們不只希望降低 worst-case EIVD，也希望改善其他電性表現較差的 instances。

因此，我們同時考慮：

- Worst-case EIVD。
- Top-100 mean EIVD。
- Top-1% mean EIVD。

為了避免不同 metrics 的數值大小影響 objective function，我們以 initial routing 的各項 metrics 進行 normalization：

$$
J=\frac{W}{W_0}+\frac{T_{100}}{T_{100,0}}+\frac{T_{1\%}}{T_{1\%,0}}
$$

其中，worst-case EIVD 同樣使用 smooth maximum function 進行近似。

透過這個 objective function，我們希望新增的 metal resources 能夠優先改善 critical instances，而不是單純降低所有 instances 的平均 voltage loss。

## 5.8 Adjoint-Based Metal Candidate Scoring

在 nTSV assignment 階段，我們使用 adjoint method 評估移動 nTSV 對電路的影響。

在 PG routing 階段，我們延續相同的概念，只是最佳化的對象從 nTSV location 改成新增的 conductive paths。

假設我們希望在 nodes $a$ 與 $b$ 之間新增一條 conductance 為 $g$ 的 metal connection。

定義：

$$
\mathbf b=\mathbf e_a-\mathbf e_b
$$

那麼新增這條 connection 對 conductance matrix 的影響為：

$$
\Delta\mathbf G=g\mathbf b\mathbf b^T
$$

根據 first-order circuit response：

$$
\Delta\mathbf v\approx-\mathbf G^{-1}\Delta\mathbf G\mathbf v
$$

以及 adjoint parameter：

$$
\mathbf G^T\boldsymbol\lambda=\frac{\partial J}{\partial\mathbf v}
$$

可以得到新增該 conductive connection 對 objective function 的近似影響：

$$
\boxed{\Delta J\approx-g(v_a-v_b)(\lambda_a-\lambda_b)}
$$

因此，我們可以利用這個公式快速評估每個 metal candidate 的預估電性改善量。

對於一條完整的 metal candidate，我們將其分成數個相鄰同 net 交點之間的 segments，分別計算其 score，再將所有 segments 的 score 加總。

這樣就可以分別評估每個 candidate 配置為 VDD 或 VSS 時，對整體 EIVD objective 的影響。

## 5.9 Dynamic Programming and Resource Allocation

在取得所有 metal candidates 的 score 後，接下來需要決定哪些 candidates 應該被選擇。

由於相鄰 candidates 可能受到 spacing constraints 的限制，而且 VDD 與 VSS 之間存在 routing resource competition，因此不能單純按照 score 由大到小依序加入。

我們針對每個 routing gap 建立 dynamic programming formulation。

對於每個 candidate，依序考慮 skip、VDD 與 VSS 三種決策。

在 DP 的狀態中，記錄前一條被選擇的 metal 位置、net type，以及連續相同 net 的 metal 數量，並透過這些資訊檢查相鄰候選之間的幾何限制。

另外，由於每個 gap 是獨立進行最佳化的，因此還需要透過 layer-wide resource coordination 控制整層的 metal usage，以及 VDD 與 VSS 之間的資源分配。

透過調整不同的 resource prices，讓各個 routing gaps 在追求電性改善的同時，也能共同考慮整體金屬資源限制。

## 5.10 Electrical Validation and Iterative Optimization

由於前面的 metal candidate score 是透過 first-order approximation 得到的，因此當多條 metal 同時被修改時，實際電性改善可能與預測結果有所不同。

因此，在取得新的 routing configuration 後，我們會先檢查其 geometrical constraints 與 metal resource constraints，再重新求解完整的 resistive circuit。

如果新的 routing configuration 能夠降低 objective function，就接受這次更新。

否則，透過 backtracking 減少同時更新的 routing gaps 數量，再重新進行電性驗證。

整個最佳化過程會依序對 BM2 與 BM1 進行多次 optimization passes，直到 objective function 的改善幅度低於 convergence threshold。

最後便可得到具有完整 PG connectivity、符合 routing constraints，且經過電性最佳化的 backside PDN。

---

# 6. Experimental Results

## 6.1 Experimental Setup

接下來介紹本研究的實驗設定與結果。

我們提出的 framework 使用 C++ 實作，其中 mixed-integer optimization formulation 使用 Gurobi Optimizer 進行求解。

在 physical design 的部分，我們使用 Cadence Innovus 進行 placement and routing，以及最終設計結果的 connectivity 與 DRC verification。

接著，使用 Cadence Quantus（QRC）進行 parasitic extraction，並使用 Cadence Voltus 進行 static rail analysis，取得最終的 EIVD 與 IVD results。

BSPDN 的 emulation parameters 與 benchmark designs 採用 reference [8] 的設定，並將 nTSV minimum spacing 設定為 2.5 倍的 standard-cell row height。

實驗使用四個不同規模的 benchmark designs：

- AES
- RISC-V
- DES
- JPEG

## 6.2 Comparison with Previous Works

在實驗比較中，我們選擇兩個 state-of-the-art research works，也就是 reference [7] 與 reference [8]，作為比較對象。

我們主要比較以下幾個指標：

- Worst-case EIVD
- Top-100 mean EIVD
- Top-1% mean EIVD
- Maximum IVD
- Runtime
- Metal resource usage

其中，reference [7] 的重新實作版本，在最大的 JPEG design 上無法於 120 小時內取得可行解，因此該 design 沒有對應的比較結果。

## 6.3 EIVD and Runtime Comparison

首先觀察 worst-case EIVD 的比較結果。

從四個 benchmark designs 可以看到，與 reference [8] 相比，我們提出的方法在所有 designs 的 worst-case EIVD 上都有改善。

在 Top-100 mean 與 Top-1% mean EIVD 的部分，大部分 designs 也具有較佳的電性表現，但 DES design 出現了不同的趨勢。

這表示 worst-case EIVD 的改善，不一定代表所有 upper-tail EIVD metrics 都會同步改善。

接著觀察 Maximum IVD 與 runtime 的比較。

我們提出的方法相較於 reference [7]，具有較低的 execution time。雖然相較於 reference [8]，部分 designs 需要較長的執行時間，但也取得了較佳的 worst-case EIVD。

## 6.4 Metal Resource Comparison

接著觀察不同方法所使用的 nTSV 與金屬資源。

從實驗結果可以看到，在相同或相近的 nTSV 數量下，我們提出的方法可以使用較少的 backside metal resources，並取得較佳的 worst-case EIVD。

這個結果顯示，除了增加 nTSV 數量與 metal resources 之外，如何根據 power demand 與 voltage distribution，決定 nTSV 和 metal 的位置，也是影響整體 power integrity 的重要因素。

## 6.5 EIVD Distribution

為了進一步了解不同方法對整體 instance population 的影響，我們也比較了四個 benchmark designs 的 EIVD distributions。

透過這些 distributions，可以觀察不同方法對 critical instances 的改善情況，以及整體電壓損失分布的變化。

相較於只觀察 worst-case EIVD，這些 distributions 可以幫助我們了解演算法的改善是否集中於少數 instances，或者同時改善了較大範圍的 critical instances。

## 6.6 Ablation Study

最後，我們透過 ablation study 分析 nTSV assignment 中不同演算法的影響。

其中：

| Variant | Configuration |
|---|---|
| A | 完整的 proposed method |
| B | 移除 load-aware initialization |
| C | 移除 per-rail count estimation 與相應初始化 |
| D | 移除 intra-rail optimization |

透過比較不同 configurations 的 EIVD，可以觀察 load-aware initialization、nTSV count allocation，以及 adjoint-guided intra-rail optimization 對最終電性表現的影響。

實驗結果支持這些步驟對 worst-case EIVD 改善的貢獻。

最後展示完成 BSPDN synthesis 後的 3D layout，說明 BPR、nTSVs、BM1 與 BM2 之間的實際連接關係。

---

# 7. Conclusion

在本研究中，我們提出一個 adjoint-guided two-stage backside PDN synthesis framework，將 nTSV assignment 與 backside PG routing 分開進行最佳化。

在第一個階段，我們根據 power demand 決定 nTSV 數量及初始位置，透過 adjoint-based location sensitivity 最佳化 nTSV placement，並利用 legalization 與 refinement，取得符合 spacing constraints 的 nTSV distribution。

在第二個階段，我們根據 nTSV placement 建立具有完整 connectivity 的 backside power network，再透過 electrical guidance 最佳化金屬資源的分配。

實驗結果顯示，相較於現有的方法，我們提出的 framework 可以在相同或相近的 nTSV 數量，以及較少的金屬資源下，取得較佳的 worst-case EIVD。

因此，透過適當的 nTSV placement 與 backside metal resource allocation，可以有效改善 BSPDN 的 power integrity。

---

# 附錄：講稿中的技術修正提醒

- **Electrical count estimation：** $V_{\mathrm{est}}$ 是基於均勻負載假設的 heuristic estimation，不是具有數學保證的 nTSV count lower bound。
- **Location sensitivity：** 若 $\boldsymbol\gamma_r$ 定義為 objective gradient，則 unconstrained optimal displacement 應為 $-\eta\boldsymbol\gamma_r$。
- **Step 0 的合法性：** 此時僅確保 intra-rail spacing，inter-rail spacing 需要在 Step 2 解決。
- **Legalization：** 幾何合法性優先於電性改善，不一定每次移動都能降低 EIVD。
- **PG routing：** 將基本 network connectivity 與後續 IR-guided metal optimization 分開介紹，讓聽眾更容易理解其設計動機。
