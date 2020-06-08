\begin{equation}{\label{eq:1}}
\text{Recall}~(REC) = \frac{TP} {TP + FN}
\end{equation}
%
\begin{equation}{\label{eq:2}}
\text{Specificity}~(SPEC) = \frac{TN} {TN + FP}
\end{equation}
%
\begin{equation}{\label{eq:3}}
\text{Precision}~(PREC) =\frac{TP} {TP + FP}
\end{equation}
%
\begin{equation}{\label{eq:4}}
\text{Accuracy}~(ACC) ={\frac{TP + TN} {TP + TN + FP + FN}} 
\end{equation}
%
\begin{equation}{\label{eq:6}}
\text{MCC} ={\frac{(TP\times TN) -(FN \times FP)}{\sqrt{n}}}, 
\end{equation}
where ${n = {(TP + FN)(TN +FP)(TP + FP)(TN + FN)}}$
%
\begin{equation}{\label{eq:5}}
\text {$F_1$-score}~(F1)  = 2\times {\frac{(p\times r)} {p + r}}
\end{equation}
%
\begin{equation}{\label{eq:7}}
\text {Frame Per Second}~(FPS) = {\frac{1} {sec /frame}}
\end{equation}


For the Polyp Segmentation Task, the most commonly used metrics are the Dice coefficient (DSC) or overlap index and mean Intersection over Union (mIoU), also known as the Jaccard index. The dice coefficient is a metric for comparison of the similarities between two given samples. Dice coefficient is defined as :

DSC (A, B) =2 |A  B||A| + |B|= 2TP2TP + FP + FN  (1)

The intersection over union (IoU) or Jaccard index is defined as the ratio of intersection of two metrics over a union of two corresponding metrics. The IoU is defined as:

IoU (A, B) = A  BA  B=TPTP + FP + FN        (2)

In the above equation, A signifies the predicted set of pixels, and B is the ground truth of the object to be found in the images. TP represents the True Positive, TN represents the True Negative, FP represents the False Positive, and FN represents the False Negative. We encourage calculating both the parameters. The competition will be evaluated and the teams ranked on the basis of  IoU. 

For the Algorithm Efficiency Task, we require participants to submit their detection algorithm as part of a Docker image so that we can evaluate it on our hardware. Submissions for this task will be evaluated based on the algorithms speed and segmentation performance. Speed will be measured by frames-per-second, while segmentation performance will be measured using the same metrics as described in Task 1.