# OSMF image classifier

This university project trains two EfficientNetB0 models for oral submucous fibrosis (OSMF) classification. A Flask app in Google Colab lets you choose the image type, preview an upload and view a score for each class.

| Input | Output classes | Evaluation split |
| --- | --- | --- |
| Microscope image of an oral biopsy | Normal, OSMF | A manifest assigns each slide to a single split |
| Oral camera photo | Normal, OSMF, Other | Approximately 70% training, 15% validation and 15% testing, stratified by source category |

**For educational use only.** The scores cannot establish a diagnosis. Use only images you have permission to process.

## Run in Colab

Download [OSMF_Classifier.ipynb](OSMF_Classifier.ipynb) and upload it to [Google Colab](https://colab.research.google.com/). Choose a GPU runtime for training. The notebook uses Colab's Drive mount and app window. [requirements.txt](requirements.txt) lists Python dependencies for reference.

- **If both models are registered**, run only section 12. Drive must contain `Oral_Clinical_3class/interface_models.json` and the two model files it references. Keep the runtime connected.
- **For a new training run**, prepare the inputs below, then run sections 1–12 in order. Section 7 skips the interactive upload by default. Section 11 updates the registry in Drive and points the demo at the selected checkpoints.

## Training inputs

All paths below are relative to **MyDrive**. The repository contains source code and setup instructions. Datasets, trained weights and test results stay outside Git.

| Path | What the notebook expects |
| --- | --- |
| `ORCHID_OSMF_full/prepared/` | Three archives named `train_224.zip`, `val_224.zip` and `test_224.zip` containing 224 × 224 PNGs |
| `ORCHID_OSMF_full/results/split_manifest.csv` | Columns `official_split`, `member`, `slide_id`, `label`, `label_id` and `split` |
| `ORCHID_OSMF_full/results/orchid_osmf_microscope.keras` | Optional MobileNetV2 baseline for comparison |
| `Oral_Clinical_3class/mouth_data.zip` | Camera photos. If missing, the code checks the runtime cache and then downloads the archive from [Hugging Face](https://huggingface.co/datasets/HRruiH/Dataset-of-oral-mucosal-diseases). |

The microscope pipeline requires preprocessed data. It checks for **1,502 Normal** and **3,015 OSMF** images. The manifest's `official_split` locates each file in its original archive, while `split` determines how it is used. The code rejects any slide ID that crosses splits.

The camera pipeline maps `NORMAL` to Normal, `OSF` to OSMF and `OLK`, `OLP`, `OCA` to Other. It removes exact duplicates after preprocessing and excludes images with conflicting source categories. It samples as many Other images as OSMF images. The split operates on images, so different photos of one patient could appear in multiple splits.

## Training and results

Both models start with ImageNet weights. The first stage trains the classification head with a frozen backbone. The second stage fine-tunes selected final layers at a lower learning rate. The checkpoint with the lowest validation loss wins.

| Model | Head training | Fine-tuning | Run directory under MyDrive |
| --- | --- | --- | --- |
| Microscope | Up to 3 epochs | Up to 8 epochs | `ORCHID_OSMF_full/efficientnetb0_runs/<timestamp>/` |
| Camera | Up to 5 epochs | Up to 8 epochs | `Oral_Clinical_3class/runs/<run-id>/` |

Each run saves checkpoints and `test_predictions.csv`. The microscope run also saves a confusion matrix, training histories and a model comparison. The demo calculates accuracy, balanced accuracy and per-class recall from each model's saved predictions when available.

## Source files

[khanghar_ai_project.py](khanghar_ai_project.py) preserves the original Colab export, including its fixed microscope checkpoint path. [OSMF_Classifier.ipynb](OSMF_Classifier.ipynb) reorganizes that export into runnable sections with no saved outputs. Section 11 uses the current run's microscope checkpoint by default. Set `saved_microscope` there to use an earlier checkpoint.
