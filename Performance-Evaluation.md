### Multi-Class Disease Classification Task

For the classification task, we provide standard metrics such as sensitivity, specificity, precision, accuracy, F1-score. However, the official evaluation metrics for the task is MCC. 

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A1%7D%7D%20%5Ctext%7BRecall%7D%7E%28REC%29%20%3D%20%5Cfrac%7BTP%7D%20%7BTP%20&plus;%20FN%7D%20%5Cend%7Bequation%7D)

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A2%7D%7D%20%5Ctext%7BSpecificity%7D%7E%28SPEC%29%20%3D%20%5Cfrac%7BTN%7D%20%7BTN%20&plus;%20FP%7D%20%5Cend%7Bequation%7D)

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A3%7D%7D%20%5Ctext%7BPrecision%7D%7E%28PREC%29%20%3D%5Cfrac%7BTP%7D%20%7BTP%20&plus;%20FP%7D%20%5Cend%7Bequation%7D)

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A4%7D%7D%20%5Ctext%7BAccuracy%7D%7E%28ACC%29%20%3D%7B%5Cfrac%7BTP%20&plus;%20TN%7D%20%7BTP%20&plus;%20TN%20&plus;%20FP%20&plus;%20FN%7D%7D%20%5Cend%7Bequation%7D)

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A5%7D%7D%20%5Ctext%20%7B%24F_1%24-score%7D%7E%28F1%29%20%3D%202%5Ctimes%20%7B%5Cfrac%7B%28p%5Ctimes%20r%29%7D%20%7Bp%20&plus;%20r%7D%7D%20%5Cend%7Bequation%7D)

![](![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A6%7D%7D%20%5Ctext%7BMCC%7D%20%3D%7B%5Cfrac%7B%28TP%5Ctimes%20TN%29%20-%28FN%20%5Ctimes%20FP%29%7D%7B%5Csqrt%7B%7B%28TP%20&plus;%20FN%29%28TN%20&plus;FP%29%28TP%20&plus;%20FP%29%28TN%20&plus;%20FN%29%7D%7D%7D%7D%2C%20%5Cend%7Bequation%7D))

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A6%7D%7D%20%5Ctext%7BMCC%7D%20%3D%7B%5Cfrac%7B%28TP%5Ctimes%20TN%29%20-%28FN%20%5Ctimes%20FP%29%7D%7B%5Csqrt%7B%28TP%20&plus;%20FN%29%28TN%20&plus;FP%29%28TP%20&plus;%20FP%29%28TN%20&plus;%20FN%29%7D%7D%7D%2C%20%5Cend%7Bequation%7D)

### Efficiency Task

For the efficiency task the official evaluation metrics is Frame per second (FPS). 
![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A7%7D%7D%20%5Ctext%20%7BFrame%20Per%20Second%7D%7E%28FPS%29%20%3D%20%7B%5Cfrac%7B1%7D%20%7Bsec%20/frame%7D%7D%20%5Cend%7Bequation%7D)

### Automatic Segmentation Task

For the Polyp Segmentation Task, the most commonly used metrics are the Dice coefficient (DSC) or overlap index and mean Intersection over Union (mIoU), also known as the Jaccard index.

The dice coefficient is a metric for comparison of the similarities between two given samples. Dice coefficient is defined as :

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A1%7D%7D%20%5Ctext%7BDice%7D%28A%2CB%29%20%3D%20%5Cfrac%7B2%5Ctimes%7CA%20%5Ccap%20B%7C%7D%7B%7CA%7C%20&plus;%20%7CB%7C%7D%20%3D%5Cfrac%7B2%20%5Ctimes%20TP%7D%20%7B2%20%5Ctimes%20TP%20&plus;%20FP%20&plus;%20FN%7D%20%5Cend%7Bequation%7D)

The intersection over union (IoU) or Jaccard index is defined as the ratio of intersection of two metrics over a union of two corresponding metrics. The IoU is defined as:

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%20%5Ctext%7BIoU%28A%2CB%29%7D%20%3D%5Cfrac%7BA%20%5Ccap%20B%7D%20%7BA%20%5Ccup%20B%7D%20%3D%20%5Cfrac%7BTP%7D%20%7BTP%20&plus;%20FP%20&plus;%20FN%7D%20%5Cend%7Bequation%7D)

In the above equation, A signifies the predicted set of pixels, and B is the ground truth of the object to be found in the images. TP represents the True Positive, TN represents the True Negative, FP represents the False Positive, and FN represents the False Negative. 

We encourage calculating both the parameters. The competition will be evaluated and the teams ranked on the basis of  IoU. 

For the Algorithm Efficiency Task, we require participants to submit their detection algorithm as part of a Docker image so that we can evaluate it on our hardware. Submissions for this task will be evaluated based on the algorithms speed and segmentation performance. Speed will be measured by frames-per-second, while segmentation performance will be measured using the same metrics as described in Task 1.

### Automatic Report Task

For the automatic reporting task, we ask the participants to provide the generated text report from the videos provided by the organizers