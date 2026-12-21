# Chest X-Ray Pneumonia

Educational convolutional neural network experiment on chest X-ray classification.

## Notebook

- [`chest-xray-pneumonia.ipynb`](chest-xray-pneumonia.ipynb)

## Run locally

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

The notebook expects separate `train`, `test`, and `val` directories under `/kaggle/input/chest-xray-pneumonia/chest_xray`. Download data separately under its own terms and adjust those paths if needed. The final prediction example also expects a locally trained `Pneumonia.h5` and an authorized test image. Use only a model you trust.

This notebook is for education, not medical diagnosis.

## Source and license

The data preparation and training structure includes code from [Pneumonia Detection | efficientnetb0 | Acc: 99%](https://www.kaggle.com/code/abdallahwagih/pneumonia-detection-efficientnetb0-acc-99) by Abdallah Wagih Ibrahim, published as Apache-2.0. This version differs from that notebook. An export-only Kaggle bootstrap cell, saved outputs, and environment metadata were removed. The notebook does not include images or a trained model. See [LICENSE](LICENSE).
