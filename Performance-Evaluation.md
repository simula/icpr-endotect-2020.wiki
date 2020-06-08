For the Polyp Segmentation Task, the most commonly used metrics are the Dice coefficient (DSC) or overlap index and mean Intersection over Union (mIoU), also known as the Jaccard index.

The dice coefficient is a metric for comparison of the similarities between two given samples. Dice coefficient is defined as :

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%7B%5Clabel%7Beq%3A1%7D%7D%20%5Ctext%7BDice%7D%28A%2CB%29%20%3D%20%5Cfrac%7B2%5Ctimes%7CA%20%5Ccap%20B%7C%7D%7B%7CA%7C%20&plus;%20%7CB%7C%7D%20%3D%5Cfrac%7B2%20%5Ctimes%20TP%7D%20%7B2%20%5Ctimes%20TP%20&plus;%20FP%20&plus;%20FN%7D%20%5Cend%7Bequation%7D)

The intersection over union (IoU) or Jaccard index is defined as the ratio of intersection of two metrics over a union of two corresponding metrics. The IoU is defined as:

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bequation%7D%20%5Ctext%7BIoU%28A%2CB%29%7D%20%3D%5Cfrac%7BA%20%5Ccap%20B%7D%20%7BA%20%5Ccup%20B%7D%20%3D%20%5Cfrac%7BTP%7D%20%7BTP%20&plus;%20FP%20&plus;%20FN%7D%20%5Cend%7Bequation%7D)

In the above equation, A signifies the predicted set of pixels, and B is the ground truth of the object to be found in the images. TP represents the True Positive, TN represents the True Negative, FP represents the False Positive, and FN represents the False Negative. 

We encourage calculating both the parameters. The competition will be evaluated and the teams ranked on the basis of  IoU. 

For the Algorithm Efficiency Task, we require participants to submit their detection algorithm as part of a Docker image so that we can evaluate it on our hardware. Submissions for this task will be evaluated based on the algorithms speed and segmentation performance. Speed will be measured by frames-per-second, while segmentation performance will be measured using the same metrics as described in Task 1.