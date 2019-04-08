## Materials
* [Paper link](https://ieeexplore.ieee.org/document/1467529)

## Summary
This paper presents an unified framework named graph embedding to reformulate and reinterpret the previous works which aims to resolve the dimensionality reduction problem. Furthermore, they propose a new supervised dimensionality reduction algorithm called Marginal Fisher Analysis (MFA) based on the graph embedding. Extensive experiments results have demonstrated its effectiveness in comparison with the traditional Linear Discriminant Analysis (LDA) algorithm.

The graph embedding along with its linearization, kernelization, and tensorization offers a unified view for understanding and explaining many of the popular dimensionality reduction algorithms such as Linear Discriminant Analysis (LDA), Locality Preserving Projections (LPP), ISOMAP, LLE, Laplacian Eigenmap, and so forth.

Based on using this general platform, they propose Marginal Fisher Analysis (MFA) in which the intrinsic graph characterizes the intraclass compactness and connects each data point with its neighboring points of the same class, while the penalty graph connects the marginal points and characterizes the interclass separability. This new algorithm is shown to effectively overcome the data distribution assumption (Gaussian distribution) of the traditional LDA algorithm. Real face recognition experiments also show the superiority of the proposed MFA in comparison to LDA.

Despite its outstanding performance, the selection of parameters k1 and k2 in MFA is an unsolved problem, which needs additional theoretical analysis. There are also certain limitations in the graph embedding framework. For example, it only considers the L2 distance as a similarity measure, which can’t fully utilize the higher order statistics of the data set.
