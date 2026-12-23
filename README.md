# Chest X-Ray Pneumonia Classification

Educational TensorFlow experiment for classifying chest X-rays into normal and pneumonia categories.

## How it works

1. Load labeled images from training, validation, and test folders into batches.
2. Train a convolutional classifier with Keras and evaluate on the prepared splits.
3. Review the confusion matrix and a single-image prediction example that expects a local `Pneumonia.h5` model.

## Run locally

**Stack:** Python, Jupyter Notebook. See [requirements.txt](requirements.txt) for the project libraries.

1. Open a local copy of the repository in a terminal.
2. Obtain authorized X-ray data separately. Point the notebook to `train`, `val`, and `test` folders under your dataset root. For the final example, use your own locally trained model and an authorized test image.
3. Install the dependencies and start Jupyter:

   ```bash
   python -m pip install -r requirements.txt
   jupyter notebook chest-xray-pneumonia.ipynb
   ```

4. Select the notebook you want to run, review any platform-specific paths or setup cells, then execute it from the top. Previously saved outputs are not required.

## Repository layout

- [`LICENSE`](LICENSE): License and its terms.
- [`chest-xray-pneumonia.ipynb`](chest-xray-pneumonia.ipynb): Project notebook.
- [`requirements.txt`](requirements.txt): Python dependencies.

## Scope

No X-rays, model files, or verified clinical performance are supplied. Do not use the notebook for diagnosis.

## Source and license

The data preparation and training structure includes code from [Pneumonia Detection | efficientnetb0 | Acc: 99%](https://www.kaggle.com/code/abdallahwagih/pneumonia-detection-efficientnetb0-acc-99) by Abdallah Wagih Ibrahim, published as Apache-2.0. This version differs from that notebook. An export-only Kaggle bootstrap cell, saved outputs, and environment metadata were removed. The notebook does not include images or a trained model. See [LICENSE](LICENSE).
