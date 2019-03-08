## Materials
* [Paper link](https://github.com/peter850706/AMMAI2019/blob/master/materials/Week03-1/Learning%20From%20Noisy%20Large-Scale%20Datasets%20With%20Minimal%20Supervision.pdf)

* Model architecture

![Model architecture](https://github.com/peter850706/AMMAI2019/blob/master/materials/Week03-1/Figure%203.JPG)

* Performance

![Performance](https://github.com/peter850706/AMMAI2019/blob/master/materials/Week03-1/Table%202.JPG)

## Summary
Fully supervised learning is impractical because acquiring the massive and clean labels is difficult. Hence, the authors present an approach to leverage a small amount of clean annotations in conjunction with large amounts of noisy data for image classification.

The proposed multi-task model is composed of a label cleaning network and an image classifier. Based on the observation that there exists the dependency of annotation on the input images, the label cleaning network exploits the features extracted from an Inception V3 model to learn the residual of the noisy and clean annotations. The image classifier utilizes the same features to predict labels supervised by both the originally clean labels and the cleaned labels from the label cleaning network. From their experiments evaluated on Open Images dataset, their learning method outperforms the common approach of using the clean labels to directly fine-tune a model trained on noisy data.

## Discussion
1. The explanation for using the residual connection in label cleaning network would be more persuasive if there is a comparison between adding and without adding.