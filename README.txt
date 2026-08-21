Figures generated from the uploaded notebook Untitled8(3).ipynb.

Grounded model facts:
- Dataset: Celeb-DF subset used in notebook: 342 real + 300 fake videos.
- Split: train 449, validation 96, test 97.
- 30 frames/video, resized to 224x224.
- EfficientNetB0 pretrained on ImageNet, 1280-D frame features.
- Bidirectional LSTM + temporal attention + Dense/Dropout + sigmoid.
- Best recorded model: test accuracy 0.7423, precision 0.7083, recall 0.7556,
  F1 0.7312, ROC-AUC 0.7889.
- Confusion matrix: [[38,14],[11,34]].
- Best validation AUC occurred at epoch 8: 0.8089; early stopping restored epoch 8.

Important:
The notebook does NOT implement Grad-CAM. It implements temporal attention and explicitly
extracts attention weights / selected key frames. Therefore Fig_4_4 is an attention-based
interpretability figure, not a Grad-CAM heatmap. A true Grad-CAM figure requires the CNN
layer activations and gradients from the image-level CNN model and should not be fabricated.

The ROC figure supplied here is reconstructed to match the recorded AUC because the notebook
contains the AUC value but not the raw saved FPR/TPR arrays in a reusable form. Do not claim
it is the original raw ROC points.
