# Machine Learning and Data Science — PE2474 detailed answers

[Question paper](./PE2474.pdf) · Paper code [6584]-456 · Course 410501 · 70 marks

Question headings are paraphrased. Both sides of every OR are answered. Examples are illustrative.

| Exam choice | Topics |
|---|---|
| [Q1](#q1) or [Q2](#q2) | Dendrograms, kNN, clustering, agglomerative clustering, K-means |
| [Q3](#q3) or [Q4](#q4) | Activation functions, perceptrons, neural networks, backpropagation, delta rule, MLPs |
| [Q5](#q5) or [Q6](#q6) | LSTM, gradient descent, CNN architecture, recursive and recurrent networks |
| [Q7](#q7) or [Q8](#q8) | Text preprocessing, topic modelling, tokenization, feature engineering, document representation, similarity |

## Q1

### Q1(a) — Using a dendrogram to choose a cluster count [8 marks]

A **dendrogram** displays the hierarchy created by a hierarchical clustering method. Its leaves represent observations; joins represent merges (agglomerative) or splits (divisive). The vertical coordinate of a join records the linkage distance or split criterion. The left-to-right placement of leaves is for display, not a measure of distance.

```text
Merge height
  8          +-------------------+
             |                   |
  4 ---------|-------------------|------ cut at 4
             |                   |
  1       +--+--+             +--+--+
          |     |             |     |
  0       A     B             C     D
```

In the diagram, `A,B` merge at height `1`, and `C,D` merge at height `2`. The two groups merge at `8`. A horizontal cut at `4` crosses **two branches**, giving `{A,B}` and `{C,D}`. A cut at `1.5` crosses three branches, producing `{A,B}`, `{C}`, `{D}`. A cut above `8` gives one cluster.

To choose a useful count:

1. Plot the merge heights and identify a **large vertical gap** in which no merges occur.
2. Select a cut inside that gap, then count the branches it crosses.
3. Inspect the resulting groups using domain knowledge, stability across samples, and—where applicable—an internal score such as silhouette.
4. Remember that the tree and recommended cut depend on the input scaling, distance, and linkage rule.

A large gap suggests the method only combines substantially different groups at a higher cost; it is a heuristic, not proof of the objectively correct number. For example, cutting just below height `8` preserves two natural pairs, whereas cutting above it combines those pairs.

### Q1(b) — k-nearest neighbors (kNN) with an example [9 marks]

**k-nearest neighbors (kNN)** is a supervised, instance-based method. It stores labelled examples and predicts a new sample using the labels or values of the closest stored examples. Most work occurs at prediction time, so kNN is also called a **lazy learner**.

1. Select the number of neighbors `k` and a distance measure. For numeric vectors a common choice is Euclidean distance:
   $$
   d(x,z)=\sqrt{\sum_{r=1}^d(x_r-z_r)^2}.
   $$
2. Calculate the query's distance to each training example.
3. Sort by distance and select the `k` closest. Decide how to resolve equal-distance ties consistently.
4. **Classification:** majority vote, optionally weighting closer neighbors more. **Regression:** average neighbor targets, optionally distance-weighted.

**Worked classification:** classify query `(3,2)` for `k=3`.

| Training example | Label | Distance to query |
|---|---|---:|
| `(2,2)` | Red | `1` |
| `(3,4)` | Blue | `2` |
| `(1,3)` | Red | `√5 ≈ 2.236` |
| `(6,2)` | Blue | `3` |
| `(5,5)` | Blue | `√13 ≈ 3.606` |

The three nearest labels are Red, Blue, Red, so the prediction is **Red**. For regression, if those neighbors' targets were `10`, `16`, and `13`, the ordinary kNN prediction would be `(10+16+13)/3=13`.

| Choice | Typical consequence |
|---|---|
| Very small `k` | Flexible boundary but sensitive to a mislabeled point or noise. |
| Very large `k` | Smoother boundary but can wash out local or minority-class structure. |
| Unscaled features | Features with large numeric ranges can dominate the distance. |
| Distance-weighted votes | Nearby examples have more influence, but weights need sensible handling when a distance is zero. |

Choose `k`, metric, and any weighting using validation data. Fit scaling on the training data and reuse it for validation, test, and future queries. Brute-force prediction costs about `O(nd)` per query for `n` examples with `d` features; a spatial index can help in some low-dimensional settings, but high-dimensional data often limits its usefulness.

## Q2

### Q2(a) — Clustering and agglomerative hierarchical clustering [8 marks]

**Clustering** groups observations so that points in a group are similar under a chosen feature representation and distance or objective. In unsupervised clustering the training examples have no supplied class labels. Results depend on feature scaling, the similarity measure, and the algorithm: a cluster is not automatically a real-world category.

**Agglomerative hierarchical clustering** is a bottom-up method:

1. Start with one cluster per observation.
2. Compute pairwise distances between clusters.
3. Merge the closest two clusters using a selected **linkage**.
4. Update distances to the new cluster and repeat until all observations form one cluster or the desired number of clusters is reached.
5. Represent the merge history as a dendrogram; make a flat partition by cutting it at a chosen height.

**Linkage choices:**

| Linkage | Distance between clusters `A` and `B` |
|---|---|
| Single | Minimum pairwise distance. Can trace non-convex groups, but can chain through bridges. |
| Complete | Maximum pairwise distance. Encourages compact groups; may be affected by far-apart members. |
| Average | Mean of all cross-cluster pair distances. |
| Ward | Increase in within-cluster sum of squares upon merging; commonly used with Euclidean distance. |

**Example:** For one-dimensional points `1,2,9,11`, Euclidean single linkage merges `{1}` with `{2}` at `1`; `{9}` with `{11}` at `2`; then the two resulting clusters at `7` (nearest pair `2,9`).

```text
height 7        +-------------------+
                |                   |
height 2        |              +----+----+
                |              |         |
height 1   +----+----+         9         11
           |         |
           1         2
```

Cutting at height `4` returns `{1,2}` and `{9,11}`. Unlike a partitional method that returns one chosen `K`-way grouping, a hierarchy preserves multiple nested grouping levels. A different linkage or data scale may produce a different tree.

### Q2(b) — K-means algorithm in detail [9 marks]

**K-means** partitions numeric observations into a chosen number `K` of clusters. It seeks centroids $\mu_j$ minimizing the within-cluster sum of squared Euclidean distances:

$$
J=\sum_{j=1}^K\sum_{x\in C_j}\|x-\mu_j\|_2^2.
$$

For fixed clusters, the mean minimizes squared error; for fixed centroids, assigning every observation to its closest center minimizes the assignment cost.

**Algorithm**

1. Choose `K` and initialize the centroids (e.g., k-means++ or a random selection of points).
2. **Assignment:** give every point the label of its nearest centroid. Define how to break ties.
3. **Update:** recompute each centroid as the arithmetic mean of its members.
4. Repeat assignment and update until cluster membership/centroids stop changing or a preset iteration limit is reached.
5. If a cluster becomes empty, reinitialize it, for example to a point with large current error.

**Worked example:** Use data `1,2,3,8,9,10`, `K=2`, initial centers `1,3`, and assign exact ties to the lower center.

| Iteration | Centers used | Groups after assignment | New centers |
|---:|---|---|---|
| 1 | `1`, `3` | `{1,2}`, `{3,8,9,10}` | `1.5`, `7.5` |
| 2 | `1.5`, `7.5` | `{1,2,3}`, `{8,9,10}` | `2`, `9` |
| 3 | `2`, `9` | `{1,2,3}`, `{8,9,10}` | Unchanged |

The nearest-center boundary first lies at `2`; the tie rule puts point `2` with center `1`. After the first update the boundary is `4.5`, so `3` moves to the first group. Final SSE is $(1^2+0^2+1^2)+(0^2+0^2+1^2)=4$.

K-means is efficient and works well for compact, roughly spherical groups, but is sensitive to initialization, outliers, and feature scale. It can converge to a local solution, not necessarily the global minimum. Use scaled features where appropriate, multiple restarts, and a defensible way to select `K` (validation, silhouette, or domain constraints).

## Q3

### Q3(a) — Activation functions and their types [9 marks]

An artificial neuron forms preactivation $z=w^\top x+b$ and produces $a=f(z)$. An **activation function** shapes that response. Hidden-layer activations introduce nonlinearity: without a nonlinear operation, any number of stacked affine layers is still just an affine mapping. A useful activation also has a derivative that permits gradient-based training.

| Function | Definition / range | Typical use and consideration |
|---|---|---|
| Binary step | $f(z)=1$ if $z\ge0$, otherwise `0` | Classic threshold perceptron; derivative is zero almost everywhere, so it is not suitable for standard backpropagation. |
| Linear | $f(z)=z$ | Regression output when no bounded range is required; stacked linear layers add no nonlinear power. |
| Sigmoid | $\sigma(z)=1/(1+e^{-z})$, range `(0,1)` | Binary probability or gate. It can saturate for large positive/negative inputs. |
| Tanh | $\tanh(z)$, range `(-1,1)` | Zero-centered hidden/state activation, but also saturates. |
| ReLU | $\max(0,z)$, range `[0,∞)` | Common hidden activation; simple and does not saturate on the positive side, but a unit stuck on negative inputs has zero gradient. |
| Leaky ReLU | $z$ if $z\ge0$, else $\alpha z$ | Retains a small negative-side gradient. |
| Softmax | $p_i=e^{z_i}/\sum_j e^{z_j}$ | Produces mutually exclusive class probabilities that sum to `1`. |

**Examples:** ReLU maps `[-2,0,3]` to `[0,0,3]`. For two logits $(\ln2,0)$, softmax gives `(2/3,1/3)`. Use a sigmoid for one binary probability; for multi-label classification use independent sigmoids because several labels may be true simultaneously. The activation and loss should match the output task.

### Q3(b) — Perceptron and its training [8 marks]

A **perceptron** is a linear binary classifier that computes $z=w^\top x+b$ and outputs `1` when $z\ge0`, otherwise `0`. The decision boundary is the hyperplane $w^\top x+b=0$.

**Perceptron learning rule**

1. Initialize weights and bias; choose learning rate $\eta>0$.
2. Present a labelled example $(x,y)$ and compute prediction $\hat y$.
3. Compute error $e=y-\hat y$.
4. Update $w\gets w+\eta ex$ and $b\gets b+\eta e$. If prediction is right, `e=0` and no update occurs.
5. Repeat passes through the training examples until an entire pass has no mistakes or an epoch limit is reached.

**Worked example — OR gate:** Let `η=1`, start `w=(0,0), b=0`, and present `(0,0),(0,1),(1,0),(1,1)` in each epoch. Only errors/updates are shown.

| Epoch | Input | Target | Prediction before update | New `(w₁,w₂;b)` |
|---:|---|---:|---:|---|
| 1 | `(0,0)` | 0 | 1 | `(0,0;−1)` |
| 1 | `(0,1)` | 1 | 0 | `(0,1;0)` |
| 2 | `(0,0)` | 0 | 1 | `(0,1;−1)` |
| 2 | `(1,0)` | 1 | 0 | `(1,1;0)` |
| 3 | `(0,0)` | 0 | 1 | `(1,1;−1)` |

Epoch 4 has no errors. Final scores are `−1,0,0,1`; with the `z≥0` threshold they give OR predictions `0,1,1,1`. For linearly separable data, the standard perceptron converges after finitely many mistakes. A single perceptron cannot learn XOR, because no straight decision boundary separates the XOR classes.

## Q4

### Q4(a) — Neural network and backpropagation [9 marks]

An **artificial neural network (ANN)** is a parameterized collection of connected computational units. Each neuron applies a weighted sum and an activation; layers transform inputs into internal representations and then outputs. Weights and biases are **parameters** learned from examples.

```text
Input x --> hidden layer --> hidden layer --> output
                 |                               |
                 +--- forward activations ------> loss against target
                                                  |
       weight/bias gradients <-- backpropagation-+
                    |
                    v
               optimizer update --> repeat
```

**Backpropagation** computes gradients of a loss with respect to network parameters by the chain rule.

1. Initialize parameters and choose a loss, optimizer, learning rate, and batch scheme.
2. **Forward pass:** $z^{(l)}=W^{(l)}a^{(l-1)}+b^{(l)}$, $a^{(l)}=f^{(l)}(z^{(l)})$.
3. Compute loss, e.g., $\mathcal L=\frac12\|\hat y-y\|_2^2$.
4. For this squared loss and elementwise output activation, output error is $\delta^{(L)}=(\hat y-y)\odot f'^{(L)}(z^{(L)})$.
5. Propagate toward earlier layers: $\delta^{(l)}=((W^{(l+1)})^\top\delta^{(l+1)})\odot f'^{(l)}(z^{(l)})$.
6. Gradients are $\partial\mathcal L/\partial W^{(l)}=\delta^{(l)}(a^{(l-1)})^\top$ and $\partial\mathcal L/\partial b^{(l)}=\delta^{(l)}$.
7. An optimizer such as gradient descent updates parameters; iterate over examples/batches and epochs.

**Scalar example:** Let $\hat y=wx$, `x=2`, `w=1`, and target `y=3`. With $\mathcal L=(\hat y-y)^2/2$, prediction is `2`, loss `0.5`, and gradient is $(2-3)\cdot2=-2$. Gradient descent at rate `0.1` changes `w` to `1.2`. The negative gradient means increasing `w` moves this prediction toward its target.

### Q4(b) — Generalized delta rule and multilayer perceptron [8 marks]

The paper asks for two concepts under one 8-mark question; both are covered below.

#### (i) Generalized delta learning rule

The **generalized delta rule** applies gradient-based error correction to multilayer networks. It propagates error signals from output neurons into hidden neurons. For squared error $\mathcal L=\frac12\sum_j(t_j-a_j)^2$, define $\delta_j=-\partial\mathcal L/\partial z_j$ so the updates below use plus signs.

| Neuron | Delta (negative loss derivative) |
|---|---|
| Output | $\delta_j=(t_j-a_j)f'_j(z_j)$ |
| Hidden | $\delta_j=f'_j(z_j)\sum_k w_{kj}\delta_k$, summing next-layer units `k` fed by unit `j` |

For a connection from neuron `i` to `j`, update $w_{ji}\gets w_{ji}+\eta\delta_j a_i$ and bias $b_j\gets b_j+\eta\delta_j$. Compute deltas with the original weights before updating them. For a sigmoid unit, $f'(z)=a(1-a)$.

**Example:** Use a one-input, one-hidden, one-output sigmoid network. Let `x=1`, hidden and output weights/biases all `0`, target `1`, and rate `0.1`. Both activations are `0.5`. Then $\delta_o=(1-0.5)(0.25)=0.125$ and $\delta_h=0.25(0)(0.125)=0$. Thus the output weight changes by `0.1×0.125×0.5=0.00625`, its bias by `0.0125`, and the input-to-hidden parameters do not change on this example because the old output weight was zero.

If delta is instead defined as the **positive** loss derivative $\partial\mathcal L/\partial z$, subtract the rate-scaled gradient. The two sign conventions describe the same gradient descent. This rule is the backpropagation chain rule expressed as neuron-level updates.

#### (ii) Multilayer perceptron

A **multilayer perceptron (MLP)** is a feedforward ANN with an input layer, one or more hidden layers, and an output layer. In a fully connected layer every unit receives activations from the preceding layer:

$$
a^{(l)}=f^{(l)}(W^{(l)}a^{(l-1)}+b^{(l)}).
$$

```text
features --> [input] --> [hidden layer 1] --> [hidden layer 2] --> [output]
                           weights +            weights +           task head
                           activation           activation
```

**Operation and training**

1. Provide a feature vector at the input.
2. Each dense layer computes weighted sums, adds biases, and applies an activation (e.g., ReLU).
3. The output head produces values suitable for the task: linear for ordinary regression, sigmoid for binary classification, or softmax for mutually exclusive classes.
4. Calculate prediction loss, backpropagate gradients, and use an optimizer to update weights and biases.

Nonlinear hidden activations allow the MLP to represent functions beyond a linear separator. For example, a small MLP can learn XOR even though a single perceptron cannot. Dense layers are flexible for fixed-size feature vectors and tabular data, but can have many parameters, lack built-in spatial/temporal structure, and overfit when capacity is high relative to data.

## Q5

### Q5(a) — Long Short-Term Memory (LSTM), with an example [9 marks]

An **LSTM** is a gated recurrent unit designed to control information retained across sequence steps. It maintains a **cell state** $c_t$ for longer-term information and a **hidden state** $h_t$ for the current output/state. At time `t`, let $u_t=[h_{t-1},x_t]$ combine the previous hidden state and current input.

| Component | Equation | Purpose |
|---|---|---|
| Forget gate | $f_t=\sigma(W_fu_t+b_f)$ | Scales how much of $c_{t-1}$ to retain. |
| Input gate | $i_t=\sigma(W_iu_t+b_i)$ | Scales how much candidate content to write. |
| Candidate | $\tilde c_t=\tanh(W_cu_t+b_c)$ | Proposes new memory content. |
| Cell update | $c_t=f_t\odot c_{t-1}+i_t\odot\tilde c_t$ | Combines retained old memory with gated new content. |
| Output gate | $o_t=\sigma(W_ou_t+b_o)$ | Controls how much memory to expose. |
| Hidden state | $h_t=o_t\odot\tanh(c_t)$ | Exposes current state to next time step or output head. |

```text
                           gates/candidate computed from [h(t−1), x(t)]
                                |          |             |
c(t−1) --> [multiply by f] ----+----> (+) --> c(t) --> tanh --> [multiply by o] --> h(t)
                                      ^                           (output)
candidate c~(t) --> [multiply by i] --+
```

All gate multiplications are elementwise; sigmoid values lie between `0` and `1`. When a gate value is near zero it suppresses that component; near one it passes it through.

**Scalar illustration:** Let old cell state be `0.8`, forget gate `0.75`, input gate `0.5`, and candidate `0.2`. Then $c_t=0.75(0.8)+0.5(0.2)=0.7$. With output gate `0.6`, $h_t=0.6\tanh(0.7)\approx0.363$. This illustrates controlled retention and exposure, not a full trained network calculation.

**Sequence example:** In “The package arrived three days late, although the message is short,” remembering `late` while processing later tokens may help classify the review as negative. The LSTM gates learn when to retain or revise relevant state. Its additive cell-state path can improve gradient flow over time, but does not guarantee remembering every distant detail. Training typically unrolls the LSTM across sequence steps and applies backpropagation through time.

### Q5(b) — Gradient descent optimization in depth [9 marks]

**Gradient descent** minimizes a differentiable objective by updating parameters in the direction opposite to the gradient:

$$
\theta_{t+1}=\theta_t-\eta\nabla_\theta J(\theta_t),
$$

where `θ` denotes parameters, `J` the objective, and `η>0` the learning rate.

**Procedure**

1. Initialize parameters and choose an objective/loss.
2. Evaluate predictions and the objective at current parameters.
3. Compute gradients, often by backpropagation in a neural network.
4. Update parameters using the chosen optimizer and learning rate.
5. Repeat until a stopping rule, such as a validation plateau, small gradient, or iteration limit.

**Worked example:** Minimize $J(w)=(w-3)^2$ from `w=0`, with $\eta=0.25$. Since $J'(w)=2(w-3)$:

| Step | Current `w` | Gradient | Updated `w` | $J(w_{\rm updated})$ |
|---:|---:|---:|---:|---:|
| 1 | `0` | `−6` | `1.5` | `2.25` |
| 2 | `1.5` | `−3` | `2.25` | `0.5625` |
| 3 | `2.25` | `−1.5` | `2.625` | `0.140625` |
| 4 | `2.625` | `−0.75` | `2.8125` | `0.03515625` |

The minimum is at `w=3`; steps approach it. The learning rate affects stability:

| Rate behavior | Result |
|---|---|
| Too small | Slow improvement; may not reach a good solution within the compute budget. |
| Suitable | Consistent progress toward a low-loss region. |
| Too large | Overshooting, oscillation, or divergence. For this quadratic, `η=1` from `0` alternates between `0` and `6`. |

**Variants:** Batch gradient descent uses the full dataset per step; stochastic gradient descent uses one example (noisy updates); mini-batch gradient descent uses a small batch and is common for neural networks. Momentum accumulates a smoothed direction. Adaptive optimizers such as Adam scale updates using moving estimates of gradients and squared gradients. These variants alter the update rule, not the role of backpropagation: backprop still computes derivatives.

Training loss and validation loss help distinguish optimization progress from overfitting. Learning-rate schedules, input scaling, appropriate batch sizes, and explicit stopping criteria are practical essentials. For non-convex neural-network objectives, ordinary gradient descent generally guarantees neither a global minimum nor an identical result from every initialization.

## Q6

### Q6(a) — CNN algorithm and architecture [9 marks]

A **convolutional neural network (CNN)** learns local patterns using filters whose weights are reused at multiple image locations. Stacked layers build a hierarchy: simple edges and textures can be combined into parts and object-level features.

```text
32×32×3 input
    --> 3×3 convolution, 16 filters, SAME + ReLU --> 32×32×16
    --> 2×2 max pooling, stride 2                 --> 16×16×16
    --> 3×3 convolution, 32 filters, SAME + ReLU   --> 16×16×32
    --> 2×2 max pooling, stride 2                 --> 8×8×32
    --> global average pooling                    --> 32 values
    --> dense output + softmax                    --> 10 class probabilities
```

**Layer operation**

- **Convolution:** Each filter slides over local input patches; a standard filter spans all incoming channels. `F` filters produce `F` output feature maps.
- **Activation:** ReLU, $\max(0,z)$, adds nonlinearity.
- **Pooling:** Max or average aggregates local neighborhoods, usually reducing spatial dimensions.
- **Classifier:** Global pooling or flattening produces a vector; dense output units produce scores. Softmax gives normalized probabilities for mutually exclusive classes.

**Training algorithm:** Initialize parameters; feed image batches forward; compute a task loss (e.g., cross-entropy); backpropagate gradients through the classifier, pooling, activations, and convolution; update parameters with an optimizer; validate and repeat over epochs. For example, a first convolution above has $16(3\cdot3\cdot3+1)=448$ learned coefficients including biases. The same 3×3 filter is reused spatially, rather than learning separate weights at each location.

For segmentation, retain spatial feature maps and use a pixel-level output head; a single global class score is not enough. For small objects, avoid downsampling too aggressively before the network can capture them.

### Q6(b) — Recursive neural networks and recurrent neural networks [9 marks]

Both use shared computations, but apply them along different structures:

| Property | Recursive neural network | Recurrent neural network |
|---|---|---|
| Structure | Tree or hierarchy | Ordered sequence |
| Composition | Parent combines child representations | State combines current input and previous state |
| Shared operation | Same composition function at internal nodes | Same recurrent cell at each time step |
| Example | Phrase sentiment following a parse tree | Word-level sentiment or sequence tagging |

**Recursive network:** Give leaf words embeddings and apply a shared composition function bottom-up:

$$
h_p=\tanh(W_Lh_L+W_Rh_R+b).
$$

```text
          h("not very good") --> sentiment
             /           \
          e("not")     h("very good")
                         /       \
                      e("very") e("good")
```

The tree structure makes phrase composition explicit; gradients propagate back through the tree. It requires a tree or other hierarchical structure, and different tree shapes complicate batching.

**Recurrent network:** For token `x_t`, update $h_t=\tanh(W_xx_t+W_hh_{t-1}+b)$ and optionally predict $\hat y_t=g(W_yh_t+b_y)$.

```text
x1 --> [cell] --> h1 ; x2 + h1 --> [cell] --> h2 ; x3 + h2 --> [cell] --> h3
                                  (same learned recurrent cell at every step)
```

For “I enjoyed the film,” a many-to-one network reads each token and predicts one sentiment from its final or pooled states. For part-of-speech tagging, an aligned many-to-many network predicts a tag at each step. An encoder–decoder can produce a target sequence of different length. Vanilla RNNs can have vanishing/exploding gradients over long sequences; LSTM and GRU cells use gates to improve memory control. RNNs share parameters over time but state dependencies limit parallel execution across steps.

## Q7

### Q7(a) — Text preprocessing with a suitable example [9 marks]

**Text preprocessing** converts raw text into consistent units and features for retrieval, classification, or analysis. The exact operations depend on language and task; preprocessing should preserve meaningful information.

```text
Raw document --> decode / clean --> normalize --> tokenize
       --> optional filtering / stemming / lemmatization
       --> numerical representation --> model or search
```

| Stage | Example |
|---|---|
| Decode and clean | Remove irrelevant markup: `<p>The cats were running!</p>` → `The cats were running!`. |
| Normalize | Standardize Unicode and repeated whitespace. Lowercase only if case is unimportant. |
| Tokenize | `[The, cats, were, running, !]`, using explicit rules for punctuation and contractions. |
| Filter | Optionally remove uninformative tokens, but do not remove `not` for sentiment. |
| Normalize forms | Stemming or lemmatization can map `cats → cat` and `running → run`. |
| Vectorize | With vocabulary `[cat,dog,run]`, the processed document maps to count vector `[1,0,1]`. |

A useful end-to-end example is a review classifier: clean HTML, tokenize with the selected language/model tokenizer, keep negations, optionally normalize word forms, and vectorize with a training-fitted vocabulary or use a pretrained model's expected tokenization. Fit the vocabulary, IDF, and data-dependent feature selection on training documents only; reuse the fitted pipeline for validation/test documents. Otherwise information can leak across the evaluation split. For multilingual text or pretrained encoders, follow their language and tokenizer requirements rather than assuming whitespace-separated English words.

### Q7(b) — Topic-modelling algorithms in detail [9 marks]

**Topic modelling** is an unsupervised family of methods for discovering recurring word-use patterns in a document collection. A topic is often interpreted from its high-probability words. Standard models learn a word distribution for each topic and a topic mixture for each document. “Sports” or “politics” are human interpretations, not labels intrinsically generated by the model.

#### Latent Dirichlet Allocation (LDA)

LDA is a generative probabilistic model. Choose topic count `K` and priors `α` (document-topic mixture) and `β` (topic-word mixture).

1. For each topic `k`, draw word probabilities $\phi_k\sim\operatorname{Dirichlet}(\beta)$.
2. For each document `d`, draw topic proportions $\theta_d\sim\operatorname{Dirichlet}(\alpha)$.
3. For each word position `n`, draw a topic $z_{dn}\sim\operatorname{Categorical}(\theta_d)$, then draw observed word $w_{dn}\sim\operatorname{Categorical}(\phi_{z_{dn}})$.
4. In a corpus, observed words are known and the topic assignments, mixtures, and word distributions are hidden; infer them approximately.

```text
α --> document mixture θd --> per-word topic zdn --+
                                                    v
β --> each topic's word distribution φk -------> observed word wdn
```

**Example:** A learned topic might put high probability on `match`, `team`, and `goal`; another on `market`, `stock`, and `trade`. A document about the economics of a football club might be inferred as a mixture of the two, such as `70%` sports and `30%` finance. The percentages are inferred model proportions, not true human categories.

#### Inference and related algorithms

- **Collapsed Gibbs sampling:** Repeatedly resample a token's topic from its conditional probability given other assignments and observed word counts. Topic-word and document-topic counts inform the conditional. After iterations, counts estimate $\phi$ and $\theta$. It is intuitive but stochastic and can require many iterations.
- **Variational inference:** Approximate the posterior with a tractable distribution and iteratively optimize its parameters to tighten a lower bound on data likelihood. It is often efficient for larger data, but the result depends on the approximation and optimization.
- **Non-negative matrix factorization (NMF):** Factorize a nonnegative document-term matrix approximately as $X\approx WH$, where factors indicate document-topic strengths and topic-term weights. It is an alternative matrix-factorization approach, not the same probabilistic generative model as LDA.
- **Latent semantic analysis (LSA):** Use truncated singular value decomposition of a term-document matrix to find lower-dimensional co-occurrence structure. Its components can capture relationships but are not necessarily nonnegative probability distributions.

Choose topic number and preprocessing with care, and inspect top words plus representative documents. LDA's bag-of-words assumption ignores order; short documents may provide little evidence for a stable topic mixture. Topics can change with vocabulary, priors, number of topics, and random initialization; coherence and domain usefulness matter in addition to likelihood.

## Q8

### Q8(a) — Tokenization, feature selection, and feature extraction [9 marks]

The paper groups tokenization and feature selection/extraction into one question. The two parts below explain both concepts and how they work together in a text pipeline.

#### (i) Tokenization

**Tokenization** splits text into units that a program can process. A token can be a sentence, word, punctuation mark, subword, or character. The appropriate choice depends on the language and downstream model.

For `NLP is fun, isn't it? Yes!`:

| Method | Illustrative result |
|---|---|
| Sentence | `["NLP is fun, isn't it?", "Yes!"]` |
| Whitespace | `["NLP","is","fun,","isn't","it?","Yes!"]` |
| Word + punctuation | `["NLP","is","fun",",","isn't","it","?","Yes","!"]` |
| Alternative contraction policy | Split `isn't` into `is` and `n't`. |

A subword tokenizer might represent `unhappiness` as `un`, `happi`, `ness`; exact pieces depend on its learned vocabulary and segmentation algorithm. Tokenization controls the vocabulary and numeric inputs to a model. Whitespace splitting is easy but leaves punctuation attached and is inadequate for many writing systems. Handle numbers, abbreviations, emoji, contractions, and language-specific conventions deliberately. For a pretrained model, use its exact tokenizer and normalization rules.

#### (ii) Feature selection and feature extraction

**Feature selection** keeps a subset of existing variables; **feature extraction** creates a representation from the inputs, often combining variables or transforming them into a new space. Text vectorization (e.g., TF-IDF) is commonly called feature extraction even when it creates many sparse word columns.

| Family | Method | Strength and limitation |
|---|---|---|
| Filter selection | Document frequency, chi-square, mutual information | Fast and model-independent; may miss interactions. |
| Wrapper selection | Forward selection or recursive feature elimination with validation | Uses a model score but costs more and can overfit validation if misused. |
| Embedded selection | L1-regularized linear model sets some coefficients to zero | Selection occurs during model training; depends on regularization/model. |
| Extraction | N-grams, TF-IDF, pretrained embeddings, truncated SVD/PCA | Transforms text into features; latent dimensions may be hard to interpret. |

**Example:** For billing versus shipping tickets, extract TF-IDF from text, then use chi-square on training labels to keep terms such as `invoice` and `tracking`. Alternatively, use truncated SVD to reduce a large sparse vocabulary to a smaller set of continuous coordinates. Selection retains word names; the extracted SVD coordinates are mixtures of terms. Fit feature-selection scores and vocabulary on training data only to prevent leakage.

### Q8(b) — Document representation and text-similarity measures [9 marks]

A **document representation** maps text into a vector or structure that a computer can compare. Common representations:

| Representation | Example / trade-off |
|---|---|
| Binary bag of words | One for each present term; ignores repeated occurrences and order. |
| Count vector | Counts terms; preserves frequency, not order. |
| N-grams | Adds local word/character order such as `not good`, but grows vocabulary. |
| TF-IDF | Weights terms by frequency in a document and rarity across the corpus; still lexical and sparse. |
| Dense embedding | Learned vector can capture semantic relatedness; dimensions are less directly interpretable. |

Suppose vocabulary is `[data,mining,science]`: `data data mining` has count vector `(2,1,0)` and `data science` has `(1,0,1)`. Fit a shared vocabulary and weighting rule for both documents before comparing them.

**Similarity measures** include cosine, Jaccard, Dice, Euclidean/Manhattan distance, and Levenshtein edit distance. For example, cosine and Jaccard on those documents:

- **Cosine similarity** compares vector direction:
  $$
  \operatorname{cos}(x,y)=\frac{x\cdot y}{\|x\|_2\|y\|_2}
  =\frac{2}{\sqrt5\sqrt2}=\frac2{\sqrt{10}}\approx0.632.
  $$
  It accounts for counts or TF-IDF weights and is unchanged by multiplying a vector by a positive constant. It is undefined when either vector is zero.
- **Jaccard similarity** uses unique-term sets. Here `A={data,mining}` and `B={data,science}`, so
  $$
  J(A,B)=\frac{|A\cap B|}{|A\cup B|}=\frac13\approx0.333.
  $$
  It ignores repeated words, scores `1` for identical nonempty sets, and `0` for disjoint nonempty sets.

Cosine is useful for ranking weighted document vectors; Jaccard is useful for sets such as shingles/tags. Edit distance instead counts character insertions, deletions, and substitutions and is suited to short strings or spelling variants. Select a representation and metric together: similarity values are meaningful only in context of how documents were encoded.
