models repository provide easy to use state of the art models with pre-trained weights. The pre-trained weights can be used for transfer learning or inference. The model can also be trained from scratch very easily.

### 0. Contents
 1. [Properties of Models](#1-properties-of-models)
 2. [Object Classification Models](#2-object-classification-models)

### 1. Properties of Models

**i. Including Models**
Each model can be included as follows : 
```cpp
#include <models/ModelClassName/ModelClassName.hpp>
```

**ii. Template Parameters**

Each model accepts at least the following parameters.
```
OutputLayerType The output layer type used to evaluate the network.
InitializationRuleType Rule used to initialize the weight matrix.
```

***iii. Functions of Model**
Complete this.
### 2. Object Classification Models

List of supported Object classification models is given below.
|  **Model** | **Usage** | **Available Weights** | **Paper** |
| --- | --- | --- | --- |
|  DarkNet&nbsp;19 | DarkNet<NegativeLogLikelihood<>, HeInitialization, 19>&nbsp;darknet19({imageDepth, imageWidth, imageHeight}, numClasses)| Cifar-10 |[YOLO9000](https://pjreddie.com/media/files/papers/YOLO9000.pdf)|
|  DarkNet&nbsp;53 | DarkNet<NegativeLogLikelihood<>, HeInitialization, 53>&nbsp;darknet19({imageDepth, imageWidth, imageHeight}, numClasses)| Cifar-10 |[YOLOv3](https://pjreddie.com/media/files/papers/YOLOv3.pdf)|

### i. DarkNet Family

**Including DarkNet Models**

The models can be included using : 

```cpp
#include <models/darknet/darknet.hpp>
```

**Template Parameters**

```
OutputLayerType The output layer type used to evaluate the network. Defaults to NegativeLogLikelihood.
InitializationRuleType Rule used to initialize the weight matrix. Defaults to HeInitialization.
DaknetVersion Version of DarkNet. Defaults to version 19. Possible values are 19 and 53.
```
   
**Constructor Parameters**

