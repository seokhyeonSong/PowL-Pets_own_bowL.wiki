# Image processing

# Classify
Inception v3 is used to classify its breed<br>
![Inception v3 model](https://camo.githubusercontent.com/8b243e646673dd9234f39cf8bdd5da1c6f051fd9/68747470733a2f2f7777772e50657465724d6f7373416d6c416c6c52657365617263682e636f6d2f6d656469612f696d616765732f7265706f7369746f726965732f5472616e736665722d4c6561726e696e672e6a7067)
<br>It uses CNN to extract features from image data <br>
Softmax function to activation function
## info
### train accuaracy
average : 98.3%<br>
graph : <br>
![enter image description here](https://github.com/seokhyeonSong/PowL-Pets_own_bowL/blob/master/Wiki/train_accuracy.png?raw=true)

### train cross entropy
graph : <br>
![enter image description here](https://github.com/seokhyeonSong/PowL-Pets_own_bowL/blob/master/Wiki/train_CE.png?raw=true)

### validate accuracy
average : 95.8%<br>
graph : <br>
![enter image description here](https://github.com/seokhyeonSong/PowL-Pets_own_bowL/blob/master/Wiki/validate_accuracy.png?raw=true)
### validate cross entropy
graph :<br>
![enter image description here](https://github.com/seokhyeonSong/PowL-Pets_own_bowL/blob/master/Wiki/validate_CE.png?raw=true)


## Compare image
We used image average hash to compare image<br>
If image hash result's difference is over 5, We treat it as something is obscuring scene

## Detect dog
We used pretrained ResNet-50 model to detect dog in the scene<br>
And weight is used with imagenet dataset
