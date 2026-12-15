# 45-minute Project Presentation: Full English Script

**Adjoint-Guided Two-Stage Backside PDN Synthesis with Spacing-Aware TSV Placement**

This script is intended for a research sharing session among fellow students. It keeps the English technical terms, the mathematical derivations, and the design motivation of the algorithm, and explains how each step connects to the next in natural spoken language.

| Section | Estimated time |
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

As semiconductor process technology advances, we can fit more instances into the same chip area, so the power density of the chip also increases.

This trend brings two main Physical Design problems.

The first is **Power Integrity**. As current demand grows, the current flowing through a Power Delivery Network (PDN) with finite resistance produces a larger IR drop, which affects the actual operating voltage of the instances.

The second is **Routing Congestion**. In the conventional Frontside PDN architecture, the power, ground, and signal nets must share the metal routing resources on the front side of the chip. To improve power integrity, we may need to use more metal resources to build the PDN, but this also compresses the space for signal routing, increasing routing congestion and making it harder to satisfy the DRC rules.

## 1.2 Backside Power Delivery Network

To address these problems, the Backside Power Delivery Network (BSPDN) has been proposed in recent years. It moves the power delivery network from the front side of the chip to the back side of the silicon substrate.

By separating power routing from signal routing, we free up front-side metal routing resources and at the same time improve the power delivery paths.

Taking the backside technology proposed by imec as an example, instances obtain power through Buried Power Rails (BPRs), and the BPRs connect to the backside metal network through nanoscale Through-Silicon Vias (nTSVs).

However, this architecture also introduces new design challenges.

Because of the process and geometric constraints of nTSVs, the nTSVs must maintain a certain spacing from one another. In addition, the BPRs and the nTSVs themselves have relatively high resistance, so the number and distribution of nTSVs directly affect the IR drop of the instances.

## 1.3 Previous Work and Research Gap

Previous work completes BSPDN synthesis either with a predefined backside network, or by considering the backside metal straps and the nTSV assignment together.

However, when the positions of the nTSVs are constrained by a predefined routing topology, it may not be possible to place the nTSVs where their electrical performance is better.

Therefore, the question we want to explore is:

**Can we first determine the number and positions of the nTSVs based on the instance power demand and the electrical behavior of the circuit, and then build the backside power network based on these nTSVs?**

Based on this idea, we propose a two-stage BSPDN synthesis framework that optimizes nTSV assignment and backside PG routing in two separate stages.

---

# 2. Preliminaries

## 2.1 nTSV Spacing Constraints

Before introducing the algorithm, we first need to understand the geometric constraints of the nTSVs.

Because the nTSV spacing is usually larger than the standard-cell row height, when we place one nTSV we must consider not only the other nTSVs on the same BPR, but also the nTSVs on neighboring BPRs.

In this work, we set the minimum center-to-center spacing of the nTSVs to 2.5 times the row height.

Suppose the BPRs on which two nTSVs sit are $k$ row heights apart. Then, by geometry, the minimum horizontal distance that the two nTSVs must maintain is

$$
d_k=\sqrt{\max(0,S_{\mathrm{TSV}}^2-(kH)^2)}
$$

where $H$ is the standard-cell row height and $S_{\mathrm{TSV}}$ is the minimum nTSV spacing.

Therefore, the nTSV assignment cannot determine the nTSV position on each rail in isolation. It must account for the spacing interaction between adjacent rails. This is why the subsequent algorithm needs global legalization.

## 2.2 Power Integrity and Effective Instance Voltage Drop

Next, I introduce the electrical evaluation metric used in this work.

In a conventional IR drop analysis, we would observe the voltage drop at the VDD pin and the voltage rise at the VSS pin separately.

However, for an instance, what actually affects its circuit operation is the effective voltage difference between VDD and VSS.

Therefore, we define the effective voltage of an instance as

$$
V_i^{\mathrm{eff}}=V_i^{\mathrm{DD}}-V_i^{\mathrm{SS}}
$$

The Effective Instance Voltage Drop (EIVD) is then defined as the difference between the nominal supply voltage and the actual effective voltage:

$$
E_i=(V_{\mathrm{DD}}-V_{\mathrm{SS}})-V_i^{\mathrm{eff}}
$$

Expanding this gives

$$
E_i=(V_{\mathrm{DD}}-V_i^{\mathrm{DD}})+(V_i^{\mathrm{SS}}-V_{\mathrm{SS}})
$$

that is, the supply-pin voltage drop plus the ground-pin voltage rise.

For example, if the nominal supply voltage is 0.8 V, and an instance has a VDD pin voltage of 0.76 V and a VSS pin voltage of 0.02 V, then the instance's actual effective voltage is only 0.74 V, so its EIVD is 60 mV.

This is why we consider the power network and the ground network together in the later steps, rather than optimizing them separately.

## 2.3 Circuit Analysis and Matrix Representation

To obtain electrical feedback during optimization, we first need to understand how to convert a resistive circuit into a matrix form.

For any node in a resistive network, Kirchhoff's Current Law (KCL) gives a current-balance equation for that node.

Combining the equations of all nodes gives

$$
\mathbf G\mathbf v=\mathbf i
$$

where

- $\mathbf G$ is the conductance matrix,
- $\mathbf v$ is the node voltage vector (or the voltage-loss vector, depending on the model definition),
- $\mathbf i$ is the corresponding current vector.

Once the conductance matrix and the current vector are known, we can obtain the voltage at each node by solving this linear system.

### Circuit Solving Methods

The most intuitive approach is to compute the inverse directly:

$$
\mathbf v=\mathbf G^{-1}\mathbf i
$$

However, when the circuit becomes large, computing the inverse directly incurs high time and memory costs.

Another approach is LU factorization, which decomposes the matrix into a lower triangular matrix and an upper triangular matrix:

$$
\mathbf G=\mathbf L\mathbf U
$$

We then solve by forward substitution and backward substitution.

In addition, when the conductance matrix satisfies suitable conditions, iterative solvers such as Conjugate Gradient (CG) can also be used.

All of these methods aim to obtain the same circuit solution; they differ in computational complexity, memory usage, and the matrix structures they suit.

## 2.4 Voltage Response and Sensitivity

Next, I introduce an important concept that the subsequent method relies on.

Suppose we already know the node voltages of the original circuit, and we want to add a voltage source at some node. Can we use the existing circuit information to estimate how the added source affects the voltages at the other nodes, without rebuilding the entire circuit?

First, we inject a unit test current at the target node and solve

$$
\mathbf G\mathbf z=\mathbf e_j
$$

where $\mathbf e_j$ denotes a unit current injected at the $j$-th node.

The resulting $\mathbf z$ gives the voltage response of all nodes to a unit current injected at that node.

Specifically,

$$
R_{\mathrm{th},j}=z_j
$$

is the Thevenin equivalent resistance seen from that node, and $z_i$ is the transfer impedance from a current injected at node $j$ to node $i$.

Now suppose we connect a voltage source $V_a$ to node $j$ through a resistor $R_a$. The current supplied by this new source is

$$
I_a=\frac{V_a-V_j}{R_a+R_{\mathrm{th},j}}
$$

and therefore the change in voltage at any other node $i$ is

$$
\Delta V_i=z_i I_a
$$

This idea shows that we can use the voltage response of the original circuit to analyze the effect of a change in the circuit structure on the other nodes.

Later, we will further use sensitivity analysis and the adjoint method to guide the optimization of nTSV placement and metal resource allocation.

## 2.5 Problem Formulation

With the geometric and electrical conditions above in place, we can now define the problem this work solves.

Given a design with a completed placement, the power demand of the instances, the BPR geometry, and the power pad locations, we want to determine:

- the number of nTSVs on each rail;
- the position of each nTSV;
- the connection and resource allocation of the backside metal.

At the same time, the design must satisfy the nTSV spacing constraints, PG connectivity, and backside routing DRC.

The main optimization objective is to reduce the instance-level EIVD, especially the worst-case EIVD.

In other words, we want to build a legal BSPDN with good power integrity under limited nTSV and metal resources.

---

# 3. Methodology — Circuit Modeling

## 3.1 Motivation of Circuit Modeling

In the Preliminaries, we introduced how to convert a circuit into matrix form and solve for the node voltages numerically.

What we introduce next is how, in our proposed method, we build a circuit model suitable for the optimization algorithm.

To reduce the IR drop along the entire power delivery path, we want to use the instance power demand and the IR drop distribution as guidance for deciding how to allocate the power delivery resources.

Therefore, we divide BSPDN synthesis into two main optimization stages:

1. nTSV Assignment
2. Backside PG Routing

However, during nTSV assignment the backside routing network has not yet been built, so we cannot directly obtain the complete 3D resistive network.

If every change in nTSV position required predicting the complete backside network topology and re-solving the entire 3D circuit, the computational cost would be enormous.

Therefore, we use circuit partitioning and equivalent circuit modeling to reduce the complexity of the circuit solution while preserving the important electrical characteristics.

## 3.2 Layer-wise Circuit Partitioning

First, based on the architecture of the BSPDN, we divide the circuit into three parts:

- BPR network
- nTSV connections
- Backside routing network

The nTSV is the bridge between the BPR and the backside network, and it must be placed on a BPR.

Because the BPRs and nTSVs have relatively high resistance, their voltage losses account for a significant share of the total power delivery path.

Therefore, the number and distribution of nTSVs directly affect the power delivery distance along the BPR, the current distribution, and the current carried by each nTSV itself.

Based on this property, in the nTSV assignment stage we focus first on the electrical optimization of the BPRs and nTSVs, and then optimize the backside routing network in the second stage.

## 3.3 From 3D BSPDN to 1D Circuit

To accelerate circuit solving during nTSV assignment, we simplify the original 3D circuit into a 1D resistive circuit for each BPR.

First, we treat each instance as a current source with a fixed current demand. This current demand can be obtained from the instance power and the nominal supply voltage:

$$
I_i=\frac{P_i}{V_{\mathrm{DD}}-V_{\mathrm{SS}}}
$$

Next, we compute the resistance of each BPR segment from the distance between adjacent nodes:

$$
R_{p,p+1}=r_{\mathrm{BPR}}(\xi_{p+1}-\xi_p)
$$

Each nTSV can be viewed as a supply branch consisting of an ideal voltage source in series with an equivalent resistance.

In this simplified model, we first use the nTSV resistance to represent the main resistance of the supply branch; if a suitable estimate of the backside network resistance is available, it can also be included in the equivalent impedance.

With this modeling approach, each BPR forms an independent one-dimensional circuit, with a corresponding conductance matrix.

Since the circuit only contains BPR connections between adjacent nodes and nTSV supply branches, its conductance matrix has a tridiagonal structure, so the circuit can be analyzed with a linear-time solver.

In this way, we can quickly obtain the voltage distribution of each rail and provide electrical feedback in real time during the subsequent nTSV position optimization.

---

# 4. Stage I — nTSV Assignment

## 4.1 Overview

We now formally enter the first stage of the two-stage BSPDN synthesis, namely nTSV assignment.

The core idea of this stage is: **how to build an initial solution from a design with no nTSVs, and then gradually improve the electrical performance and geometric legality of that solution.**

Because of the nTSV spacing constraints, if too few nTSVs are placed on a rail, the power delivery path may become too long and the electrical performance will be poor.

Conversely, if too many nTSVs are placed, the voltage loss may be reduced, but the room for subsequent nTSV movement and legalization is compressed, and the overall placement may even become difficult to make satisfy the spacing constraints.

Therefore, we divide nTSV assignment into three steps:

| Step | Main purpose |
|---|---|
| Step 0 — Initialization | Determine the nTSV count and initial positions |
| Step 1 — Intra-Rail Optimization | Optimize the nTSV positions on each rail |
| Step 2 — Legalization and Refinement | Resolve spacing violations and improve the instance EIVD |

## 4.2 Step 0 — nTSV Count Estimation and Initialization

### 4.2.1 Electrical Count Estimation

First, we want to determine an appropriate number of nTSVs for each rail, based on its current demand and power distribution.

Here we use two different estimations, which establish a range for the nTSV count from electrical and geometric perspectives.

We begin with the electrical estimation.

Suppose a BPR has length $L_r$ and total current demand $I_r$, and $N$ nTSVs are placed on this rail.

To establish a reference circuit, we assume:

- The current density on the BPR is uniform.
- The equivalent resistance of every nTSV supply branch is the same.
- The nTSVs are uniformly distributed along the rail.

Under these assumptions, the region each nTSV is responsible for has the same size, with length

$$
\frac{L_r}{N}
$$

and therefore each nTSV carries the same current,

$$
I_{\mathrm{TSV}}=\frac{I_r}{N}
$$

The voltage loss caused by the nTSV itself is

$$
V_{\mathrm{TSV}}=\frac{I_rR_{\mathrm{TSV}}}{N}
$$

Next, we look at the current distribution on the BPR.

*(With the current waveform diagram.)*

In the figure, the horizontal axis is the position along the BPR, and the vertical axis is the magnitude of the current flowing through the BPR segment.

Each nTSV supplies power in both directions from its center. Under the uniform-load assumption, the current flowing through the BPR decreases linearly with the supply distance.

Right beside an nTSV, the current on each side is

$$
\frac{I_r}{2N}
$$

and it drops to zero when it reaches the boundary of the supply region.

Therefore, the average current over each half-span is

$$
I_{\mathrm{avg}}=\frac{I_r}{4N}
$$

and the resistance of a half-span is

$$
R_{\mathrm{BPR}}=r_{\mathrm{BPR}}\frac{L_r}{2N}
$$

Multiplying the two gives the maximum voltage loss on the BPR:

$$
V_{\mathrm{BPR}}=\frac{I_rr_{\mathrm{BPR}}L_r}{8N^2}
$$

Finally, adding the voltage losses on the nTSV and on the BPR gives

$$
\boxed{V_{\mathrm{est}}(N)=\frac{I_rR_{\mathrm{TSV}}}{N}+\frac{I_rr_{\mathrm{BPR}}L_r}{8N^2}}
$$

From this formula, as the number of nTSVs increases, the voltage loss on the nTSVs decreases with a trend of $1/N$, while the voltage loss on the BPR decreases with a trend of $1/N^2$.

Therefore, we can use this formula to estimate the initial number of nTSVs needed, based on each rail's current demand, rail length, and voltage-drop target.

### 4.2.2 Geometric Count Estimation

Next, I introduce the second estimation: the geometric estimation of the nTSV count.

The electrical estimation above tells us roughly how many nTSVs are needed from an electrical point of view.

However, we also need to consider how many nTSVs each rail can accommodate under the spacing constraints.

First, we find all the adjacent rails that produce nTSV spacing interactions with the target rail.

Next, assume that within each horizontal period $T$, every spacing-interacting rail places one nTSV, forming a staggered periodic placement.

We enumerate the relative ordering of these nTSVs, compute the minimum horizontal distance required by each arrangement, and check the spacing constraints both within a period and between adjacent periods.

Among all legal arrangements, we find the shortest feasible period, $T_{\min}$.

From this period and the rail length, we obtain the geometric upper cap on the nTSV count:

$$
N_{\mathrm{cap},r}=1+\left\lfloor\frac{L_r}{T_{\min}}\right\rfloor
$$

In this way, we avoid placing too many nTSVs during initialization, and we reserve appropriate room for the later position optimization and legalization.

### 4.2.3 Load-Aware Candidate Generation

Once we have the estimated range for the nTSV count, the next step is to determine the initial positions of the nTSVs.

If we simply spread the nTSVs uniformly along the rail, we ignore the actual power distribution of the instances.

So, we use the cumulative power distribution to generate the nTSV candidates.

First, we accumulate the power demand of the instances according to their positions along the BPR.

Then, for the planned number of nTSVs $N$, we divide the cumulative power into $N$ equal intervals and pick one nTSV candidate in each interval.

As a result, regions with high power demand naturally receive denser nTSV candidates, while regions with low power demand receive sparser ones.

However, the candidates obtained so far do not yet take the nTSV spacing constraints into account.

Therefore, we need to adjust these positions so that they satisfy the geometric constraints, while preserving the characteristics of the load-aware placement as much as possible.

### 4.2.4 Intra-Rail Spacing Projection

To obtain an nTSV placement that satisfies the intra-rail spacing constraints, we set up a least-squares optimization problem.

Let the original candidate positions be $x_j^0$ and the adjusted positions be $x_j$.

We want to minimize the displacement between the actual positions and the original candidate positions:

$$
\min_{\mathbf x}\sum_{j=1}^{N}(x_j-x_j^0)^2
$$

subject to

$$
x_{j+1}-x_j\geq d_0
$$

where $d_0$ is the minimum spacing between two nTSVs on the same rail.

Next, we apply the change of variables

$$
y_j=x_j-(j-1)d_0
$$

and the original spacing constraint becomes

$$
y_{j+1}\geq y_j
$$

Therefore, the optimization problem with spacing constraints can be converted into an isotonic regression problem.

We can use the Pool Adjacent Violators Algorithm (PAVA) to find, in $O(N)$ time, the position set that satisfies the intra-rail spacing constraints and has the smallest total displacement from the original candidates.

### 4.2.5 Electrical Evaluation and Count Update

Finally, using the nTSV placement adjusted by PAVA, we build the corresponding 1D circuit model and compute the worst-case voltage loss on the rail.

If the worst-case voltage loss still exceeds the set threshold, and the number of nTSVs has not yet reached the geometric count cap, we increase the number of nTSVs on that rail, and then re-run candidate generation, spacing projection, and electrical evaluation.

Through this iterative process, we determine, based on the actual power distribution, an appropriate number of nTSVs for each rail and initial positions that satisfy the intra-rail spacing constraints.

After this step, we have built an initial placement that takes electrical considerations into account, starting from a design that had no nTSVs at all.

## 4.3 Step 1 — Adjoint-Guided Intra-Rail Optimization

### 4.3.1 Optimization Objective

In Step 0, we determined the nTSV count and initial positions of each rail.

Next, with the nTSV count fixed, we want to further adjust the position of each nTSV in order to lower the worst-case voltage loss on the rail.

The most direct objective function would be

$$
\max_p v_p
$$

where $v_p$ is the voltage loss at node $p$.

However, the max function may be non-differentiable at the points where the maximum switches between nodes, which is unfavorable for gradient-based optimization.

To obtain a smooth and differentiable objective function, we use the Log-Sum-Exp (LSE) to approximate the original worst-case voltage loss:

$$
J_r(\mathbf v)=\frac{1}{\beta}\log\left(\sum_p\exp(\beta v_p)\right)
$$

where $\beta$ controls how closely the LSE function approximates the max function.

In this way, not only the worst node but also other nodes with high voltage loss contribute to the objective function.

### 4.3.2 Objective Gradient

Next, we want to determine, based on the current circuit state, which direction each nTSV should move and how far.

We first define

$$
\mathbf q_r=\frac{\partial J_r}{\partial\mathbf v_r}
$$

For each node, the gradient is

$$
q_p=\frac{\exp(\beta v_p)}{\sum_k\exp(\beta v_k)}
$$

This value represents how strongly the voltage loss at each instance node affects the objective function.

From the formula, a node with a larger voltage loss has a larger gradient weight, so the subsequent optimization pays more attention to these poorly performing locations.

### 4.3.3 Derivation of Location Sensitivity

We now know how much each node voltage affects the objective function.

However, the variable we actually want to optimize is not the node voltage but the nTSV position.

So next we need to derive the relationship between the nTSV locations and the objective function.

First, for a single rail, the circuit equation can be written as

$$
\mathbf G_r(\mathbf x_r)\mathbf v_r=\mathbf i_r
$$

where $\mathbf x_r$ denotes the positions of all nTSVs on the rail.

When an nTSV position changes, the lengths of the adjacent BPR segments change, which in turn changes the conductance matrix.

Under fixed current demand and circuit topology, differentiating with respect to the position $x_{r,j}$ of the $j$-th nTSV gives

$$
\frac{\partial\mathbf G_r}{\partial x_{r,j}}\mathbf v_r+
\mathbf G_r\frac{\partial\mathbf v_r}{\partial x_{r,j}}=0
$$

Rearranging,

$$
\frac{\partial\mathbf v_r}{\partial x_{r,j}}=
-\mathbf G_r^{-1}\frac{\partial\mathbf G_r}{\partial x_{r,j}}\mathbf v_r
$$

Then, by the chain rule, the sensitivity of the objective function with respect to the nTSV position is

$$
\begin{aligned}
\gamma_{r,j}
&=\frac{\partial J_r}{\partial x_{r,j}}\\
&=\mathbf q_r^T\frac{\partial\mathbf v_r}{\partial x_{r,j}}
\end{aligned}
$$

Substituting the circuit result above,

$$
\gamma_{r,j}=-\mathbf q_r^T\mathbf G_r^{-1}
\frac{\partial\mathbf G_r}{\partial x_{r,j}}\mathbf v_r
$$

If we use this formula directly and solve for the voltage sensitivity of each nTSV separately, the computational cost is high.

Therefore, we introduce an adjoint parameter defined by

$$
\mathbf G_r^T\boldsymbol\lambda_r=\mathbf q_r
$$

From this adjoint equation,

$$
\boldsymbol\lambda_r^T=\mathbf q_r^T\mathbf G_r^{-1}
$$

Finally, substituting this back into the original formula gives

$$
\boxed{\gamma_{r,j}=-\boldsymbol\lambda_r^T
\frac{\partial\mathbf G_r}{\partial x_{r,j}}\mathbf v_r}
$$

This is the location sensitivity we use to decide the moving direction of each nTSV.

With one forward solve and one adjoint solve, we can compute the location sensitivities of all nTSVs on the same rail, without re-solving the circuit separately for each nTSV.

Moreover, since moving one nTSV mainly affects its adjacent BPR segments, $\partial\mathbf G_r/\partial x_{r,j}$ involves only local conductance entries.

### 4.3.4 Sensitivity-Guided Displacement

Once we have the sensitivity of each nTSV, the next step is to decide the actual nTSV displacements.

First, we write the displacements of all nTSVs as

$$
\mathbf p_r=[p_{r,1},p_{r,2},\ldots,p_{r,N}]^T
$$

Using the sensitivities, we can approximate the change in the objective function to first order:

$$
\Delta J_r\approx\boldsymbol\gamma_r^T\mathbf p_r
$$

However, if we only consider this linear term, the algorithm may tend to produce excessively large displacements.

Therefore, we add a quadratic displacement penalty, which gives the objective in Equation (13):

$$
\min_{\mathbf p_r}\boldsymbol\gamma_r^T\mathbf p_r+
\frac{1}{2\eta}\|\mathbf p_r\|_2^2
$$

The first term represents the predicted electrical improvement, and the second term controls how far the nTSVs move.

Because this is a convex quadratic objective, if we temporarily ignore the constraints, its optimum is where the first derivative vanishes:

$$
\nabla_{\mathbf p_r}J=\boldsymbol\gamma_r+\frac{\mathbf p_r}{\eta}=0
$$

so

$$
\boxed{\mathbf p_r^*=-\eta\boldsymbol\gamma_r}
$$

Two properties follow from this expression.

First, the nTSVs tend to move in the direction in which the objective function decreases.

Second, an nTSV with a larger sensitivity magnitude has a larger preferred displacement.

In other words, within a limited movement space, the algorithm prioritizes the nTSVs that can bring a larger electrical improvement.

### 4.3.5 Displacement Constraints

However, the nTSVs cannot move freely.

Therefore, when solving for the displacement, the following constraints must be satisfied simultaneously:

| Constraint | Purpose |
|---|---|
| Core bounds | Ensure the nTSV does not move outside the core |
| Same-rail spacing | Maintain the nTSV spacing on the same rail |
| Topology intervals | Prevent a single move from exceeding the circuit topology in use |
| Movement limit | Limit the maximum movement per iteration |

Among these, the topology interval is the aspect that requires special attention in this method.

### 4.3.6 Topology-Aware Sensitivity

In the derivation of the location sensitivity above, we assumed that the circuit topology stays the same when an nTSV moves, and only the BPR segment resistances change.

However, when an nTSV moves across an instance connection, the node relationships in the circuit change.

In particular, when an nTSV is at the same position as an instance connection, moving it to the left and moving it to the right produce different circuit topologies.

Therefore, the sensitivities in the two directions may also differ.

*(With the three diagrams: original topology, left topology, and right topology.)*

For this special case, we evaluate the one-sided sensitivities on the left and on the right separately, and then decide the appropriate moving direction based on the electrical behavior in both directions and the feasible movement range.

Accordingly, we add topology interval constraints to the displacement optimization, so that the electrical change predicted by the sensitivity remains consistent with the circuit topology actually in use.

### 4.3.7 Backtracking and Electrical Validation

The displacement obtained from the sensitivity is mainly a prediction based on a first-order approximation.

Therefore, the adjusted nTSV placement is not guaranteed to actually improve the voltage loss.

To avoid accepting poor moves, we use a backtracking mechanism for electrical validation.

First, we update the nTSV locations according to the computed displacement:

$$
\mathbf x_r^{\mathrm{trial}}=\mathbf x_r+\alpha\mathbf p_r
$$

where $\alpha$ is the step size.

Next, we build the circuit with the new nTSV locations and re-solve the actual voltage distribution.

If the new result satisfies the electrical acceptance conditions, we accept this move.

If the expected improvement is not achieved, we shrink the step size:

$$
\alpha\leftarrow\rho\alpha,\qquad 0<\rho<1
$$

and perform the circuit calculation again.

In this way, we avoid degrading the electrical performance because of sensitivity approximation error or an excessively large displacement.

### 4.3.8 Algorithm 1 — Overall Intra-Rail Optimization

Finally, we use Algorithm 1 to bring together all the steps introduced above.

In each iteration, we first perform a forward solve to obtain the current rail voltage distribution.

Next, we compute the objective gradient and perform the adjoint solve to obtain the adjoint parameters.

From this information, we can compute the location sensitivities of all nTSVs.

At the same time, we check for special cases in which an nTSV overlaps an instance connection, and handle the corresponding topology-dependent sensitivity.

Then, based on the sensitivities and the displacement constraints, we determine the moving direction and the displacement of each nTSV.

Finally, we validate the move on the actual circuit through backtracking, and update the nTSV placement and the circuit model.

This process continues until the convergence condition or the iteration limit is reached.

After Step 1 is complete, each rail has a fixed number of nTSVs and an electrically optimized position distribution.

## 4.4 Step 2 — Global Legalization and Refinement

After Step 1, each rail has been independently optimized in position.

However, because the previous algorithm mainly considered the intra-rail spacing, nTSVs on different rails may still have spacing violations.

Therefore, the purpose of Step 2 is to resolve the remaining same-rail and inter-rail spacing violations, and to further improve the instance-level EIVD.

We divide this step into two parts:

- Global Legalization
- EIVD-Guided Refinement

### 4.4.1 Critical Region and Conflict Prioritization

First, based on the nTSV placement obtained from Step 1, we compute the voltage distributions of the VDD rails and the VSS rails separately.

Next, we rebuild the EIVD of each instance, and identify the critical instances with poor electrical performance and the critical regions in which they lie.

At the same time, we check the spacing constraints among all current nTSVs and build a conflict pair list.

During legalization, we give priority to the conflict pairs associated with critical instances or critical regions.

The reason is that legalization inevitably changes the nTSV positions, so we want to handle first the regions that matter more for overall power integrity.

### 4.4.2 Split-and-Ripple Movement

To resolve an nTSV conflict pair, we first generate a primary split movement for the two nTSVs, pushing them apart in opposite directions.

However, when these two nTSVs move, they may create new spacing violations with neighboring nTSVs.

Therefore, according to the direction of the primary split, we further push the affected neighboring nTSVs outward.

This chain of moves induced by the primary movement is called a ripple movement.

*(With the three-stage diagram: before, primary split, and ripple movement.)*

Accordingly, one complete legalization trial consists of:

- the primary split of the original conflict pair;
- all the ripple movements induced by the primary split.

### 4.4.3 Trial Evaluation and Selection

For the same conflict pair, we can generate different split-and-ripple trials.

However, the electrical impact of these trials may differ.

Therefore, we use the location sensitivities obtained earlier to evaluate the predicted objective change of each trial, according to Equation (16).

Conceptually, this can be written as

$$
\Delta J_{\Omega}\approx\sum_{j\in\mathcal M}\gamma_{\Omega,j}\Delta x_j
$$

where $\mathcal M$ contains all the nTSVs affected by the primary split and the ripple movements in one trial.

In this way, we can quickly rank the different trials, and then perform a full circuit evaluation on the candidates with better predicted results.

Finally, among the candidate solutions that satisfy the geometric conditions and reduce the spacing conflicts, we select an appropriate trial according to the electrical evaluation rules and update the nTSV placement.

We then re-check the conflict pairs and repeat this process, until all spacing violations are resolved or the algorithm can no longer find an acceptable legalization trial.

Note that the first-priority goal of the legalization stage is to obtain a legal nTSV placement, so some necessary moves may cause a temporary electrical degradation.

### 4.4.4 EIVD-Guided Refinement

Once all the nTSVs satisfy the spacing constraints, we proceed with refinement.

This stage is no longer mainly about resolving spacing violations; its goal is to further improve the electrical performance of the critical instances.

We mainly observe the following three EIVD metrics:

- Worst-case EIVD
- Top-100 mean EIVD
- Top-1% mean EIVD

In refinement, we again use the location sensitivities to decide the preferred movement direction of an nTSV.

Unlike legalization, the primary movement here selects only one nTSV to move.

If this nTSV's movement affects the spacing of other nTSVs, the positions of the neighboring nTSVs are adjusted through ripple movements, in order to keep the overall placement legal.

Finally, we use actual circuit calculation to evaluate whether this move improves the EIVD of the critical instances.

After Step 2, we obtain an nTSV placement with a fixed count, satisfying the spacing constraints, and electrically optimized.

---

# 5. Stage II — Backside PG Routing

## 5.1 Routing Objectives

After nTSV assignment is complete, we move on to the second stage, backside PG routing.

This stage has two main objectives.

The first is **Connectivity**: ensuring that every nTSV has a power path to a power pad of the same net.

The second is **Electrical Performance**: under limited metal resources, building additional power paths to reduce the voltage loss on the backside network.

Therefore, we first build a basic backside network with complete connectivity, and then optimize the metal resources based on electrical analysis.

## 5.2 Global Planning — Pad-Based Hanan Grid

First, based on the horizontal and vertical coordinates of all power pads in the design, we build a Hanan grid.

Next, we create vertical and horizontal power metal on BM1 and BM2 respectively, forming the backbone of the overall backside network.

Here:

- BM1 is used for vertical connections.
- BM2 is used for horizontal connections.

Through this backbone, we establish basic pad connectivity, and at the same time partition the entire design into several routing regions.

## 5.3 Band-Based Routing Structure

Next, based on the positions of the BPRs, every four adjacent rails form one routing band.

Since adjacent rails are one row height apart, the distance from the first to the fourth rail within a band is three row heights.

For each nTSV inside a band, we create a BM1 corridor spanning the full band height.

These BM1 corridors serve as access segments between the nTSVs and the horizontal BM2 metal.

In this way, we gain more routing flexibility when building the nTSV-to-pad connections later.

## 5.4 BM2 Track Assignment

Because the BM2 metal must align with the routing tracks, we next decide whether each selected BM2 track should be configured as VDD or VSS.

During track assignment, we first ensure that each nTSV corridor can connect to at least one BM2 sub-trunk of the same net, which then connects to a power pad through the backbone.

At the same time, we consider the metal resource competition between VDD and VSS, as well as the electrical differences caused by different track assignments.

Through this step, we establish an initial backside network with complete connectivity.

## 5.5 BM1 Corridor Extension

Once basic connectivity is in place, we next want to reduce the voltage loss on the backside network by adding power paths.

First, we look at the power path currently connected to each nTSV.

If an nTSV has only a single power path, the metal segments on that path may carry a large current.

Therefore, we can extend the BM1 corridor so that it connects to other BM2 sub-trunks of the same net, creating additional nTSV-to-pad paths.

By adding power paths, current can be spread across different metal segments, reducing the equivalent resistance of the power network.

However, under limited metal resources, we do not want to add metal indiscriminately.

Therefore, we need to decide, based on the electrical analysis, which metal candidates are worth adding to the network.

## 5.6 IR-Guided Metal Extension and Fill

At this stage, we keep the original nTSV access straps and pad straps fixed, and generate usable metal candidates for the remaining routing gaps on BM1 and BM2.

For each candidate, there are three possible decisions:

- do not use this position;
- configure it as VDD metal;
- configure it as VSS metal.

First, based on the available metal resource budget, we build an interleaved initial routing.

In the initial configuration, we spread the metal across the gaps as evenly as possible and interleave the VDD and VSS nets, creating an initial solution with a reasonable distribution of metal resources.

Then, we further optimize the positions and net assignment of the metal using electrical guidance.

## 5.7 EIVD Optimization Objective

In the PG routing stage, we want to reduce not only the worst-case EIVD, but also improve the other poorly performing instances.

Therefore, we consider the following at the same time:

- Worst-case EIVD.
- Top-100 mean EIVD.
- Top-1% mean EIVD.

To prevent the numerical scales of the different metrics from dominating the objective function, we normalize each metric by its value in the initial routing:

$$
J=\frac{W}{W_0}+\frac{T_{100}}{T_{100,0}}+\frac{T_{1\%}}{T_{1\%,0}}
$$

Here too, the worst-case EIVD is approximated with a smooth maximum function.

Through this objective function, we want the newly added metal resources to give priority to improving the critical instances, rather than simply lowering the average voltage loss over all instances.

## 5.8 Adjoint-Based Metal Candidate Scoring

In the nTSV assignment stage, we used the adjoint method to evaluate the effect of moving an nTSV on the circuit.

In the PG routing stage, we continue the same idea; the only difference is that the optimization target changes from the nTSV locations to the newly added conductive paths.

Suppose we want to add a metal connection with conductance $g$ between nodes $a$ and $b$.

Define

$$
\mathbf b=\mathbf e_a-\mathbf e_b
$$

Then the effect of adding this connection on the conductance matrix is

$$
\Delta\mathbf G=g\mathbf b\mathbf b^T
$$

From the first-order circuit response,

$$
\Delta\mathbf v\approx-\mathbf G^{-1}\Delta\mathbf G\mathbf v
$$

and with the adjoint parameter

$$
\mathbf G^T\boldsymbol\lambda=\frac{\partial J}{\partial\mathbf v}
$$

we obtain the approximate effect of adding this conductive connection on the objective function:

$$
\boxed{\Delta J\approx-g(v_a-v_b)(\lambda_a-\lambda_b)}
$$

Therefore, we can use this formula to quickly estimate the electrical improvement of each metal candidate.

For a complete metal candidate, we divide it into segments between adjacent intersections of the same net, compute the score of each segment separately, and then sum the scores of all segments.

In this way, we can evaluate separately the effect on the overall EIVD objective when each candidate is configured as VDD or as VSS.

## 5.9 Dynamic Programming and Resource Allocation

After obtaining the scores of all metal candidates, we need to decide which candidates to select.

Because adjacent candidates may be constrained by spacing rules, and because VDD and VSS compete for routing resources, we cannot simply add candidates in descending order of score.

We set up a dynamic programming formulation for each routing gap.

For each candidate, we consider the three decisions in order: skip, VDD, and VSS.

The DP state records the position of the previously selected metal, its net type, and the number of consecutive metals of the same net, and uses this information to check the geometric constraints between adjacent candidates.

In addition, because each gap is optimized independently, we also need layer-wide resource coordination to control the total metal usage of the layer and the allocation between VDD and VSS.

By adjusting the different resource prices, the routing gaps can pursue electrical improvement while jointly respecting the overall metal resource limits.

## 5.10 Electrical Validation and Iterative Optimization

Because the metal candidate scores are obtained through a first-order approximation, when several metals are modified at the same time, the actual electrical improvement may differ from the prediction.

Therefore, after obtaining a new routing configuration, we first check its geometric and metal-resource constraints, and then re-solve the complete resistive circuit.

If the new routing configuration reduces the objective function, we accept this update.

Otherwise, we use backtracking to reduce the number of routing gaps updated at the same time, and then perform the electrical validation again.

The entire optimization proceeds through several optimization passes on BM2 and BM1 in turn, until the improvement of the objective function falls below the convergence threshold.

Finally, we obtain a backside PDN with complete PG connectivity, compliant with the routing constraints, and electrically optimized.

---

# 6. Experimental Results

## 6.1 Experimental Setup

Next, I introduce the experimental setup and results of this work.

The framework we propose is implemented in C++, and the mixed-integer optimization formulation is solved with the Gurobi Optimizer.

For the physical design part, we use Cadence Innovus for placement and routing, as well as for the connectivity and DRC verification of the final design results.

Next, we use Cadence Quantus (QRC) for parasitic extraction, and Cadence Voltus for static rail analysis, to obtain the final EIVD and IVD results.

The BSPDN emulation parameters and benchmark designs follow the settings of reference [8], and the nTSV minimum spacing is set to 2.5 times the standard-cell row height.

The experiments use four benchmark designs of different sizes:

- AES
- RISC-V
- DES
- JPEG

## 6.2 Comparison with Previous Works

In the experimental comparison, we chose two state-of-the-art works, reference [7] and reference [8], as the comparison targets.

We mainly compare the following metrics:

- Worst-case EIVD
- Top-100 mean EIVD
- Top-1% mean EIVD
- Maximum IVD
- Runtime
- Metal resource usage

Among them, our re-implementation of reference [7] could not obtain a feasible solution for the largest design, JPEG, within 120 hours, so there is no corresponding comparison result for that design.

## 6.3 EIVD and Runtime Comparison

First, let us look at the comparison of the worst-case EIVD.

Across the four benchmark designs, compared with reference [8], our proposed method improves the worst-case EIVD on all designs.

For the Top-100 mean and Top-1% mean EIVD, most designs also show better electrical performance, but the DES design follows a different trend.

This means that an improvement in the worst-case EIVD does not necessarily mean that all upper-tail EIVD metrics improve at the same time.

Next, let us look at the comparison of the maximum IVD and the runtime.

Compared with reference [7], our proposed method has a shorter execution time. Although some designs need a longer runtime than reference [8], we also obtain a better worst-case EIVD.

## 6.4 Metal Resource Comparison

Next, we look at the nTSV and metal resources used by the different methods.

The results show that, with the same or a similar number of nTSVs, our proposed method uses fewer backside metal resources and achieves a better worst-case EIVD.

This result shows that, in addition to increasing the number of nTSVs and the metal resources, deciding the positions of the nTSVs and the metal based on the power demand and the voltage distribution is also an important factor for the overall power integrity.

## 6.5 EIVD Distribution

To further understand how the different methods affect the overall instance population, we also compare the EIVD distributions of the four benchmark designs.

Through these distributions, we can observe how the different methods improve the critical instances, and how the overall voltage-loss distribution changes.

Compared with looking only at the worst-case EIVD, these distributions help us determine whether the algorithm's improvement is concentrated on a few instances, or whether it also improves a larger range of critical instances.

## 6.6 Ablation Study

Finally, we use an ablation study to analyze the influence of the different algorithmic components in nTSV assignment.

Here:

| Variant | Configuration |
|---|---|
| A | Full proposed method |
| B | Remove load-aware initialization |
| C | Remove per-rail count estimation and the corresponding initialization |
| D | Remove intra-rail optimization |

By comparing the EIVD of the different configurations, we can observe how load-aware initialization, nTSV count allocation, and adjoint-guided intra-rail optimization affect the final electrical performance.

The experimental results support the contribution of these steps to the improvement of the worst-case EIVD.

Finally, we show the 3D layout after completing the BSPDN synthesis, to explain the actual connections among the BPRs, nTSVs, BM1, and BM2.

---

# 7. Conclusion

In this work, we proposed an adjoint-guided two-stage backside PDN synthesis framework, which optimizes nTSV assignment and backside PG routing separately.

In the first stage, we determine the nTSV count and initial positions based on the power demand, optimize the nTSV placement through adjoint-based location sensitivity, and use legalization and refinement to obtain an nTSV distribution that satisfies the spacing constraints.

In the second stage, we build a backside power network with complete connectivity based on the nTSV placement, and then optimize the allocation of metal resources through electrical guidance.

The experimental results show that, compared with existing methods, our proposed framework achieves a better worst-case EIVD with the same or a similar number of nTSVs and less metal resources.

Therefore, through appropriate nTSV placement and backside metal resource allocation, the power integrity of the BSPDN can be effectively improved.

---

# Appendix: Technical Correction Reminders for the Script

- **Electrical count estimation:** $V_{\mathrm{est}}$ is a heuristic estimate based on the uniform-load assumption, not a mathematically guaranteed lower bound on the nTSV count.
- **Location sensitivity:** If $\boldsymbol\gamma_r$ is defined as the objective gradient, the unconstrained optimal displacement should be $-\eta\boldsymbol\gamma_r$.
- **Legality in Step 0:** At this point only the intra-rail spacing is ensured; the inter-rail spacing must be resolved in Step 2.
- **Legalization:** Geometric legality takes priority over electrical improvement, so not every move necessarily reduces the EIVD.
- **PG routing:** The basic network connectivity is introduced separately from the subsequent IR-guided metal optimization, so that the audience can more easily understand the design motivation.
