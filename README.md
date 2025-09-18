# VOC2012 Semantic Segmentation with PyTorch & PyTorch Lightning

A complete end-to-end deep learning project that performs semantic segmentation on the Pascal VOC 2012 dataset.
This project was developed as part of Applied Computer Vision (CS-5031) coursework and demonstrates:

Building a custom segmentation model from scratch

Replacing static nn.Upsample layers with learnable nn.ConvTranspose2d layers

Using pretrained backbones like ResNet and EfficientNet for encoder-decoder architecture

Training for 50+ epochs with fine-tuned hyperparameters

Tracking experiments using Weights & Biases and TensorBoard

Evaluating performance using the Jaccard index (IoU) metric

# Highlights

Custom PyTorch Dataset for VOC 2012 (images + pixel masks)

RGB-to-class index mask conversion logic

Visualization of predictions using color maps

Modular training loop powered by Lightning

# Results
Achieved steadily improving validation IoU over 50+ epochs, demonstrating the effectiveness of learnable upsampling and pretrained feature extractors for semantic segmentation.

