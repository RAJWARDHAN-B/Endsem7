# Machine Learning and Data Science — PA-1677 detailed answers

[Question paper](./PA-1677.pdf) · Paper code [5927]-465 · Course 410501 · 70 marks

Question headings are paraphrased. Both sides of every OR are answered. Examples are illustrative except for the given dataset in Q2(b).

| Exam choice | Topics |
|---|---|
| [Q1](#q1) or [Q2](#q2) | Partitional clustering, quality measures, kNN, hierarchical clustering |
| [Q3](#q3) or [Q4](#q4) | MLP, ANN types, activations, delta rule, learning rate |
| [Q5](#q5) or [Q6](#q6) | CNNs, LSTM, RNNs, padding, pooling, gradient descent |
| [Q7](#q7) or [Q8](#q8) | Text processing, document vectors, similarity, feature engineering |

## Q1

### Q1(a) — K-means algorithm with a worked example [6 marks]

**K-means** partitions numeric data into `K` groups by minimizing within-cluster squared Euclidean error $\sum_j\sum_{x\in C_j}\|x-\mu_j\|^2$. The best center for a fixed group under this objective is its arithmetic mean.

1. Choose `K` and initialize `K` centroids, e.g., with k-means++.
2. Assign each point to the nearest centroid, resolving ties consistently.
3. Replace each centroid with its group's mean. Reinitialize any empty cluster using a stated rule.
4. Repeat assignment and update until memberships or centroids stabilize, or an iteration limit is reached.

**Example:** For `1,2,4,8,9,10`, choose `K=2` and initialize at `1` and `4`.

| Iteration | Starting centers | Membership | Updated centers |
|---:|---|---|---|
| 1 | `1`, `4` | `{1,2}` and `{4,8,9,10}` | `1.5`, `7.75` |
| 2 | `1.5`, `7.75` | `{1,2,4}` and `{8,9,10}` | `7/3`, `9` |
| 3 | `7/3`, `9` | Same as iteration 2 | Unchanged |

The nearest-center boundary moves from `2.5` to `4.625`, so `4` switches clusters in iteration 2. Final SSE is `14/3 + 2 = 20/3`. K-means is efficient and works well for compact clusters, but is sensitive to outliers and feature scales. Multiple restarts help because a single run may converge to a local solution.

### Q1(b) — Three measures of clustering quality [6 marks]

**Internal** measures use only the points and cluster assignments; **external** measures compare with reference labels, when available. Choose the measure according to the shape and notion of quality that matter.

| Measure | Calculation | Interpretation |
|---|---|---|
| **Silhouette coefficient** (internal) | For point `i`, let $a(i)$ be its mean distance to the other points in its cluster, and $b(i)$ the minimum mean distance to any other cluster. Compute $s(i)=(b(i)-a(i))/\max(a(i),b(i))$ and average across points. | Near `1`: well separated; near `0`: near a boundary; negative: closer on average to another cluster. Common implementations score singleton points as `0`. |
| **Davies–Bouldin index** (internal) | For each cluster `i`, find its worst competing cluster `j` using $\max_{j\ne i}(S_i+S_j)/M_{ij}$, where $S_i$ is average distance to centroid and $M_{ij}$ is centroid separation. Average the worst ratios. | Lower is better: groups are mostly compact and far apart. It favors centroid-like groups. |
| **Adjusted Rand index (ARI)** (external) | Compare whether each pair of points is grouped together or apart in both the predicted and reference partitions, then correct the Rand agreement for chance. | `1` for identical partitions up to relabelling, about `0` for chance-level agreement, and possibly negative below chance. |

**Example:** With `{1,2}` and `{8,9}`, point `1` has $a=1$ and $b=(7+8)/2=7.5$, hence $s=13/15\approx0.867$. Both groups have scatter `0.5` and centroid separation `7`, so their Davies–Bouldin index is `1/7`. If the two groups match the known labels exactly, their ARI is `1` even if their names are swapped. Scores can disagree: irregular but meaningful groups may score poorly under a centroid-based measure.

### Q1(c) — Types of partitional clustering; two explained [6 marks]

**Partitional clustering** produces a flat grouping rather than a hierarchy. Hard methods such as **K-means, K-medians, and K-medoids** assign each point to one cluster. Soft methods such as **fuzzy C-means** give membership grades; each point can receive partial membership in multiple groups.

| Method | Center / representation | Objective or idea |
|---|---|---|
| K-means | Arithmetic mean | Minimize the sum of squared Euclidean distances. |
| K-medians | Coordinate-wise median | Minimize the sum of Manhattan distances. |
| K-medoids | Representative must be an actual data point | Minimize total dissimilarity to representatives. |
| Fuzzy C-means | Weighted centroids with fuzzy memberships | Minimize a membership-weighted within-cluster error. |

**K-means:** Alternate nearest-center assignment with recomputing arithmetic means until stable. For `{1,2,9}`, the optimal center under squared loss is `4`, which is not an observation. See the full two-cluster iteration in Q1(a).

**K-medoids:** Choose `K` actual points as representatives, assign each observation to its closest medoid, then improve the chosen representatives. For example, PAM tests swaps between medoids and non-medoids, accepting a swap when it lowers total dissimilarity. In `{1,2,9}` with absolute distance, representative `2` gives cost `1+0+7=8`; `1` gives `9` and `9` gives `15`, so `2` is the medoid. Unlike a mean, the medoid need not be computed in a vector space; it can use an appropriate pairwise dissimilarity and is usually less influenced by extreme values under ordinary distance.

## Q2

### Q2(a) — k-nearest neighbors (kNN) with an example [6 marks]

**kNN** is supervised and instance-based. It stores labelled training data and makes a prediction by looking at the `k` closest examples to a query. It does not estimate a global decision function during fitting.

1. Pick `k` and a distance, such as $d(x,z)=\sqrt{\sum_r(x_r-z_r)^2}$ for numeric vectors.
2. Compute query-to-training distances and choose the `k` nearest examples.
3. Classify by majority or distance-weighted vote. For regression, use an average or weighted average of targets. Define a consistent tie rule.

For query `(2,2)` and `k=3`:

| Training example | Label | Distance |
|---|---|---:|
| `(2,1)` | Red | `1` |
| `(1,1)` | Red | `√2` |
| `(4,3)` | Blue | `√5` |
| `(5,4)` | Blue | `√13` |

Select the first three neighbors; `Red` wins by two votes to one. Small `k` can be noisy; large `k` can wash out local patterns. Scale features using training-set statistics and select `k` by validation. A brute-force prediction requires distance computations against the stored examples.

### Q2(b) — Agglomerative clustering for the supplied data [6 marks]

The paper does not specify a metric or linkage. **Assume Euclidean distance and single linkage**. The distance between two clusters is the minimum distance between any pair drawn one from each cluster. Start with seven singleton clusters.

| Point | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| $(x_1,x_2)$ | (10,5) | (1,4) | (5,8) | (9,2) | (12,10) | (15,8) | (7,7) |

**Squared Euclidean distances:** For example, $d^2(C,G)=(5-7)^2+(8-7)^2=5$. Squaring preserves the order of the single-linkage candidates; actual merge heights are square roots of the selected entries.

| $d^2$ | A | B | C | D | E | F | G |
|---|---:|---:|---:|---:|---:|---:|---:|
| A | 0 | 82 | 34 | 10 | 29 | 34 | 13 |
| B | 82 | 0 | 32 | 68 | 157 | 212 | 45 |
| C | 34 | 32 | 0 | 52 | 53 | 100 | 5 |
| D | 10 | 68 | 52 | 0 | 73 | 72 | 29 |
| E | 29 | 157 | 53 | 73 | 0 | 13 | 34 |
| F | 34 | 212 | 100 | 72 | 13 | 0 | 65 |
| G | 13 | 45 | 5 | 29 | 34 | 65 | 0 |

| Step | Clusters merged | Closest linking pair | Height | Partition after merge |
|---:|---|---|---:|---|
| 1 | `C` + `G` | C–G | `√5` | `A`, `B`, `CG`, `D`, `E`, `F` |
| 2 | `A` + `D` | A–D | `√10` | `AD`, `B`, `CG`, `E`, `F` |
| 3 | `E` + `F` | E–F | `√13` | `AD`, `B`, `CG`, `EF` |
| 4 | `AD` + `CG` | A–G | `√13` | `ACDG`, `B`, `EF` |
| 5 | `ACDG` + `EF` | A–E | `√29` | `ACDEFG`, `B` |
| 6 | `ACDEFG` + `B` | C–B | `√32` | `ABCDEFG` |

For each update use $d(U\cup V,W)=\min(d(U,W),d(V,W))$. After step 2, the squared distance between `AD` and `CG` is $\min(34,13,52,29)=13$, tied with `E–F`; either tied merge may be shown first. After both, the remaining squared cluster distances are `29` (`ACDG`–`EF`), `32` (`ACDG`–`B`), and `157` (`EF`–`B`).

```text
√32
├── B
└── √29
    ├── √13: E + F
    └── √13
        ├── √10: A + D
        └── √5:  C + G
```

### Q2(c) — Using a dendrogram to choose the number of clusters [6 marks]

A **dendrogram** visualizes the hierarchy. Leaves are observations; internal joins are merges; the height of a join records the linkage distance or criterion value. Horizontal separation of leaves is a layout choice, not a measure of their distance.

Draw a horizontal line at a selected height, avoiding exact merge heights. **Count the branches it crosses**; the leaves below each crossed branch make one flat cluster. For the data in Q2(b):

| Cut distance | Groups |
|---:|---|
| `3.4` | `{A,D}`, `{C,G}`, `{E}`, `{F}`, `{B}` |
| `4.0` | `{A,C,D,G}`, `{E,F}`, `{B}` |
| `5.5` | `{A,C,D,E,F,G}`, `{B}` |
| `6.0` | `{A,B,C,D,E,F,G}` |

A common heuristic is to cut inside a large vertical gap with no joins. Here the largest gap between successive positive merge levels is from `√13 ≈ 3.606` to `√29 ≈ 5.385`, supporting a three-cluster cut. This is not a proof of the ideal `K`; check domain meaning, stability, and validation scores. The chosen linkage and scale can alter the tree.

## Q3

### Q3(a) — Limitations of a multilayer perceptron [4 marks]

1. **Dense layers can be expensive:** A layer from `d` inputs to `h` units has `dh+h` parameters. Flattening a large image can make even the first layer costly.
2. **No built-in spatial or temporal structure:** A plain MLP does not reuse filters across image locations like a CNN or maintain time-dependent state like an RNN. It typically expects fixed-size vectors.
3. **Overfitting:** A high-capacity MLP can memorize training noise, particularly with little data. Regularization and validation are often needed.
4. **Optimization and tuning:** Deep MLPs are sensitive to scaling, initialization, activation, and learning rate. Gradients can vanish or explode, and training does not guarantee a global optimum.

Learned hidden features can also be harder to interpret than coefficients in a simple linear model.

### Q3(b) — Types of artificial neural networks [6 marks]

| Type | Main idea | Example |
|---|---|---|
| Single-layer perceptron | Thresholded weighted sum; linear boundary | Linearly separable binary classification |
| Multilayer perceptron | Dense hidden layers with nonlinear activations | Tabular prediction |
| CNN | Shared filters detect local patterns | Image recognition |
| Recurrent network (RNN / LSTM / GRU) | State connects time steps | Language or time-series prediction |
| Recursive neural network | Shared composition over a tree | Phrase-level sentiment |
| Radial basis function network | Hidden responses depend on distance from centers | Interpolation |
| Self-organizing map | Competitive learning maps examples onto a neighborhood-preserving grid | Visualizing clusters |

The main structural distinction is **how information flows**. A feedforward MLP or CNN moves from inputs to outputs; a recurrent network reuses a state across time; a recursive model follows a structural hierarchy. Network architecture and learning method are separate distinctions: both supervised and unsupervised objectives can be used with some architectures.

### Q3(c) — Role and common types of activation functions [7 marks]

A neuron forms $z=w^\top x+b$ and outputs $a=f(z)$. A nonlinear `f` lets a network learn nonlinear functions; stacking affine layers without any nonlinearity still gives one affine map. Derivatives of activations control gradient flow, and output activations match the meaning of predictions.

| Function | Definition / behavior | Common use |
|---|---|---|
| Binary step | `1` if $z\ge0$, otherwise `0` | Classic perceptron; unsuitable for ordinary gradient training. |
| Sigmoid | $\sigma(z)=1/(1+e^{-z})$ | Binary probabilities or gates; saturates at large magnitudes. |
| Tanh | $\tanh(z)$ in `(-1,1)` | Zero-centered states; also saturates. |
| ReLU | $\max(0,z)$ | Hidden layers; positive-side derivative is `1`, negative-side gradient is zero. |
| Leaky ReLU | $z$ for positive inputs and $\alpha z$ otherwise | Maintains a small negative-side gradient. |
| Softmax | $p_i=e^{z_i}/\sum_j e^{z_j}$ | Mutually exclusive class probabilities. |
| Linear | $f(z)=z$ | Unbounded regression output. |

For example, logits $(\ln 2,0)$ give softmax probabilities `2/3` and `1/3`; two independently true labels instead call for independent sigmoids. In a hidden layer, ReLU transforms `[-2,0,3]` to `[0,0,3]`, introducing a piecewise-linear change that is not one global affine transformation.

## Q4

### Q4(a) — Multilayer perceptron (MLP) [4 marks]

An **MLP** is a feedforward network with an input layer, one or more hidden layers, and an output layer. A typical dense layer maps its predecessor to $a^{(l)}=f^{(l)}(W^{(l)}a^{(l-1)}+b^{(l)})$.

```text
Input vector --> dense hidden layer + ReLU --> dense output --> prediction
```

Nonlinear hidden layers allow it to solve problems that one linear separator cannot. For example, for XOR, hidden threshold units can represent OR and NAND, and an output threshold unit can combine them with AND. In a practical differentiable MLP, use a task-specific loss and train with backpropagation plus an optimizer. A regression output can be linear; a single binary classification output can use sigmoid.

### Q4(b) — Generalized delta learning rule [6 marks]

The **generalized delta rule** extends error-driven gradient learning to multilayer networks. Hidden units have no target labels; their error signals are obtained by propagating the effects on downstream units backward.

For squared loss $\mathcal{L}=\frac12\sum_j(t_j-a_j)^2$, define $\delta_j=-\partial\mathcal L/\partial z_j$ so that the updates below use a **plus** sign. Let $w_{ji}$ connect unit `i` to unit `j`.

- **Output unit:** $\delta_j=(t_j-a_j)f'_j(z_j)$.
- **Hidden unit:** $\delta_j=f'_j(z_j)\sum_k w_{kj}\delta_k$, summing over units `k` in the next layer.
- **Update:** $w_{ji}\gets w_{ji}+\eta\delta_j a_i$, and $b_j\gets b_j+\eta\delta_j$. Compute all deltas with the old weights, then apply updates. For a sigmoid, $f'(z)=a(1-a)$.

**Worked example:** Take one input `x=2`, a sigmoid hidden unit with incoming weight and bias `0`, and a sigmoid output with hidden-to-output weight `1`, bias `−0.5`, and target `1`. Both preactivations are `0`, so both activations are `0.5`. Then $\delta_o=(1-0.5)(0.25)=0.125$ and $\delta_h=0.25(1)(0.125)=0.03125$. At `η=0.1`, the output weight increases by `0.00625` and the input-to-hidden weight increases by `0.00625`; the respective biases increase by `0.0125` and `0.003125`.

If instead delta denotes the positive derivative $\partial\mathcal L/\partial z_j$, the expressions reverse sign and gradient descent **subtracts** the update. The two conventions give identical learning.

### Q4(c) — Learning rate and hyperparameters [7 marks]

The **learning rate** $\eta$ controls how far gradient descent moves in a step: $\theta_{t+1}=\theta_t-\eta\nabla\mathcal L(\theta_t)$. Too small a value can make training impractically slow. A suitable value gives steady progress. Too large a value can overshoot, oscillate, or make training diverge.

For $\mathcal L(w)=w^2/2$, the gradient is `w`, so every step multiplies `w` by `1−η`. Starting at `4`:

| Rate | First update | Behavior with more updates |
|---:|---:|---|
| `0.1` | `3.6` | Slow shrinkage |
| `0.5` | `2` | Steady shrinkage |
| `1.5` | `−2` | Alternates sign but converges |
| `2.5` | `−6` | Magnitude grows; diverges |

Rates suitable for this quadratic are not universal settings. In practice, inspect training/validation curves, tune the starting rate, and optionally decay it later in training.

**Hyperparameters** are model or training settings chosen outside the ordinary weight-update loop, such as learning rate, batch size, depth, dropout rate, and optimizer. **Parameters** such as weights and biases are fitted during training. Tune hyperparameters on validation data rather than repeatedly checking the test set.

## Q5

### Q5(a) — CNN layers and why ReLU matters [6 marks]

| Layer | Function |
|---|---|
| Input | Holds the image tensor as height × width × channels. |
| Convolution | Slides learnable local filters with shared weights to produce feature maps. |
| Activation | Applies a nonlinearity, typically after a convolution. |
| Pooling | Aggregates local responses, e.g., by maximum or average, often downsampling. |
| Global pooling or flattening | Produces a vector for the prediction head. Global average pooling emits one scalar per channel. |
| Dense output / softmax | Maps features to logits and, for single-label classification, converts them to relative class probabilities. |

**ReLU** computes $\max(0,z)$ independently at each element. For example, a local response map `[-2, 1; 0, 3]` becomes `[0, 1; 0, 3]`. It preserves positive responses, introduces nonlinearity, is cheap, and has derivative `1` everywhere on the positive side. It does **not** downsample or change the channel count. Units that stay negative can stop receiving gradient; Leaky ReLU is one possible remedy.

### Q5(b) — Long Short-Term Memory (LSTM) structure [6 marks]

An **LSTM** keeps a cell state $c_t$ for retained memory and a hidden state $h_t$ for the next step and prediction. Put $u_t=[h_{t-1},x_t]$. Three sigmoid gates have values in `(0,1)` and control retention, writing, and exposure.

| Part | Equation | Role |
|---|---|---|
| Forget | $f_t=\sigma(W_fu_t+b_f)$ | Sets how much old memory to keep. |
| Input | $i_t=\sigma(W_iu_t+b_i)$ | Sets how much proposed content to write. |
| Candidate | $\tilde c_t=\tanh(W_cu_t+b_c)$ | Proposes new content. |
| Memory update | $c_t=f_t\odot c_{t-1}+i_t\odot\tilde c_t$ | Adds retained and new content. |
| Output | $o_t=\sigma(W_ou_t+b_o)$ | Controls exposed memory. |
| Hidden update | $h_t=o_t\odot\tanh(c_t)$ | Returns a new state to subsequent computation. |

```text
old cell state --> [× forget] --> (+) --> new cell state --> next step
                                   ^          |
candidate -------> [× input] ------+          v
                                            tanh --> [× output] --> new hidden state
```

Here $\odot$ means elementwise multiplication. With old memory `0.5`, forget gate `0.8`, input gate `0.5`, and candidate `0.4`, new memory is `0.8×0.5 + 0.5×0.4 = 0.6`. The direct additive memory path helps retain information when the forget gate is near `1`. It mitigates vanishing gradients but does not guarantee indefinite memory.

### Q5(c) — Valid padding, same padding, and pooling hyperparameters [6 marks]

**VALID padding** adds no border and uses only filter windows that fit inside the input. **SAME padding** chooses a border to keep spatial dimensions with stride `1`; in the common SAME convention with stride `S`, the output size is $\lceil I/S\rceil$, not necessarily `I`.

For one spatial axis, with unit dilation, kernel `K`, total padding `P`, and input `I`, $O=\lfloor(I+P-K)/S\rfloor+1$.

| `5×5` input, `3×3` kernel | Padding | Output |
|---|---|---|
| VALID, stride `1` | None | `3×3` |
| SAME, stride `1` | One cell per side | `5×5` |
| SAME, stride `2` | One cell per side | `3×3` |

Some combinations of kernel size and stride need asymmetric padding. **Pooling hyperparameters:** reduction (max or average), window height/width, stride, and border handling or padding. Some implementations expose max-pool dilation or whether average pooling includes padded entries. A `2×2` window containing `1,3,2,4` gives max `4` or average `2.5`. Ordinary pooling learns no filter weights.

## Q6

### Q6(a) — CNN architecture with dimensions and diagram [6 marks]

A convolutional neural network exploits **local connectivity** and **weight sharing**. As the receptive field grows across layers, simple features such as edges can be combined into textures, parts, and object evidence.

```text
32×32×3 input
    --> 3×3 conv, 16 filters, SAME + ReLU --> 32×32×16
    --> 2×2 max pool, stride 2          --> 16×16×16
    --> 3×3 conv, 32 filters, SAME + ReLU --> 16×16×32
    --> 2×2 max pool, stride 2          --> 8×8×32
    --> global average pool             --> 32 features
    --> dense + softmax                 --> 10 class probabilities
```

Both convolutions use stride `1`. Each first-layer filter spans three channels, so the first layer has $(3\cdot3\cdot3+1)\cdot16=448$ learned coefficients including biases. Pooling compacts each map without learning new filters. The head computes class scores, and cross-entropy plus backpropagation trains the learned layers. In an encoder for segmentation, high-resolution feature maps are often retained or reused instead of reducing every map to a single value.

### Q6(b) — Recurrent neural network [6 marks]

An **RNN** processes an ordered sequence with shared weights and a hidden state carried between steps:

$$
h_t=\tanh(W_xx_t+W_hh_{t-1}+b_h),\qquad \hat y_t=g(W_yh_t+b_y).
$$

```text
       x1          x2          x3
       |           |           |
       v           v           v
h0 -->[cell 1]--h1->[cell 2]--h2->[cell 3]--> h3 --> final prediction
```

Each cell is the same computation; unrolling shows its reuse, not three independently trained networks. For review classification, the network reads one token at a time and predicts sentiment from the last state (**many-to-one**). For tagging, it can predict once per time step (**aligned many-to-many**). During **backpropagation through time**, gradients from the unrolled steps accumulate in the shared weights. Vanilla RNNs can struggle with long-range dependencies due to vanishing or exploding gradients, and time-dependent state updates limit parallel execution. Gated cells such as LSTM or GRU improve control of memory.

### Q6(c) — Gradient descent optimization with a worked example [6 marks]

Gradient descent seeks to minimize a differentiable objective by updating parameters in the negative gradient direction: $\theta_{t+1}=\theta_t-\eta\nabla J(\theta_t)$. Repeat this process until the loss stabilizes, the gradient is small enough, or an iteration limit is reached.

For $J(w)=(w-3)^2$, $J'(w)=2(w-3)$. Beginning at `0` with `η=0.25`:

| Step | Current value | Gradient | Next value | New loss |
|---:|---:|---:|---:|---:|
| 1 | 0 | -6 | 1.5 | 2.25 |
| 2 | 1.5 | -3 | 2.25 | 0.5625 |
| 3 | 2.25 | -1.5 | 2.625 | 0.140625 |
| 4 | 2.625 | -0.75 | 2.8125 | 0.03515625 |

The error halves each time, so `w` approaches `3`. If `η=1`, starting at `0` oscillates between `0` and `6` instead. Batch gradient descent uses all training examples per step, stochastic gradient descent in the strict sense uses one, and mini-batch descent uses a subset. In neural nets, backpropagation computes the gradient; the optimizer applies the update.

## Q7

### Q7(a) — Text preprocessing pipeline [6 marks]

```text
Raw text --> decode and clean --> normalize --> tokenize
         --> optionally filter and lemmatize --> tokens for downstream representation
```

| Stage | Example or decision |
|---|---|
| Decode and clean | Use a known encoding; remove HTML markup or boilerplate if it is not content. |
| Normalize | Standardize Unicode and whitespace. Lowercase only when case is unimportant. |
| Tokenize | Select word, subword, sentence, or character units. Handle punctuation and contractions explicitly. |
| Filter | Optionally drop punctuation or stop words that add no value; preserve terms such as `not` for sentiment. |
| Normalize words | Use stemming or POS-aware lemmatization when useful. `cats → cat`, `running → run`. |
| Prepare representation | Convert processed text into features such as counts, TF-IDF, or token IDs. |

For example, `<p>The cats were running!</p>` can become `[cat, run]` in a simple term-matching pipeline. For a pretrained model, use its prescribed tokenizer instead of blindly cleaning or normalizing. Learn data-dependent choices such as vocabulary or IDF on training data only.

### Q7(b) — Document representation [6 marks]

**Document representation** converts text into a form that a machine can compare or learn from. Each representation retains different information:

| Form | What it encodes | Trade-off |
|---|---|---|
| Binary term vector | Whether each token is present | Discards repeated occurrences. |
| Bag of words | Token counts in a fixed vocabulary | Interpretable but loses order. |
| N-grams | Adjacent tokens or characters as features | Captures local order but increases feature count. |
| TF-IDF | Frequency weighted by corpus rarity | Highlights informative terms; sparse and primarily lexical. |
| Dense embedding | Learned vector for a whole document | Can capture similarity of meaning; less transparent. |

For vocabulary `[deep, learning, data]`, `deep learning learning` is `[1,2,0]` and `data learning` is `[0,1,1]`. On these two documents, using raw counts and unsmoothed $\mathrm{idf}(t)=\ln(N/\mathrm{df}(t))$, `learning` gets weight `0` while the other terms get `ln 2`. The resulting TF-IDF vectors are $[\ln 2,0,0]$ and $[0,0,\ln 2]$. Smoothed definitions can give different weights. Use one vocabulary and weighting scheme for every document to support retrieval, clustering, or classification.

### Q7(c) — Practical uses of feature extraction [5 marks]

Feature extraction turns raw data into measurements that capture useful properties for a task, sometimes with fewer dimensions or less noise.

| Application | Example feature | How it helps |
|---|---|---|
| Search | TF-IDF or document embeddings | Rank by keywords or semantic relevance. |
| Spam detection | Character n-grams | Match common fragments even under spelling variation. |
| Image classification | CNN feature maps | Represent edges, textures, and objects beyond raw pixel values. |
| Speech recognition | Log-mel features or MFCCs | Summarize spectral information over short windows. |
| Fault monitoring | RMS vibration and spectral peaks | Detect changes in equipment behavior. |

For example, a spectral peak can make a repeated vibration frequency more visible than individual amplitude readings. Features must preserve the information that matters: averaging a sensor window can erase a brief transient fault.

## Q8

### Q8(a) — Text similarity measures; cosine and Jaccard [6 marks]

Measures include cosine, Jaccard, Dice, Euclidean and Manhattan distances on feature vectors, edit distance on strings, and semantic comparisons on embeddings. Use lexical measures for literal overlap and edit distance for typos.

Compare `red red blue` and `red green`.

- **Cosine:** Use counts in vocabulary order `[red, blue, green]`, so $x=(2,1,0)$ and $y=(1,0,1)$. Their similarity is $x\cdot y/(\|x\|_2\|y\|_2)=2/\sqrt{10}\approx0.632$. It compares directions and is unchanged by positive scaling of a whole vector. It is undefined when either vector is zero.
- **Jaccard:** Use unique-token sets `{red,blue}` and `{red,green}`. Intersection size is `1`; union size is `3`. The similarity is $|A\cap B|/|A\cup B|=1/3$. It ignores repetitions, is `1` for identical nonempty sets, and is `0` for disjoint nonempty sets.

The values differ because cosine uses weighted occurrences while Jaccard uses membership only. Always specify representation before calculating similarity.

### Q8(b) — Feature selection methods [6 marks]

**Feature selection** keeps useful original columns and discards others; unlike feature extraction, it does not replace them with latent coordinates. A smaller vocabulary can improve speed and interpretation, but indiscriminate removal can discard rare informative terms.

| Family | How it works | Example and trade-off |
|---|---|---|
| **Filter** | Scores columns without repeatedly fitting the downstream model. | Document-frequency thresholds remove rare terms; chi-square or mutual information can rank terms by association with class labels. Fast but can miss feature interactions. |
| **Wrapper** | Fits a model on candidate subsets and chooses based on validation performance. | Forward selection adds the feature giving the best score; recursive feature elimination removes weak features and refits. Accounts for the model but costs more. |
| **Embedded** | Feature choice arises from fitting the model itself. | An L1-regularized linear classifier drives some coefficients to zero. Selection depends on model choice and regularization strength. |

**Example:** For billing versus shipping tickets, a chi-square filter might retain `invoice` and `tracking` while dropping `hello`. If two terms are useful together but weak individually, a filter may miss that interaction. Fit the selector within each training fold when validating a pipeline; doing it before the split leaks information.

### Q8(c) — Tokenization with an example [5 marks]

**Tokenization** splits a text string into units for analysis. Units can be sentences, words, punctuation, subwords, or characters.

| Strategy for `NLP is fun, isn't it? Yes!` | Output |
|---|---|
| Sentence | `["NLP is fun, isn't it?", "Yes!"]` |
| Whitespace | `["NLP", "is", "fun,", "isn't", "it?", "Yes!"]` |
| Word and punctuation, keeping contractions together | `["NLP", "is", "fun", ",", "isn't", "it", "?", "Yes", "!"]` |
| Alternative contraction policy | Split `isn't` into `is` and `n't`; keep the other word/punctuation tokens. |

A subword vocabulary might split `unhappiness` into `un`, `happi`, and `ness`; the exact pieces are tokenizer-dependent. Tokenization controls how text is counted or mapped to IDs. Simple whitespace splitting leaves punctuation attached and struggles with languages without spaces at word boundaries. Select a language- and task-appropriate tokenizer, and use the exact expected tokenizer for pretrained models.
