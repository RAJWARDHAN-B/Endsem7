# DSV PYQ — unique topics and question checklist

Consolidated from the five available papers: [P6754](./P6754.pdf), [P708](./P708.pdf), [PA-1677](./PA-1677.pdf), [PD-4889](./PD-4889.pdf), and [PE2474](./PE2474.pdf). Topics are normalized so repeated questions appear once. Paper codes beside each topic indicate where it appears.

Answer guides: [P6754](./P6754_ans.md) · [P708](./P708_ans.md) · [PA-1677](./PA-1677_ans.md) · [PD-4889](./PD-4889_ans.md) · [PE2474](./PE2474_ans.md)
https://chatgpt.com/share/6b13a806-1acc-83e8-88d5-058dafac124d
https://chatgpt.com/share/6b13a814-1ec8-83e8-a0d6-5c9ed9ae333d

## 1. Clustering and nearest-neighbor methods

| Unique topic / exam-style question | Papers |
|---|---|
| Explain k-nearest neighbors (kNN) for classification or regression, with a worked distance/voting example. | P6754, PA-1677, PD-4889, PE2474 |
| Explain K-means: objective, algorithm, initialization, convergence, and worked iteration. | P6754, P708, PA-1677, PD-4889, PE2474 |
| Explain K-medians and contrast its median/Manhattan objective with K-means. | P708 |
| Explain partitional clustering and compare methods such as K-means, K-medians, K-medoids, and fuzzy C-means. | PA-1677 |
| Explain agglomerative hierarchical clustering, linkage methods, and distance updates; solve the supplied seven-point dataset. | P6754, PA-1677, PE2474 |
| Compare agglomerative (bottom-up) and divisive (top-down) hierarchical clustering. | P708, PD-4889, PE2474 |
| Explain divisive clustering with an example or a bisecting K-means split. | P708 |
| Explain how a dendrogram and horizontal cut help select a cluster count. | P6754, P708, PA-1677, PE2474 |
| Explain DBSCAN: suitable data, `eps`, `MinPts`, core/border/noise points, and density expansion. | P6754, P708, PD-4889 |
| Describe and compare measures for evaluating clustering quality (e.g., silhouette, Davies–Bouldin, ARI). | PA-1677 |
| Explain unsupervised learning and its tasks/applications. | P708 |

## 2. Artificial neural networks and learning

| Unique topic / exam-style question | Papers |
|---|---|
| Explain the biological neuron and the functions of dendrites, soma, axon, myelin, terminals, and synapse. | P6754, P708, PD-4889 |
| Define an artificial neural network; explain its uses, components, and role in pattern learning. | P6754, P708, PD-4889 |
| List and explain major ANN types (perceptron, MLP, CNN, RNN/LSTM/GRU, recursive, RBF, SOM). | P6754, PA-1677 |
| Explain an MLP, its structure and operation; discuss its limitations. | P6754, P708, PA-1677, PE2474 |
| Explain the perceptron and train it using the error-correction update rule and an example. | P6754, P708, PE2474 |
| Explain activation functions, their role and common types (step, sigmoid, tanh, ReLU, Leaky ReLU, linear, softmax). | P708, PA-1677, PE2474 |
| Explain forward propagation and contrast it with backward propagation. | P708 |
| Explain backpropagation: forward pass, loss, chain-rule deltas, parameter gradients, and optimizer update. | P6754, P708, PD-4889, PE2474 |
| Explain the generalized delta learning rule for output and hidden units. | PA-1677, PD-4889, PE2474 |
| Explain gradient descent and illustrate parameter updates with a worked example. | P708, PA-1677, PE2474 |
| Discuss how learning rate affects convergence and define model/training hyperparameters. | P6754, P708, PD-4889 |

## 3. Convolutional and sequence networks

| Unique topic / exam-style question | Papers |
|---|---|
| Explain CNN architecture and the role of convolution, activation, pooling, and classification layers, with a diagram. | P6754, PA-1677, PD-4889, PE2474 |
| Explain the purpose of a convolution layer, filter sharing, channels, and feature maps. | PD-4889 |
| Explain why CNN feature-map spatial size does or does not change after convolution; calculate output dimensions. | P6754, P708 |
| Define VALID and SAME padding and calculate output sizes. | P6754, P708, PA-1677, PD-4889 |
| List pooling-layer hyperparameters and compare max and average pooling. | P6754, P708, PA-1677, PD-4889 |
| Explain the significance and behavior of ReLU in a CNN. | P708, PA-1677 |
| List CNN applications (classification, detection, segmentation, inspection, OCR, audio/time series). | PD-4889 |
| Give CNN design best practices, including data splitting/augmentation, resolution, regularization, and validation. | PD-4889 |
| List CNN model families; explain LeNet-5, VGG, and/or ResNet. | P6754, PD-4889 |
| Explain a recurrent neural network (RNN), unrolling, hidden state, sequence mappings, and example. | P6754, P708, PA-1677, PE2474 |
| List RNN arrangements/types; explain sequence input/output patterns or vanilla RNN, LSTM, and GRU. | P6754 |
| Explain recursive neural networks and contrast tree composition with sequence recurrence. | P6754, P708, PE2474 |
| Explain LSTM cell structure, forget/input/output gates, cell state, hidden state, and an example. | P708, PA-1677, PE2474 |

## 4. Text processing and NLP representations

| Unique topic / exam-style question | Papers |
|---|---|
| Explain a text processing/preprocessing pipeline, with a suitable example and task-dependent choices. | P6754, PA-1677, PD-4889, PE2474 |
| Explain tokenization, token granularities, contraction/punctuation handling, and an example. | P6754, PA-1677, PD-4889, PE2474 |
| Write notes comparing stemming and lemmatization with examples and use cases. | P6754, P708, PD-4889 |
| Explain topic modelling and LDA: document-topic and topic-word distributions, inference, and limitations. | P6754, P708, PD-4889, PE2474 |
| Explain topic-modelling algorithms/alternatives such as LDA inference, NMF, and LSA. | PE2474 |
| Explain feature selection methods: filter, wrapper, and embedded; discuss leakage and examples. | P708, PA-1677, PD-4889, PE2474 |
| Explain feature extraction, compare it with selection, and give practical applications. | P6754, P708, PA-1677, PE2474 |
| Explain document representations: binary/count bag-of-words, n-grams, TF-IDF, and dense embeddings. | P708, PA-1677, PD-4889, PE2474 |
| Explain text similarity measures and calculate/compare cosine and Jaccard; discuss other measures. | P6754, P708, PA-1677, PD-4889, PE2474 |

## High-frequency revision order

1. **Clustering:** K-means, kNN, DBSCAN, dendrograms, and hierarchical clustering are the most recurrent numerical/algorithmic areas.
2. **Neural-network learning:** backpropagation, perceptron, activation functions, generalized delta rule, and learning-rate effects.
3. **CNNs:** architecture and dimensions, padding/pooling, convolution, and ReLU.
4. **Text/NLP:** preprocessing and tokenization, document representations, feature selection/extraction, similarity, and LDA.
5. **Sequence models:** RNN, recursive networks, and LSTM structure.

This ordering reflects recurrence across this set of papers, not a prediction of future exam weighting. Use the individual guides for complete question wording, marks, and worked answers.
