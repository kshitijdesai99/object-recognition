# Object recognition

I used a pretrained Vision Transformer to recognise objects in Caltech-256 images.

[View the notebook](object-recognition.ipynb) · [Open the original on Kaggle](https://www.kaggle.com/code/kshitijdesai/public-image-hackathon-iisc-pytorch)

## How it works

The transformer extracts features from each image. I trained a linear classifier on those features to predict the object category.

## Run on Kaggle

Import [the notebook](object-recognition.ipynb) into Kaggle. Attach the competition input `classification-of-caltech-256-images` and enable internet access for the training archive and pretrained weights. The notebook expects the extracted images under `/kaggle/working/Caltech_256_Train`.
