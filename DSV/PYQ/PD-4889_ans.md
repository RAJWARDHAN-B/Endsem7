# Machine Learning and Data Science — PD-4889 detailed answers

[Question paper](./PD-4889.pdf) · Paper code [6404]-446 · Course 410501 · 70 marks

Question headings are paraphrased. Both sides of every OR are answered. Examples are illustrative.

| Exam choice | Topics |
|---|---|
| [Q1](#q1) or [Q2](#q2) | DBSCAN, kNN, hierarchical clustering, K-means |
| [Q3](#q3) or [Q4](#q4) | Neural networks, training, biological neurons, generalized delta rule |
| [Q5](#q5) or [Q6](#q6) | CNN padding, applications, design, architecture, convolution |
| [Q7](#q7) or [Q8](#q8) | Similarity, stemming, lemmatization, topics, text processing |

## Q1

### Q1(a) — DBSCAN: suitable data, parameters, and operation [9 marks]

**DBSCAN** (Density-Based Spatial Clustering of Applications with Noise) groups points in dense regions of a distance space. It is suitable when clusters may be non-convex (crescent-shaped, elongated, or connected by dense neighborhoods), when isolated points should be flagged as noise, and when the number of clusters is unknown. Applications include geographic observations and other low- or moderate-dimensional data with meaningful neighborhood distances.

| Setting | Meaning and effect |
|---|---|
| `eps` ($\varepsilon$) | Radius of each neighborhood, measured using the chosen distance. Too small fragments clusters and labels more points as noise; too large can merge separate groups. |
| `MinPts` (`min_samples`) | Minimum number of points in the neighborhood, including the point itself, required to make the point a **core**. Larger values impose a stricter local density condition. |
| Distance metric | Defines whether a point is within `eps`. Standardize numeric features where appropriate or use a spatial metric suited to the coordinate system. |

Points within `eps` of a core point that are not themselves core are **border points**. Points having neither status are **noise**. Two cores are connected if they are within `eps`; DBSCAN expands clusters by following chains of connected core points and adds neighboring border points. It does not expand through a non-core border point. A border point shared by two core components can be assigned according to processing order.

**Worked example:** Using absolute distance on `0,1,2,3,7,8,9,15`, set `eps=1.1` and `MinPts=3`.

| Point(s) | Neighborhood count(s), including self | Status |
|---|---|---|
| `1,2,8` | `3,3,3` | Core |
| `0,3,7,9` | `2,2,2,2` | Border |
| `15` | `1` | Noise |

The connected cores `1,2` give cluster `{0,1,2,3}`. Core `8` gives `{7,8,9}`. Point `15` remains noise. No `K` was supplied. A sorted `MinPts`-neighbor distance curve (counting self as the first neighbor under the convention above) can suggest an `eps` near an elbow. A single radius often fails on strongly varying densities; in high dimensions distances may become less informative.

### Q1(b) — k-nearest neighbors (kNN) with an example [8 marks]

**kNN** is a **supervised, instance-based** technique. It retains labelled training examples and delays most computation until prediction, hence “lazy learner.” It is not a clustering algorithm: it needs known labels or numeric targets.

1. Choose a distance metric and the number of neighbors `k`.
2. Measure the distance from the query to each training example. For Euclidean distance use $d(x,z)=\sqrt{\sum_r(x_r-z_r)^2}$.
3. Rank by ascending distance and select the first `k`.
4. For classification, let the neighbors vote and resolve ties consistently, e.g., favor the closest member of a tied class. For regression, average neighbor targets. Either rule can give greater weight to closer neighbors.

**Example:** For query `(3,2)` with `k=3`:

| Candidate | Class | Euclidean distance | In first three? |
|---|---|---:|---|
| `(2,2)` | Red | `1` | Yes |
| `(3,4)` | Blue | `2` | Yes |
| `(1,3)` | Red | `√5` | Yes |
| `(6,2)` | Blue | `3` | No |
| `(5,5)` | Blue | `√13` | No |

For `(1,3)`, the distance is $\sqrt{(3-1)^2+(2-3)^2}=\sqrt5$. Red gets two votes and Blue gets one, so prediction is **Red**. If the nearest three instead had numeric targets `10`, `16`, and `13`, unweighted regression would predict `13`.

Small `k` gives flexible boundaries but is sensitive to noise; too large a `k` can erase small classes or local trends. Choose `k` on validation data. Use a sensible metric and scale numeric columns based on training data, since a large-range feature can otherwise dominate. Brute-force search takes roughly `O(nd)` distance work per query for `n` examples with `d` features, and storing those examples can be costly.

## Q2

### Q2(a) — Types of hierarchical clustering [9 marks]

Hierarchical clustering gives a tree of **nested clusters**, called a dendrogram. The two major classes differ in whether they merge or split.

| Property | Agglomerative | Divisive |
|---|---|---|
| Direction | Bottom-up | Top-down |
| Start | Every point is its own cluster | One group containing all points |
| Main operation | Merge the closest pair of clusters | Choose a group and split it |
| Required criterion | Metric and linkage rule | Which group to split and what split procedure to use |
| Stop | One group, or an earlier target | Singletons, or an earlier target |
| Committed decision | Early merge cannot be undone | Early split cannot be undone |

**Agglomerative procedure:** Start with the pairwise distance matrix, merge the closest clusters, and recompute distances from the new group. Repeat. Common linkages are:

| Linkage | Merge criterion | Typical behavior |
|---|---|---|
| Single | Minimum cross-group distance | Can follow curved groups but may chain through bridging points. |
| Complete | Maximum cross-group distance | Favors compact groups; sensitive to distant points. |
| Average | Mean cross-group distance | Balances nearest and farthest distances. |
| Ward | Smallest increase in within-cluster SSE in Euclidean space | Prefers low variance within groups. |

**Divisive procedure:** Begin with all points, pick the least cohesive cluster (e.g., the one with greatest SSE), and split it. For **bisecting K-means**, fit two means inside that cluster. Repeat until, for example, the desired number of clusters is reached. Other divisive algorithms use other split rules; exhaustive search over every possible split is generally expensive.

**Example** for `1,2,9,11`: single linkage first merges `1–2` at height `1`, then `9–11` at height `2`, then joins the groups at height `7` via `2–9`. For a divisive run, seed the first bisection at `1` and `11`; the split yields `{1,2}` and `{9,11}`. Split `{9,11}` next if choosing the higher-SSE group.

```text
Agglomerative:  {1} {2} {9} {11} --> {1,2} {9,11} --> {1,2,9,11}
Divisive:       {1,2,9,11}       --> {1,2} {9,11} --> {1,2} {9} {11} --> singletons
```

The full hierarchy need not know `K` in advance. To obtain flat groups, stop at `K` or cut a dendrogram. A cut at single-linkage height `4` in the example gives two clusters. The hierarchy is sensitive to scaling, distance, and linkage or split choices.

### Q2(b) — K-means algorithm with a worked example [8 marks]

**K-means** chooses `K` clusters and centroids to reduce within-cluster SSE:

$$
J=\sum_{j=1}^K\sum_{x\in C_j}\|x-\mu_j\|_2^2.
$$

For fixed centers, assigning each point to the nearest center minimizes its contribution to `J`. For fixed assignments, the arithmetic mean minimizes the SSE of its cluster.

```text
Choose K and starting centroids --> assign to nearest center --> recompute means
                                         ^                              |
                                         +----- if not stabilized ------+
```

**Example:** Cluster `1,2,3,8,9,10` with `K=2`, starting at `1` and `3`. If a point is tied, choose the lower center.

| Iteration | Centroids used | Groups | New centroids |
|---:|---|---|---|
| 1 | `1`, `3` | `{1,2}`, `{3,8,9,10}` | `1.5`, `7.5` |
| 2 | `1.5`, `7.5` | `{1,2,3}`, `{8,9,10}` | `2`, `9` |
| 3 | `2`, `9` | `{1,2,3}`, `{8,9,10}` | Unchanged |

The first decision boundary is `2`, placing the tied point `2` with `1`. The next boundary is `4.5`, moving `3` into the first group. Final SSE is $(1+0+1)+(1+0+1)=4$.

Stop when assignments or centroids stabilize or at an iteration limit; define a reinitialization policy for empty groups. Each nonempty assignment/update step does not increase SSE, but the result can be a local optimum. Common practices include k-means++ initialization, multiple restarts, and standardizing features. K-means suits compact numeric groups; distant outliers, non-convex groups, or very unequal densities can make it a poor choice.

## Q3

### Q3(a) — Learning rate and hyperparameters [6 marks]

The **learning rate** $\eta$ controls step size in gradient descent: $\theta_{t+1}=\theta_t-\eta\nabla\mathcal L(\theta_t)$. A tiny rate may reduce the loss very slowly; a suitable rate produces steady improvement; a large rate can overshoot, oscillate, or diverge.

For $\mathcal L(w)=w^2/2$, the update is $w\gets(1-\eta)w$. From `w=4`, rate `0.1` gives `3.6`; rate `0.5` gives `2`; rate `1.5` gives `−2` and converges with alternating sign; rate `2.5` gives `−6` and the magnitude grows. These behaviors depend on the objective; the values are not default rates for neural networks.

**Hyperparameters** are settings chosen for a model or training procedure, such as the learning rate, batch size, depth, dropout, epoch limit, and weight decay. **Parameters** like weights and biases are fitted by optimization. Select hyperparameters using a validation set or cross-validation; keep test data for the final estimate. A learning-rate schedule may start with a larger rate and reduce it during training.

### Q3(b) — Uses of an ANN and how it supports machine intelligence [6 marks]

An **artificial neural network** is a parameterized system of connected units that transforms inputs into outputs. Hidden layers learn representations that can be useful for recognizing patterns and making predictions. The model learns many of its decision rules from examples rather than requiring a programmer to enumerate each rule.

| Capability | Example | What the ANN learns to do |
|---|---|---|
| Classification | Recognize handwritten digits | Assign an input image to one of ten classes. |
| Regression | Predict energy demand | Estimate a numeric quantity from measured variables. |
| Perception | Detect objects in road images | Map image patterns to candidate locations and classes. |
| Sequence modelling | Language modelling or speech recognition | Use context and order to improve predictions. |
| Anomaly detection | Autoencoder for equipment signals | Flag some observations poorly represented by the learned normal patterns. |

```text
Examples --> training objective --> learned representations and parameters
New input --> trained network --> prediction or decision support --> evaluation
```

For digit recognition a CNN may learn edge features early, digit-stroke combinations later, and final class scores. The result can **generalize** to new handwriting, which is an aspect of machine intelligence. It does not imply human-like reasoning, and unusual or shifted inputs can still cause confident errors. Use representative training data, held-out evaluation, and task-appropriate monitoring.

### Q3(c) — Backpropagation algorithm [6 marks]

**Backpropagation** computes gradients via the chain rule, from the loss back to earlier layers. The optimizer then uses those gradients to change weights; computing and applying them are separate steps.

1. **Forward:** For layer `l`, compute $z^{(l)}=W^{(l)}a^{(l-1)}+b^{(l)}$, then $a^{(l)}=f^{(l)}(z^{(l)})$.
2. **Loss:** Compare output with target, e.g., $\mathcal L=\tfrac12\|\hat y-y\|_2^2$.
3. **Output derivative:** With squared error and an elementwise output activation, $\delta^{(L)}=(\hat y-y)\odot(f^{(L)})'(z^{(L)})$.
4. **Earlier derivatives:** Compute $\delta^{(l)}=((W^{(l+1)})^\top\delta^{(l+1)})\odot(f^{(l)})'(z^{(l)})$. Here $\delta^{(l)}$ means $\partial\mathcal L/\partial z^{(l)}$ and $\odot$ means elementwise multiplication.
5. **Parameter gradients:** They are $\delta^{(l)}(a^{(l-1)})^\top$ for the weights and $\delta^{(l)}$ for the biases. Subtract learning-rate-scaled gradients for a gradient-descent update, then repeat across examples or batches.

**Example:** For $h=\operatorname{ReLU}(wx)$ and $\hat y=vh$, use `x=2`, `w=0.5`, `v=2`, `y=1`. Then `h=1`, `ŷ=2`, and loss `0.5`. The chain rule gives $\partial\mathcal L/\partial v=(2-1)\cdot1=1$ and $\partial\mathcal L/\partial w=(2-1)\cdot2\cdot1\cdot2=4$. From both old weights, a step at `η=0.1` produces `v=1.9`, `w=0.1`.

## Q4

### Q4(a) — Biological neuron and its parts [6 marks]

```text
Other cells --> dendrites --> soma --> axon initial segment
                                               |
                                               v
             next cell <-- synapse <-- terminals <-- myelinated axon
```

| Part | Function |
|---|---|
| Dendrites | Receive many excitatory or inhibitory inputs, usually at synapses. |
| Soma (cell body) | Contains the nucleus, maintains the cell, and participates in integrating incoming signals. |
| Axon initial segment | An action potential can start here if the membrane reaches threshold. |
| Axon | Carries the electrical impulse to the terminal branches. |
| Myelin and nodes | Myelin insulates many axons; gaps (nodes of Ranvier) allow the action potential to be regenerated along the axon, speeding propagation. |
| Axon terminals and synapses | At a typical chemical synapse, the arriving impulse triggers neurotransmitter release, altering the activity of the next cell. |

The artificial-neuron analogy is **weighted inputs → summation → activation → output**. A biological cell also has electrical and chemical dynamics, feedback, and time-dependent behavior that this simple abstraction does not capture.

### Q4(b) — Generalized delta learning rule [6 marks]

The **generalized delta rule** applies gradient learning to multilayer networks. It estimates error at hidden units from their downstream contributions, since only output units have target values. For squared error $\mathcal L=\frac12\sum_j(t_j-a_j)^2$, define the error signal as the **negative** derivative $\delta_j=-\partial\mathcal L/\partial z_j$.

| Step | Rule |
|---|---|
| Output delta | $\delta_j=(t_j-a_j)f'_j(z_j)$ |
| Hidden delta | $\delta_j=f'_j(z_j)\sum_k w_{kj}\delta_k$, for units `k` connected to `j` in the next layer |
| Weight update | $w_{ji}\gets w_{ji}+\eta\delta_j a_i$, for weight from unit `i` to `j` |
| Bias update | $b_j\gets b_j+\eta\delta_j$ |

Compute the deltas using the old weights before changing any weights. For a sigmoid activation, $f'(z)=a(1-a)$. Suppose both a hidden unit and an output unit have activation `0.5`, their connecting weight is `1`, and the target output is `1`. Then $\delta_o=(1-0.5)(0.25)=0.125$ and $\delta_h=0.25(1)(0.125)=0.03125$. At `η=0.1` the hidden-to-output weight increases by `0.00625`. For an input `2`, its weight into that hidden unit also increases by `0.00625`.

In Q3(c), delta denotes the positive derivative and the update is subtracted. Here delta denotes the negative derivative and the update is added. Both implement the same gradient descent.

### Q4(c) — Components of a neural network [6 marks]

```text
Input features --> weighted connections --> hidden neurons --> output neurons
                       weights + biases         activation           |
                                                                     v
                                        optimizer <-- gradients <-- loss
```

| Component | Role |
|---|---|
| Input layer | Presents feature values, e.g., image channels or numeric attributes. |
| Neurons and hidden layers | Transform inputs into intermediate representations; architecture specifies their connections. |
| Weights | Learnable connection strengths controlling how upstream values affect a unit. |
| Biases | Learnable offsets that shift preactivation independently of input. |
| Activation functions | Map weighted sums to neuron outputs; nonlinear functions increase expressive power. |
| Output layer | Produces scores, probabilities, values, or other task-specific predictions. |
| Loss and optimizer | During training, the loss measures prediction error; gradients and the optimizer determine changes to parameters. |

A neuron receiving `(2,1)` with weights `(0.5,−1)` and bias `0.4` computes `z=0.4`. ReLU outputs `0.4`; with bias `−0.4` the same inputs would produce `z=−0.4` and ReLU would output `0`. Weights, bias, and activation play distinct roles.

## Q5

### Q5(a) — VALID padding, SAME padding, and pooling hyperparameters [6 marks]

**VALID padding** adds no border, so filters are applied only where their effective receptive field fully fits. **SAME padding** chooses a border to keep spatial dimensions with stride `1`. In the common SAME convention with stride `S`, output size is instead $\lceil I/S\rceil$.

For one spatial axis, at unit dilation, $O=\lfloor(I+P-K)/S\rfloor+1$ for input `I`, total padding `P`, filter size `K`, and stride `S`.

| `5×5` input, `3×3` window | Padding | Output |
|---|---|---|
| VALID with stride `1` | No padding | `3×3` |
| SAME with stride `1` | One cell per side | `5×5` |
| SAME with stride `2` | One cell per side | `3×3` |

Depending on the kernel and stride, SAME can require unequal padding on opposing sides. **Pooling hyperparameters:** window height and width, stride, padding or border handling, and reduction type (`max` or `average`). Some implementations offer dilation for max pooling or inclusion/exclusion of padding in an average. For a window with `1,3,2,4`, max pooling outputs `4`, average pooling `2.5`. Neither has learnable coefficients.

### Q5(b) — Applications of convolutional neural networks [6 marks]

CNNs use shared local filters, so a pattern can be recognized in different positions. They suit grid-like data such as images, spectrograms, and some time series. Their output format depends on the application:

| Application | Typical CNN output | Example |
|---|---|---|
| Image classification | Whole-image class probabilities | Classify a photographed piece of produce. |
| Object detection | Class scores and bounding boxes | Find cars or people in a street scene. |
| Semantic segmentation | A class at each pixel | Delineate roads, buildings, and vegetation in aerial imagery. |
| Industrial inspection | Defect score, boxes, or masks | Locate cracks or misaligned features in manufactured parts. |
| OCR and document analysis | Visual features for character or text-line recognition | Read scanned forms; a sequence decoder can map features to text. |
| Audio and time series | 1D convolutions over samples or 2D over time–frequency maps | Detect a sound event in a spectrogram. |

For example, classifying an image as containing a defect only needs an image-level label. Locating the defect needs a detector or segmentation head that preserves spatial information. The convolutional encoder may be similar; the output head, supervision, and evaluation change with the task.

### Q5(c) — Best practices for designing a CNN [6 marks]

| Practice | Why it matters |
|---|---|
| Start from a task-appropriate baseline | Match the head and loss to classification, detection, or segmentation. Try transfer learning when labels are limited and the source features transfer. |
| Track shapes and receptive field | Check output sizes at each stage. Stack small filters where appropriate and avoid aggressive early downsampling if small objects or boundaries matter. |
| Choose depth and channels deliberately | Deeper or wider networks cost more. Residual blocks help optimize deeper designs; global average pooling can keep a classifier compact. |
| Prepare data consistently | Normalize inputs and use label-preserving augmentation such as suitable crops or flips. Keep splits independent (e.g., by patient, site, or video when samples are related). |
| Train and regularize with validation | Use a sensible learning rate and optimizer; monitor loss, apply weight decay or early stopping when useful, and compare with the baseline. |
| Evaluate the deployment trade-off | Check task metrics, error cases, model size, latency, and expected input variations; use held-out test data for the final estimate. |

**Example:** For small defect segmentation, preserving high-resolution features or adding skip connections can help recover boundaries. A classification CNN that immediately downsamples an image repeatedly may lose the defect before the prediction head sees it. Treat resolution, memory, and accuracy as trade-offs to test, not fixed rules.

## Q6

### Q6(a) — CNN architecture with dimensions and diagram [6 marks]

A typical CNN classifier first extracts spatial features, then aggregates and classifies them.

```text
32×32×3 input (RGB)
         |
3×3 convolution, 16 filters, SAME + ReLU  --> 32×32×16
         |
2×2 max pooling, stride 2                 --> 16×16×16
         |
3×3 convolution, 32 filters, SAME + ReLU   --> 16×16×32
         |
2×2 max pooling, stride 2                 --> 8×8×32
         |
Global average pooling                   --> 32 features
         |
Dense layer + softmax                    --> 10 class probabilities
```

The convolutions have stride `1`. A filter spans all incoming channels and is reused at each spatial location, producing one output map. The first block has $16(3\cdot3\cdot3+1)=448$ learnable convolution parameters including biases. ReLU introduces nonlinearity. Pooling summarizes activations and reduces spatial resolution. Deeper layers combine earlier local features over a larger effective receptive field. For mutually exclusive classes, cross-entropy provides the training signal for the dense head and convolutional layers through backpropagation.

### Q6(b) — CNN model families; VGG and ResNet explained [6 marks]

Common families include **LeNet-5, AlexNet, VGG, GoogLeNet/Inception, ResNet, DenseNet, MobileNet, and EfficientNet**.

**VGG:** Uses repeated small `3×3` convolutions with stride `1` and occasional `2×2` max pooling between blocks. Two successive `3×3` stride-1 layers have a `5×5` effective receptive field away from image borders, with an intermediate nonlinearity. VGG-16 has 13 convolutional and three fully connected layers with learned weights. Its block layout is easy to understand, but the original classifier head and overall model are computationally heavy.

**ResNet:** Uses **shortcut connections**. A residual block learns $F(x)$ and adds its input, $y=F(x)+x$, before any final activation used by that block design.

```text
x --> convolutional branch F(x) --+
|                                 v
+---------- identity shortcut --> (+) --> block output
```

When shape changes, a projection such as a `1×1` convolution can align the shortcut to the residual branch. The shortcut provides a direct information and gradient path, improving optimization of deep networks. ResNet-18 typically uses basic two-convolution blocks, while ResNet-50 uses bottleneck blocks. The key distinction is the residual addition: a plain VGG stack has no such path across blocks.

### Q6(c) — Purpose and operation of a convolution layer [6 marks]

A **convolution layer** learns to extract patterns from nearby locations using shared weights. A filter spans a local spatial patch and, in standard convolution, the entire input channel depth. The layer slides the filter over the input, computes a dot product plus bias at every position, and writes these responses into a feature map. Each filter produces a separate output channel.

**Worked example:** Apply the `2×2` filter below with stride `1` and no padding or bias. Like most CNN implementations, use the displayed filter without flipping it (cross-correlation).

```text
Input        Filter       Output
1 2 3        -1  1        2  2
1 2 3        -1  1        2  4
0 1 4
```

The top-left response is $-1(1)+1(2)-1(1)+1(2)=2$. The bottom-right response is $-1(2)+1(3)-1(1)+1(4)=4$. This filter responds positively to a rightward intensity increase. During training the filter coefficients are learned rather than hand-picked.

**Why it is useful:** Weight sharing detects the same pattern at different locations with far fewer parameters than independent dense connections for each patch. Local connectivity preserves spatial organization; stacked layers can progress from edges to textures to object parts. A standard layer with `F` filters, input depth `C`, and kernel size `Kₕ×K𝑤` uses `F(KₕK𝑤C+1)` parameters if biases are included. Convolution generates a spatial response, not an automatically translation-invariant prediction; pooling or downstream aggregation can reduce sensitivity to position.

## Q7

### Q7(a) — Text similarity measures; cosine and Jaccard explained [8 marks]

| Measure | What it compares | When useful |
|---|---|---|
| Cosine similarity | Direction of term or embedding vectors | Ranking documents; comparing representations of different lengths |
| Jaccard similarity | Shared unique items divided by union size | Comparing vocabularies, tags, or shingle sets |
| Dice coefficient | Twice the overlap divided by the combined set sizes | Overlap emphasis for token or shingle sets |
| Euclidean or Manhattan distance | Numeric coordinate differences | Comparing vectors on a meaningful common scale |
| Levenshtein edit distance | Minimum insertions, deletions, and substitutions | Spelling variants and short string matching |

Compare `data data mining` and `data science`. With vocabulary `[data, mining, science]`, the term-count vectors are $x=(2,1,0)$ and $y=(1,0,1)$.

**Cosine similarity:** $\cos(x,y)=\frac{x\cdot y}{\|x\|_2\|y\|_2}=\frac2{\sqrt5\sqrt2}\approx0.632$. It uses term weights yet is unchanged by multiplying a whole vector by a positive constant. With nonnegative count/TF-IDF vectors the score is in `[0,1]`; general signed vectors can score below zero. A zero vector makes the formula undefined. Applied to embeddings, this same formula can find related texts that use different words, provided the encoder represents them similarly.

**Jaccard similarity:** $J(A,B)=\frac{|A\cap B|}{|A\cup B|}$. Set `A={data,mining}` and `B={data,science}`. The intersection has size `1`, and the union has size `3`, so $J=1/3\approx0.333$. A repeated word has no effect; the similarity is `1` for identical nonempty sets and `0` for disjoint nonempty sets. A convention is needed if both sets are empty.

The results differ because cosine uses weighted occurrences and Jaccard uses membership only. Decide what information should be retained before choosing a similarity score.

### Q7(b) — Short notes: stemming, lemmatization, and topic modelling [9 marks]

#### (i) Stemming

**Stemming** groups surface variants by removing or rewriting affixes with rules. The result need not be a valid word. For example, the Porter stemmer gives `studies → studi`. This is useful in simple search indexes because related surface forms can share one key. It is inexpensive but can over-conflate distinct terms or miss irregular variants.

#### (ii) Lemmatization

**Lemmatization** uses a lexicon or morphological model, often with part-of-speech information, to produce a dictionary form. `studies → study` and `mice → mouse`. The word `saw` remains `saw` as a noun but becomes `see` as a verb. This is generally more linguistically precise than stemming, but depends on language resources and sometimes reliable POS tagging. Neither method should be applied blindly when inflections carry task-relevant information.

#### (iii) Topic modelling

**Topic modelling** is unsupervised discovery of recurring themes in documents. In **Latent Dirichlet Allocation (LDA)** each topic is a probability distribution over words and each document is a mixture of topics. The generative idea is to select a topic from the document's mixture for each word position, then a word from that topic's distribution. The document mixtures and topic word distributions have Dirichlet priors. Given the observed words, inference estimates those hidden distributions.

For example, high weights on `vote`, `minister`, `election` suggest a politics topic, while `team`, `match`, `goal` suggest sports. A policy story about a stadium may contain both. Analysts interpret top words; topics are not predetermined class labels. Standard LDA ignores word order and requires a selected topic count.

## Q8

### Q8(a) — Process of text processing [8 marks]

Text processing converts raw documents into units or numeric features for retrieval, classification, or other analysis.

```text
Collect and decode --> clean and normalize --> tokenize
   --> optional filtering and word normalization --> vectorize
   --> build retrieval/model pipeline and evaluate
```

| Stage | Process and example |
|---|---|
| Acquire and decode | Read text in the correct encoding; retain useful metadata such as language where relevant. |
| Clean | Remove markup or irrelevant boilerplate, e.g., `<p>The cats were running!</p>` → `The cats were running!`. |
| Normalize | Standardize Unicode and whitespace. Lowercase only when case does not help the task. |
| Tokenize | Split into tokens such as `[the, cats, were, running, !]`; decide how to handle punctuation and contractions. |
| Filter | Optionally drop punctuation or uninformative stop words, yielding `[cats, running]` for a simple term-matching example. |
| Normalize terms | Optionally lemmatize or stem, e.g., `[cat, run]`. |
| Represent | Map to counts, TF-IDF, token IDs, or embeddings. With vocabulary `[cat,dog,run]`, the count vector is `[1,0,1]`. |
| Evaluate | Use the features in a search index or model and test that the pipeline preserves useful cues. |

For sentiment, do not blindly remove `not` or exclamation marks: `not good!` differs from `good`. For a pretrained model, follow its prescribed tokenizer. Fit vocabulary, IDF, and data-dependent selection only on training documents before applying those transformations to validation or test text.

### Q8(b) — Short notes: feature selection, tokenization, and document representation [9 marks]

#### (i) Feature selection

Feature selection retains a subset of already defined features, rather than computing new latent ones. **Filter methods** rank or remove terms by criteria like document frequency, chi-square, or mutual information. **Wrapper methods** compare model performance on subsets, such as forward selection. **Embedded methods** select features during fitting, e.g., L1 regularization makes some linear coefficients zero. In ticket classification, a selector may retain `invoice` and `tracking` while discarding `hello`. Fit the selector without using validation or test labels.

#### (ii) Tokenization

Tokenization splits text into sentences, words, punctuation, characters, or subwords. For `NLP is fun, isn't it?`, a word-and-punctuation tokenizer that keeps contractions together can produce `["NLP","is","fun",",","isn't","it","?"]`. Whitespace splitting leaves punctuation attached; other tokenizers may split `isn't` into `is` and `n't`. Subwords help represent rare words from smaller pieces. Token policy affects vocabulary and downstream features.

#### (iii) Document representation

Represent all documents in a shared feature space:

| Representation | Characteristics |
|---|---|
| Bag of words | Token counts or binary presence; interpretable but ignores order. |
| N-grams | Adjacent token or character sequences; preserve local order, such as `not good`. |
| TF-IDF | Weights term frequency by corpus rarity, e.g., raw count times $\ln(N/\mathrm{df})$ in an unsmoothed form. |
| Embeddings | Dense learned vectors that can represent semantic relationships, with less interpretable coordinates. |

For vocabulary `[data,mining,science]`, `data data mining` has count vector `[2,1,0]`. Choose and fit one vocabulary and weighting scheme so that these vectors can be meaningfully compared or fed to a classifier.
