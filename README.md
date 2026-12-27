# Object recognition

I trained a classifier on features from a pretrained Vision Transformer to recognise 256 object categories with 95.72% validation accuracy.

[View the project on my website](https://www.kshitijdesai.com/projects/kaggle-hackathons)

## Approach

I held out 5% of the labelled images for validation. I froze the Vision Transformer (ViT-H/14) and extracted 1,280 features per image. Computing these features once let me train a linear classifier for 10 epochs without running each image through the transformer again.

I used the same feature extraction step to generate predictions for 9,177 unlabelled competition images.

## Run on Kaggle

Import the notebook into Kaggle. Attach the competition input `classification-of-caltech-256-images` and enable internet access for the training archive and pretrained weights. The notebook expects the extracted images under `/kaggle/working/Caltech_256_Train`.
