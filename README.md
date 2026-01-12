# Lesion Segmentation 
Identifying and segmenting lesions are challenging tasks in auto-
matic analysis of endoscopic images in computer aided diagnosis
systems. Models based on encoder-decoder architectures have been
proposed to segment lesions with promising results. However, those
approaches have limitations in modeling the local appearance, deal-
ing with imbalanced data, and over-fitting. This paper proposes a
novel method to address these limitations. We propose to improve
a state-of-the-art encoder-decoder based model for image segmen-
tation by introducing a new loss function for training. The novel
loss function is called Focal - Binary Cross Entropy - Intersection
over Union (FBI), consisting three terms, a Focal term, a Binary
Cross Entropy (BCE) term, and an Intersection over Union (IoU)
term. In addition, we employ the Lasso regularization sparsity tech-
nique in learning to reduce over-fitting. As a result, the proposed
model can effectively segment lesions of various sizes and shapes,
leading to improved accuracy of the lesion segmentation task. Our
proposed model outperforms existing deep learning models on two
challenging data sets of gastrointestinal endoscopy for cancerous
lesion segmentation.
## Repository layout
- `configs/` configuration files (default: `Configure.yaml`).
- `src/esfpnet/` model code (encoder, decoder, utilities).
- `scripts/` training/inference utilities.
- `notebooks/` research notebooks.
- `apps/streamlit/` Streamlit demo app.
- `weights/pretrained/` pretrained MixTransformer weights.
- `outputs/` saved models and predictions.
- `assets/` figures, visualizations, and sample data.
- `evaluation/matlab/` MATLAB evaluation scripts.
- `docs/` thesis PDFs and paper artifacts.

## Setup
- Python 3.8 is recommended.
- Install dependencies:
```
pip install -r requirements.txt
```
- For scripts, ensure `src/` is on the Python path:
```
export PYTHONPATH="$PWD/src"
```

## Dataset
- Place datasets anywhere and update paths in `configs/Configure.yaml`, or follow the default layout below:
```
Endoscope-WL/
  $DATASET_NAME$_Splited/
    testSplited/
      images/
      masks/
    trainSplited/
      images/
      masks/
    validationSplited/
      images/
      masks/
```
- To split datasets in the notebooks, follow the notes in `notebooks/` and toggle `if_renew` accordingly.

## Pretrained weights
- Download the pretrained MixTransformer weights from:
  https://drive.google.com/drive/folders/1FLtIfDHDaowqyF_HhmORFMlRzCpB94hV?usp=sharing
- Place the `.pth` files in `weights/pretrained/`.

## Running
- Image inference:
```
python scripts/infer_image.py
```
- Single image + mask evaluation:
```
python scripts/infer.py
```
- Video inference (update the sample path inside the script if needed):
```
python scripts/infer_video.py
```
- Streamlit demo:
```
streamlit run apps/streamlit/Home.py
```
- Notebooks: launch Jupyter from the repo root and open files in `notebooks/`.

## Outputs
- Models are saved to `outputs/models/`.
- Predictions and visualizations are saved under `outputs/predictions/` and `outputs/visualizations/`.
