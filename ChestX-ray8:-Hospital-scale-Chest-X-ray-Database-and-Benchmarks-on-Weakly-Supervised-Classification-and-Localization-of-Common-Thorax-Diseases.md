## Materials
* [Paper link](https://github.com/peter850706/AMMAI2019/blob/master/materials/Week03-2/ChestX-ray8_Hospital-scale%20Chest%20X-ray%20Database%20and%20Benchmarks%20on%20Weakly-Supervised%20Classification%20and%20Localization%20of%20Common%20Thorax%20Diseases.pdf)

* Model architecture

![Model architecture](https://github.com/peter850706/AMMAI2019/blob/master/materials/Week03-2/Figure%202.JPG)

* Performance

![Performance](https://github.com/peter850706/AMMAI2019/blob/master/materials/Week03-2/Table%204.JPG)

## Summary
Most of the research works in medical field are evaluated on some small-to-middle scale datasets, which exists performance gaps when scaling up to real world applications. Therefore, the authors propose a large-scaled chest X-ray dataset consisting of 108948 images of 32717 subjects with eight disease labels. Moreover, they formulate a unified weakly-supervised multi-label image classification and disease localization framework based on the proposed dataset.

Because obtaining pathology and anatomy annotations is arduous through crowd-sourcing, they exploit Natural Language Processing (NLP) techniques to acquire pathological labels from professional chest X-ray radiological reports. Additionally, they hand-craft several novel rules to eliminate the noisy labels. To tackle the multi-label image classification problem, they use ImageNet pre-trained model, e.g., AlexNet, GoogLeNet, VGGNet-16 and ResNet-50 to extract features and feed these meaningful representations into the combination of a transition layer, a pooling layer and a prediction layer. For the pooling layer, they utilize Log-Sum-Exp (LSE) pooling which is adjustable between max pooling and average pooling. To mitigate the data imbalance problem, they introduce the positive/negative balancing factor to enforce the learning of positive examples. To generate the B-Boxes for each pathology, they first produce the heatmap by multiplying the activation from transition layer and the weights of prediction layer and then applying simple thresholding method.

## Discussion
1. The resized operation of image preprocessing when creating the dataset may lead to the information loss.
2. Instead of using the fixed positive/negative balancing factor, the notion of focal loss has been proved as an effective solution to the data imbalance problem.
3. For the naïve thresholding method and the generated localization results, there is still room for improvement.
