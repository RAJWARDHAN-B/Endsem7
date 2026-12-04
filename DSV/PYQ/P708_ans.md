# Machine Learning and Data Science — P708 detailed answers

[Question paper](./P708.pdf) · Paper code [6004]-701 · Course 410501 · 70 marks

The headings paraphrase the questions. Both sides of every OR are answered. The datasets and numerical examples are illustrative.

| Exam choice | Topics |
|---|---|
| [Q1](#q1) or [Q2](#q2) | Unsupervised learning, hierarchical clustering, DBSCAN, K-medians |
| [Q3](#q3) or [Q4](#q4) | Biological neurons, propagation, activations, MLPs and perceptrons |
| [Q5](#q5) or [Q6](#q6) | Convolution dimensions, gradient descent, CNNs, recursive and recurrent networks, LSTM |
| [Q7](#q7) or [Q8](#q8) | Text similarity, stemming, lemmatization, feature engineering, topic modelling |

## Q1

### Q1(a) — Unsupervised learning [6 marks]

**Unsupervised learning** discovers structure in data without a supplied target label for each training example. Given inputs $x_1,\ldots,x_n$, the algorithm fits a pattern or representation, such as a grouping, a low-dimensional projection, or a probability distribution. In supervised learning, training instead uses input–target pairs $(x_i,y_i)$ to learn to predict `y`.

| Task | What the method learns | Example |
|---|---|---|
| Clustering | Groups defined by similarity or density | K-means groups stores with similar sales profiles. |
| Dimensionality reduction | A smaller representation that preserves some criterion | PCA summarizes correlated sensors using principal components. |
| Density estimation | A model of where observations are likely to occur | A Gaussian mixture models multiple modes in transaction values. |
| Anomaly detection | Which observations are unusual under the assumptions used | A density method flags an isolated machine reading. |
| Topic modelling | Recurring word distributions and document mixtures | LDA identifies themes in unlabelled articles. |

**Example workflow:** A retailer has purchase frequency, typical basket value, and recency but no known customer types. Scale the columns, cluster the customer vectors, inspect typical values within each group, and interpret the results. A group with frequent purchases and low basket values might represent regular small trips; this is a hypothesis, not a supplied or guaranteed label.

```text
Unlabelled observations --> choose representation and objective
     --> fit structure --> inspect quality --> interpret / use result
```

Quality can be judged using an internal measure (e.g., silhouette for suitable clusterings), stability across resampling, or usefulness on a downstream task. Different scaling choices, metrics, and objectives can reveal different structures; there is no general guarantee of a single “correct” solution.

### Q1(b) — Divisive clustering with a worked example [6 marks]

**Divisive hierarchical clustering** is **top-down**: start with one cluster, select a group to divide, then repeat. Typical stopping conditions are a specified cluster count, clusters below a diameter threshold, or all singletons. The output is a hierarchy of nested partitions rather than just one partition.

**Example using bisecting K-means:** For points `1, 2, 8, 9, 12`, select the cluster with the greatest within-cluster sum of squared deviations (SSE) and run two-means within it.

| Step | Cluster split | Initial centers for this split | Result and reason |
|---:|---|---|---|
| 1 | `{1,2,8,9,12}` | `1`, `12` | Midpoint `6.5` separates `{1,2}` and `{8,9,12}`. Their means `1.5` and `29/3` preserve the memberships. |
| 2 | `{8,9,12}` | `8`, `12` | This cluster has SSE `26/3`, greater than `0.5` for `{1,2}`. The split gives `{8,9}` and `{12}`, with stable means `8.5` and `12`. |

```text
{1,2,8,9,12}
├── {1,2}
└── {8,9,12}
    ├── {8,9}
    └── {12}
```

Cut after the first split for two clusters or after the second for three. Other divisive algorithms use other rules for selecting or splitting groups. Unlike bottom-up agglomerative clustering, a divisive method decides broad groups early; later splits cannot undo a poor early separation.

### Q1(c) — Using a dendrogram to choose a cluster count [6 marks]

A **dendrogram** visualizes a hierarchical clustering. Leaves stand for individual observations. In an agglomerative tree, each join connects the clusters merged at that step, and its vertical height is the linkage distance or criterion value. Horizontal spacing is for layout; interpret **heights**, not horizontal distances.

```text
Height
  7          +-------------------+
             |                   |
  4 ---------|-------------------|--------- cut
             |                   |
  1       +--+--+             +--+--+
          |     |             |     |
  0       A     B             C     D
```

With one-dimensional points `A=1`, `B=2`, `C=9`, `D=10`, single linkage joins `A–B` and `C–D` at height `1`. The closest cross-group pair is `B–C` at distance `7`, so the groups merge at `7`. A cut at height `4` crosses **two branches** and yields `{A,B}` and `{C,D}`. A cut at `0.5` yields four singletons, and a cut above `7` yields one group.

To select a cut, look for a large vertical gap with no new merges: the gap from `1` to `7` indicates that the two groups are combined only at a much larger distance. Compare plausible cuts using domain knowledge, stability, or a suitable internal validation score. A different distance, feature scale, or linkage rule can change the heights and the suggested number of clusters.

## Q2

### Q2(a) — Types of hierarchical clustering [6 marks]

Hierarchical clustering organizes observations into nested clusters. Its two major forms differ in the direction in which they build the hierarchy.

| Property | Agglomerative (bottom-up) | Divisive (top-down) |
|---|---|---|
| Start | One cluster per observation | One cluster containing all observations |
| Repeated operation | Merge the two closest clusters according to a linkage rule | Choose an existing cluster and split it by a stated criterion |
| End if run to completion | One cluster | Every observation is a singleton |
| Example method | Single-linkage agglomeration | Bisecting K-means |
| Irreversible decision | Early merge | Early split |

**Agglomerative example:** For `1,2,9,11`, Euclidean single linkage first merges `1` and `2` (distance `1`), then merges `9` and `11` (distance `2`), and finally merges the groups (nearest cross-group distance `7`). The linkage determines how distances are computed after each merge:

| Linkage | Distance or merge criterion for two clusters |
|---|---|
| Single | Minimum pairwise distance; may chain clusters through bridging points. |
| Complete | Maximum pairwise distance; tends to avoid joins between groups with far-apart members. |
| Average | Mean of cross-cluster pairwise distances. |
| Ward | Increase in total within-cluster SSE when the clusters are merged (Euclidean setting). |

**Divisive example:** Starting with `{1,2,9,11}`, a two-means split seeded at `1` and `11` yields `{1,2}` and `{9,11}`. Split either remaining group to refine the hierarchy. Both approaches can produce a tree without a preset `K`, although retrieving a flat partition still requires a stopping rule or a cut.

### Q2(b) — Suitable data and parameters for DBSCAN [6 marks]

**DBSCAN** (Density-Based Spatial Clustering of Applications with Noise) is useful for metric data with dense regions separated by low-density space, especially when groups are non-convex or include outliers. For example, spatial observations may form two curved bands with scattered noise. Centroid methods can split those bands incorrectly; DBSCAN can follow a connected chain of dense neighborhoods.

| Input | Meaning |
|---|---|
| `eps` ($\varepsilon$) | Radius of a neighborhood. Points at distance at most `eps` are included. |
| `MinPts` (`min_samples`) | Minimum number of points in that neighborhood, including the point itself, needed for it to be a **core** point. |
| Distance metric | Defines neighborhood distances. Use an appropriate metric and scale: e.g., Euclidean for scaled features or a geographic distance for latitude/longitude. |

A non-core point within a core point's neighborhood is a **border** point. Other points are **noise**. Starting from a core point, the algorithm expands to neighboring core points and adds their border points. It does not expand through a non-core border point.

If `eps` is too small, clusters may fragment; if too large, clusters may merge. Raising `MinPts` makes it harder for a point to be core. A sorted `MinPts`-neighbor distance curve (counting self as the first neighbor under the convention above) can suggest an `eps`. No desired number of clusters is required, but a single global radius may not handle widely differing densities well.

### Q2(c) — K-medians clustering algorithm [6 marks]

**K-medians** minimizes total Manhattan distance from observations to their assigned centers:

$$
\sum_{j=1}^K\sum_{x\in C_j}\|x-m_j\|_1,\qquad
\|x-m_j\|_1=\sum_r|x_r-m_{jr}|.
$$

1. Choose `K` and initialize the centers.
2. Assign each point to the center with the smallest Manhattan distance.
3. For each nonempty group, update the center by taking the **median independently for each feature**. For an even number of values, any point between the two middle values minimizes the absolute deviations; the usual midpoint is one choice.
4. Repeat assignment and update until memberships or the objective stabilize. If a group becomes empty, use a stated reinitialization rule.

**Worked example:** Cluster `1, 2, 3, 9, 10, 30` with `K=2`, starting at `1` and `4`.

| Iteration | Centers used | Groups after assignment | Updated medians |
|---:|---|---|---|
| 1 | `1`, `4` | `{1,2}` and `{3,9,10,30}` | `1.5`, `9.5` |
| 2 | `1.5`, `9.5` | `{1,2,3}` and `{9,10,30}` | `2`, `10` |
| 3 | `2`, `10` | Same groups | `2`, `10` |

The cut between the centers moves from `2.5` to `5.5` to `6`. The final objective is $(1+0+1)+(1+0+20)=23$. The median of `{9,10,30}` is `10`, while the mean is `49/3 ≈ 16.33`; the median is less affected by the outlier. **K-means** uses arithmetic means and squared Euclidean distances; **K-medoids** instead requires each center to be an actual observation. As with K-means, scale features appropriately and consider multiple initializations.

## Q3

### Q3(a) — Biological neuron and its parts [4 marks]

```text
Other cells --> dendrites --> soma --> axon initial segment
                                               |
                                               v
                  next cell <-- synapse <-- terminals <-- axon
```

| Part | Function |
|---|---|
| Dendrites | Receive many incoming signals at synapses. |
| Cell body (soma) | Contains the nucleus, maintains the cell, and participates in integrating incoming signals. |
| Axon initial segment | An action potential can start here if the membrane reaches threshold. |
| Axon | Carries the action potential; where present, myelin helps the signal travel faster. |
| Axon terminals and synapses | At a typical chemical synapse, the arriving signal triggers neurotransmitter release and affects the next cell. |

This inspires the artificial-neuron model: inputs and weights approximate incoming signals and their strengths, a weighted sum approximates integration, and an activation function maps that sum to an output. It is an abstraction, not a model of all biological processes.

### Q3(b) — Forward and backward propagation compared [6 marks]

| Aspect | Forward propagation | Backward propagation |
|---|---|---|
| Direction | From inputs to outputs | From the loss toward earlier layers |
| Purpose | Produce the prediction; when a target is available, compute the loss | Compute derivatives of the loss with respect to parameters |
| Main operation | Weighted sums and activations | Chain rule using local derivatives and stored forward values |
| Typical result | Layer activations and final prediction | Weight and bias gradients |
| During training | Takes place before the backward pass | Follows the forward pass; optimizer updates parameters afterward |
| During ordinary inference | Needed | Usually not needed |

For layer $l$, forward propagation computes $z^{(l)}=W^{(l)}a^{(l-1)}+b^{(l)}$ and $a^{(l)}=f(z^{(l)})$. Backpropagation uses derivatives of these operations to see how changing an earlier parameter would affect the loss.

**Example:** For $\hat y=wx$, let `x=3`, `w=2`, and target `y=4`. The forward pass gives `ŷ=6` and $\mathcal{L}=(6-4)^2/2=2$. The backward pass computes $\partial\mathcal{L}/\partial w=(6-4)\cdot3=6$. Neither calculation changes `w` on its own. Gradient descent at rate `0.1` then sets `w` to `1.4`.

### Q3(c) — Role and common types of activation functions [7 marks]

An **activation function** transforms a neuron's preactivation $z=w^\top x+b$ into its output $a=f(z)$. Nonlinear hidden activations allow the network to learn nonlinear relationships. Without them, stacked affine layers collapse into a single affine transformation and cannot model a nonlinear decision boundary such as XOR. An activation's derivative also shapes gradient flow, and output activations match the prediction to the task.

| Function | Definition / range | Typical role or trade-off |
|---|---|---|
| Binary step | `1` if $z\ge0$, otherwise `0` | Classic perceptron; derivative is zero almost everywhere and undefined at the threshold. |
| Sigmoid | $1/(1+e^{-z})$, range `(0,1)` | Binary output probability or a gate; saturates at large magnitudes. |
| Tanh | $\tanh(z)$, range `(-1,1)` | Zero-centered activation; common for recurrent candidate states, but can saturate. |
| ReLU | $\max(0,z)$, range `[0,∞)` | Common hidden activation; its positive-side derivative is `1`, but consistently negative units may stop learning. |
| Leaky ReLU | $z$ if $z\ge0$, else $\alpha z$ with small positive $\alpha$ | Allows a nonzero gradient on the negative side. |
| Softmax | $p_i=e^{z_i}/\sum_j e^{z_j}$ | Converts logits into mutually exclusive class probabilities that sum to `1`. |
| Linear | $f(z)=z$ | Useful for regression with no required output interval. |

For example, logits $(\ln 2,0)$ give softmax probabilities `2/3` and `1/3`. Hidden layers may use ReLU even though the output uses softmax. For multilabel classification, independent sigmoids are more appropriate than softmax because multiple labels can be true at once.

## Q4

### Q4(a) — Limitations of a multilayer perceptron (MLP) [4 marks]

An MLP is a feedforward neural network typically built from dense layers. It can learn nonlinear functions, but a plain dense MLP has these practical limits:

1. **Parameter and computation cost:** A dense layer from `d` inputs to `h` units needs `dh+h` weights and biases. For a flattened `224×224×3` image and `256` hidden units, that is `38,535,424` parameters in the first layer alone.
2. **No built-in spatial or temporal structure:** A dense MLP does not automatically share an edge detector across image locations like a CNN or carry a state across time like an RNN. It typically expects fixed-size vectors.
3. **Overfitting risk:** Large networks can fit noise with limited data. Validation, regularization, or early stopping may be needed.
4. **Training and tuning sensitivity:** Optimization is non-convex; initialization, scaling, activation, learning rate, and depth can materially affect results. Gradients can also vanish or explode in deep networks.

Interpretability is another limitation: individual hidden units are generally harder to explain than coefficients from a small linear model.

### Q4(b) — Training a perceptron [6 marks]

A binary perceptron predicts `1` if $w^\top x+b\ge0$ and `0` otherwise. Its decision boundary is the hyperplane $w^\top x+b=0$.

1. Initialize weights and bias, and choose a positive learning rate $\eta$.
2. For each labelled example, compute the prediction $\hat y$, then the error $e=y-\hat y$.
3. Update $w\gets w+\eta ex$ and $b\gets b+\eta e$. A correct prediction has $e=0$ and changes nothing.
4. Repeat passes through the data until a pass has no errors or an epoch limit is reached.

**Worked example:** Learn the OR gate with `η=1`, `w=(0,0)`, `b=0`, and input order `(0,0), (0,1), (1,0), (1,1)`. Only mistakes are shown.

| Epoch | Input | Target | Prediction | Updated `(w₁,w₂;b)` |
|---:|---|---:|---:|---|
| 1 | `(0,0)` | 0 | 1 | `(0,0;-1)` |
| 1 | `(0,1)` | 1 | 0 | `(0,1;0)` |
| 2 | `(0,0)` | 0 | 1 | `(0,1;-1)` |
| 2 | `(1,0)` | 1 | 0 | `(1,1;0)` |
| 3 | `(0,0)` | 0 | 1 | `(1,1;-1)` |

No update is needed in epoch 4. Final scores are `-1,0,0,1`, giving predictions `0,1,1,1`. For linearly separable data, the standard perceptron converges after finitely many mistakes, but a single perceptron cannot represent XOR.

### Q4(c) — Backpropagation algorithm with a numerical example [7 marks]

**Backpropagation** applies the chain rule to compute how the loss changes with each parameter in a neural network. It reuses intermediate derivatives instead of independently differentiating from scratch for each weight.

1. **Forward pass:** For each layer calculate $z^{(l)}=W^{(l)}a^{(l-1)}+b^{(l)}$ and $a^{(l)}=f^{(l)}(z^{(l)})$, beginning with $a^{(0)}=x$.
2. **Loss:** Compare the model output with the target. For squared error, $\mathcal L=\tfrac12\|\hat y-y\|_2^2$.
3. **Output error:** With squared error and an elementwise output activation, $\delta^{(L)}=(\hat y-y)\odot(f^{(L)})'(z^{(L)})$, where `L` is the output layer and $\odot$ is elementwise multiplication.
4. **Hidden errors:** Move backward using $\delta^{(l)}=((W^{(l+1)})^\top\delta^{(l+1)})\odot(f^{(l)})'(z^{(l)})$.
5. **Parameter gradients:** $\partial\mathcal L/\partial W^{(l)}=\delta^{(l)}(a^{(l-1)})^\top$ and $\partial\mathcal L/\partial b^{(l)}=\delta^{(l)}$.
6. **Optimizer step:** Gradient descent subtracts $\eta$ times each gradient from the associated parameter. Average gradients over a mini-batch when using a batch-mean loss, and repeat training over epochs.

```text
Forward:  x --> linear + activation --> prediction --> loss
Backward:      weight gradients <-- output gradient <-- loss derivative
```

**Example:** Use input `x=2`, hidden output $h=\operatorname{ReLU}(wx)$, and prediction $\hat y=vh$. With `w=0.5`, `v=2`, and target `1`, the forward pass gives `h=1`, `ŷ=2`, and loss `0.5`. The output error is `2−1=1`. Thus $\partial\mathcal L/\partial v=1\cdot h=1$ and $\partial\mathcal L/\partial w=1\cdot v\cdot1\cdot x=4$, since ReLU's derivative is `1` on this positive input. Compute both gradients before updating. For `η=0.1`, the new values are `v=1.9` and `w=0.1`.

## Q5

### Q5(a) — Does a convolution filter always shrink a feature map? [6 marks]

**No.** A convolution can shrink, preserve, or enlarge the spatial dimensions. This depends on kernel size, stride, dilation, and padding. Along one axis, for input size `I`, kernel size `K`, stride `S`, dilation `D`, and total padding `P` across both sides:

$$
O=\left\lfloor\frac{I+P-[D(K-1)+1]}{S}\right\rfloor+1.
$$

Apply the formula separately to height and width. For a `7×7` input with dilation `1`:

| Kernel | Stride | Padding on each side | Output | Reason |
|---|---:|---:|---|---|
| `3×3` | 1 | 0 | `5×5` | VALID convolution requires full overlap. |
| `3×3` | 1 | 1 | `7×7` | SAME padding compensates for border loss at stride 1. |
| `1×1` | 1 | 0 | `7×7` | One filter position per spatial location. |
| `3×3` | 2 | 1 | `4×4` | Stride two samples fewer positions. |
| `3×3` | 1 | 2 | `9×9` | Extra padding adds more possible positions. |

Spatial size and **channel depth** are independent: a standard convolution with `16` filters applied to `7×7×3` using the second configuration yields `7×7×16`. Each output filter generates one feature map and normally spans all input channels. Pooling can then reduce the map size separately.

### Q5(b) — Gradient descent optimization with a worked example [6 marks]

**Gradient descent** iteratively reduces a differentiable objective by moving parameters opposite to the gradient. For current parameters $\theta_t$ and learning rate $\eta>0$:

$$
\theta_{t+1}=\theta_t-\eta\nabla_\theta J(\theta_t).
$$

Initialize the parameters, calculate the objective and gradient, take a step, and repeat until a stopping criterion is met (such as small progress or a fixed iteration budget).

**Example:** Minimize $J(w)=(w-3)^2$ from `w=0` with `η=0.25`. The derivative is $J'(w)=2(w-3)$.

| Step | Current `w` | Gradient | Updated `w` | Objective after update |
|---:|---:|---:|---:|---:|
| 1 | 0 | -6 | 1.5 | 2.25 |
| 2 | 1.5 | -3 | 2.25 | 0.5625 |
| 3 | 2.25 | -1.5 | 2.625 | 0.140625 |
| 4 | 2.625 | -0.75 | 2.8125 | 0.03515625 |

The error $w-3$ is halved at each step, so `w` approaches `3`. Too small a rate gives slow progress; too large a rate can overshoot and in some cases make the loss diverge. For this quadratic, `η=1` gives `w=6,0,6,…` rather than convergence.

| Variant | Examples used per gradient |
|---|---|
| Batch | Entire training set |
| Stochastic (strict SGD) | One example |
| Mini-batch | A small subset, balancing computation and gradient variance |

In neural networks, backpropagation supplies the gradients; gradient descent or a variant uses them to update the parameters. Non-convex objectives do not generally guarantee a global optimum.

### Q5(c) — Recurrent neural network [6 marks]

An **RNN** processes a sequence while carrying a hidden state from one step to the next. The same weights are used at every step:

$$
h_t=\tanh(W_xx_t+W_hh_{t-1}+b_h),\qquad
\hat y_t=g(W_yh_t+b_y).
$$

Here $x_t$ is the current input, $h_{t-1}$ summarizes earlier inputs, and `g` matches the task. The initial state can be zero or learned.

```text
       x1          x2          x3
       |           |           |
       v           v           v
h0 -->[cell 1]--h1->[cell 2]--h2->[cell 3]--> h3
       |           |           |
       v           v           v
      y1          y2          y3   (produce outputs only where needed)
```

- **Many-to-one:** Read all words of a review and classify sentiment from the last state or a pooling of states.
- **Aligned many-to-many:** Produce a part-of-speech tag for each token.
- **Encoder–decoder many-to-many:** Generate a target sequence of potentially different length, for example in translation.

Training unrolls the computation and uses **backpropagation through time**. Gradients from the different steps accumulate into the same shared parameters. A vanilla RNN can struggle with long dependencies because products of derivatives can make gradients vanish or explode; LSTM and GRU cells introduce gates to improve retention. Sequential state dependencies also limit parallelism across time.

## Q6

### Q6(a) — Recursive neural network [6 marks]

A **recursive neural network** composes representations over a structured input, typically a tree. Unlike a recurrent neural network that follows a time sequence, it follows parent–child links. For a binary tree, a shared composition rule can be:

$$
h_p=\tanh(W_Lh_L+W_Rh_R+b).
$$

Here $h_L$ and $h_R$ are the child representations and $h_p$ is the parent representation. The same composition weights are used at every internal node.

```text
      h("not very good") --> sentiment prediction
           /       \
       e("not")   h("very good")
                    /        \
                 e("very")  e("good")
```

Start with word embeddings at the leaves, apply the rule bottom-up, and use the root vector for a prediction. A classifier can also be attached to intermediate phrase nodes. During training, gradients flow back through the tree, and contributions from all repeated uses of the same weights are summed.

In the example, the model can learn a positive representation for “very good” and a different sentiment after composing it with “not.” The parse exposes the scope of the negation, but the model must still learn how to use it. Recursive networks suit parse trees and other hierarchical inputs; they depend on a useful tree structure and are harder to batch when tree shapes vary.

### Q6(b) — CNN layers and the significance of ReLU [6 marks]

```text
32×32×3 input
    --> 3×3 convolution, 16 filters, SAME, stride 1 --> 32×32×16
    --> ReLU                                        --> 32×32×16
    --> 2×2 max pool, stride 2                       --> 16×16×16
    --> global average pool                         --> 16 values
    --> dense output + softmax                      --> class probabilities
```

| Layer | Role |
|---|---|
| Input | Provides a tensor with height, width, and channels. |
| Convolution | Slides learnable local filters over its input with shared weights; one output map per filter. |
| Activation | Applies a nonlinearity to the convolution's response. |
| Pooling | Aggregates nearby activations by max or average, often reducing spatial resolution. |
| Global pooling or flattening | Global pooling summarizes each map; flattening instead retains every spatial value in one vector. |
| Output | Converts features into predictions, e.g., dense logits followed by softmax for mutually exclusive classes. |

**ReLU** is $f(z)=\max(0,z)$. It maps negative values to zero and preserves positive responses: `[-3,0,2,5] → [0,0,2,5]`. It allows stacked convolutions to model nonlinear patterns rather than collapsing into an affine mapping when no other nonlinear operations intervene. It is cheap to compute and does not saturate on the positive side, where its derivative is `1`. It does **not** change spatial dimensions or replace pooling. Units that stay negative can receive zero gradient, a problem sometimes addressed by Leaky ReLU.

### Q6(c) — Long Short-Term Memory (LSTM): structure and operation [6 marks]

An **LSTM** is a gated recurrent unit with a **cell state** $c_t$ for retained information and a **hidden state** $h_t$ exposed to the next recurrent step and prediction layers. At step `t`, concatenate the previous hidden state and current input as $u_t=[h_{t-1},x_t]$.

| Component | Equation | Role |
|---|---|---|
| Forget gate | $f_t=\sigma(W_fu_t+b_f)$ | Scales how much of the old cell state to retain. |
| Input gate | $i_t=\sigma(W_iu_t+b_i)$ | Scales how much candidate information to write. |
| Candidate | $\tilde c_t=\tanh(W_cu_t+b_c)$ | Proposes new content. |
| Cell state | $c_t=f_t\odot c_{t-1}+i_t\odot\tilde c_t$ | Adds retained old content and gated new content. |
| Output gate | $o_t=\sigma(W_ou_t+b_o)$ | Controls how much updated cell content to expose. |
| Hidden state | $h_t=o_t\odot\tanh(c_t)$ | Output state for use at the next step or in a predictor. |

```text
                          gates and candidate computed from [h_prev, x_t]
                             |            |                 |
c_prev --> [× forget] ------> (+) ------> c_t -----------> next cell state
                              ^            |
                              |            v
candidate --> [× input] ------+          tanh --> [× output] --> h_t
```

The sigmoid $\sigma$ gives gate values between `0` and `1`; multiplications are elementwise. In a scalar illustration, if `c_prev=0.8`, `f=0.75`, `i=0.5`, and the candidate is `0.2`, then `c_t=0.75×0.8+0.5×0.2=0.7`. With `o=0.6`, $h_t=0.6\tanh(0.7)\approx0.363$. The additive update gives a path for gradients to flow through the cell state; when forget values are near `1`, information can survive many steps. It mitigates but does not eliminate vanishing gradients in general.

## Q7

### Q7(a) — Text similarity measures; cosine and Jaccard [6 marks]

Common measures include **cosine similarity**, **Jaccard similarity**, Dice coefficient, Euclidean and Manhattan distances on vectors, and Levenshtein edit distance on strings. Cosine on sentence embeddings can measure semantic similarity, while edit distance is useful for spelling variations. Distance and similarity scores run in opposite directions: lower distance or higher similarity indicates a closer match.

Use the texts `data data mining` and `data science`:

**Cosine similarity** compares the directions of nonzero vectors. For vocabulary `[data, mining, science]`, count vectors are $x=(2,1,0)$ and $y=(1,0,1)$:

$$
\cos(x,y)=\frac{x\cdot y}{\|x\|_2\|y\|_2}
=\frac{2}{\sqrt5\sqrt2}\approx0.632.
$$

It uses term weights but is unchanged when an entire vector is multiplied by a positive constant. With nonnegative count or TF-IDF vectors the score is in `[0,1]`; if a vector is zero, the denominator is zero and a policy is needed.

**Jaccard similarity** uses unique tokens. With $A=\{\text{data},\text{mining}\}$ and $B=\{\text{data},\text{science}\}$:

$$
J(A,B)=\frac{|A\cap B|}{|A\cup B|}
=\frac{1}{3}\approx0.333.
$$

Repeated `data` does not affect set Jaccard. Identical nonempty sets score `1`; disjoint nonempty sets score `0`. The two measures need not agree because weighted vectors and unique-token sets retain different information.

### Q7(b) — Stemming and lemmatization [6 marks]

**Stemming** applies rules that strip or rewrite word endings to combine morphological variants. A stem need not be a valid word. For example, the Porter stemmer reduces `studies` to `studi`. Stemming is useful for search indexing, where a query and documents can share a common stem. It may strip too much or fail to combine irregular forms.

**Lemmatization** uses a lexicon or morphological model to find a dictionary form (lemma), often with a part-of-speech tag. For instance, `studies → study` and `mice → mouse`. The same surface form can give different lemmas: `saw` as a tool remains `saw`, but as the past tense of `see` it becomes `see`.

| Property | Stemming | Lemmatization |
|---|---|---|
| Output | Rule-generated stem; may not be a word | Dictionary base form |
| Inputs | Usually the surface word | Often the surface word plus part of speech or context |
| Typical trade-off | Fast and simple; may conflate unrelated terms | More linguistically precise; needs stronger language resources |
| Example use | Search index and simple bag-of-words similarity | Linguistic analysis, interpretable term features |

Both reduce variation and may shrink the vocabulary, but preserving inflection can matter. A system extracting tense information, for example, should not discard that information before using it.

### Q7(c) — Practical uses of feature extraction [5 marks]

**Feature extraction** transforms raw data into measurements or vectors suitable for a downstream system. It can preserve task-relevant information, reduce noise or redundancy, or make variable-length inputs easier to compare.

| Application | Input and extracted features | Practical benefit |
|---|---|---|
| Document search | Text → TF-IDF or document embeddings | Rank results by keyword relevance or semantic similarity. |
| Spam filtering | Messages → word/character n-grams | Detect suspicious patterns, including common spelling variations. |
| Image recognition | Pixels → CNN features | Distinguish objects using learned shapes and textures. |
| Speech recognition | Waveform → log-mel or MFCC features | Summarize spectral information over short time windows. |
| Equipment monitoring | Sensor windows → RMS vibration, spectral peaks | Flag changes such as an abnormal vibration frequency. |

**Example:** A frequency spectrum can expose a repeated vibration peak that is difficult to identify directly in a noisy time waveform. A detector can use such features to compare successive windows. Feature design still depends on the task: reducing dimensions indiscriminately can discard the rare signals that matter, such as a fault transient or an unusual spelling in a spam message.

## Q8

### Q8(a) — Topic modelling and Latent Dirichlet Allocation (LDA) [6 marks]

**Topic modelling** discovers recurring themes from unlabelled documents. In **Latent Dirichlet Allocation**, a **document is a mixture of topics** and each **topic is a distribution over words**. The topic of each token is latent, meaning not directly observed.

1. Pick a number of topics `K`. For each topic `k`, draw word probabilities $\phi_k\sim\operatorname{Dirichlet}(\beta)$.
2. For each document `d`, draw topic proportions $\theta_d\sim\operatorname{Dirichlet}(\alpha)$.
3. For each position `n`, draw a topic $z_{dn}$ using $\theta_d$, then draw word $w_{dn}$ using $\phi_{z_{dn}}$.
4. In use, the words are observed; estimate the hidden distributions approximately, e.g., with variational inference or collapsed Gibbs sampling.

```text
α --> document mixture θd --> token topic zdn -----+
                                                     v
β --> topic word probabilities φk -------------> observed word wdn
```

**Example:** One inferred topic gives high weight to `goal`, `team`, and `match`; another gives high weight to `vote`, `minister`, and `election`. A report about public funding for a stadium could be `60%` first topic and `40%` second. “Sports” and “politics” are names an analyst assigns after inspecting the word probabilities.

Standard LDA ignores word order and assumes a fixed vocabulary and chosen `K`. Short documents can have too little evidence for reliable mixtures. Inspect top words and representative documents to judge whether the discovered topics are coherent and useful.

### Q8(b) — Feature selection and feature extraction [6 marks]

**Selection** retains a subset of existing variables. **Extraction** computes a new representation; it may reduce dimension, but it does not have to. In NLP, converting raw text to a TF-IDF vector is already feature extraction even if the resulting vocabulary is large.

| Aspect | Feature selection | Feature extraction |
|---|---|---|
| What changes | Discards some input columns | Creates variables from data, possibly combining input columns |
| Methods | Document-frequency filtering, mutual information, chi-square, wrapper selection, L1 regularization | Word/character n-grams, TF-IDF, embeddings, PCA, truncated SVD |
| Meaning of outputs | Original feature meanings are retained | May be interpretable (n-grams) or latent (e.g., SVD coordinates) |
| Example | Keep `refund` and `tracking` from an existing document-term matrix | Project thousands of TF-IDF columns onto 50 SVD dimensions |

**Example workflow:** For ticket routing, extract TF-IDF features. A chi-square filter on nonnegative features and training labels can then retain terms associated with billing or shipping. Alternatively, use truncated SVD to extract continuous coordinates from the sparse matrix. The first approach keeps human-readable token names; the second can capture patterns of co-occurrence across terms. Fit data-dependent steps on training data only and apply the fitted steps to validation, test, and future inputs.

### Q8(c) — Document representation [5 marks]

Document representation encodes text as a form a computer can compare or learn from, usually a vector. Choose the representation according to what the task needs to retain.

| Method | Representation | Strength / limitation |
|---|---|---|
| Binary presence | One feature per term, set to `1` if present | Simple but loses frequency. |
| Bag of words | Counts in a shared vocabulary | Fast and interpretable but ignores order. |
| N-grams | Counts or weights for adjacent word or character sequences | Retains local order (e.g., `not good`), at the cost of more features. |
| TF-IDF | Term frequency times inverse document frequency | Highlights terms informative in a corpus; still sparse and mostly lexical. |
| Document embedding | Dense vector from a learned encoder or pooled token representations | Can capture semantic relatedness; coordinates are harder to interpret. |

**Worked example:** With vocabulary `[data, mining, science]`, `data data mining` has count vector `[2,1,0]` and `data science` gives `[1,0,1]`. Using raw count as `tf` and unsmoothed $\mathrm{idf}(t)=\ln(N/\mathrm{df}(t))$ on just those two documents, `data` appears in both and receives IDF `0`; the other terms each receive $\ln 2$. The corresponding TF-IDF vectors are $[0,\ln 2,0]$ and $[0,0,\ln 2]$. Smoothed definitions can assign a nonzero weight to ubiquitous terms; state the convention when giving a calculation.

All documents must use the same fitted vocabulary and weighting scheme. The resulting vectors can support ranking, clustering, or classification.
