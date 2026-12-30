# Obstacle finder: ours against five others (test drives, one run each)
Same pictures, labels, loss and epochs.

| Model | IoU | Precision | Recall | Depth error | Parameters |
|---|---|---|---|---|---|
| ours_efficientnet_b0 | 0.471 | 0.617 | 0.665 | 0.058 | 5.31 M |
| unet_small | 0.331 | 0.458 | 0.546 | 0.100 | 1.95 M |
| fast_scnn_style | 0.339 | 0.441 | 0.596 | 0.085 | 0.11 M |
| segfast_style | 0.326 | 0.436 | 0.565 | 0.094 | 3.05 M |
| lraspp_mobilenet | 0.448 | 0.576 | 0.668 | 0.063 | 3.22 M |
| deeplabv3_mobilenet | 0.438 | 0.539 | 0.702 | 0.060 | 11.02 M |
