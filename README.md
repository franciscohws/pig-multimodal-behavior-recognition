# Multimodal Pig Behavior Recognition Using Accelerometer and Audio Sensors

This repository provides a Jupyter notebook documenting experiments for pig
behavior recognition using wearable triaxial accelerometer and audio sensors
under commercial production conditions.

The notebook evaluates accelerometer-based, audio-based, and multimodal
late-fusion approaches for four behavioral classes: lying, eating, walking, and
drinking.

## Which results correspond to the manuscript

**All results reported in the manuscript come from the fully nested fusion**,
in which the class-specific fusion weights of both modalities are estimated from
inner leave-one-animal-out predictions among the seven training animals of each
outer fold. No window from the outer test animal participates in weight
estimation; the notebook asserts this condition explicitly before computing the
weights.

The published values are:

| Metric | Value |
|---|---|
| Accuracy | 0.9602 |
| Macro-F1 | 0.9162 |
| Weighted F1 | 0.9594 |
| Mean animal-level macro-F1 | 0.9141 ± 0.0163 |

For transparency, the notebook also computes a **shortcut** variant, in which
the audio weights are taken from the outer leave-one-animal-out predictions of
the other seven animals. Those predictions come from models trained with the
outer test animal in their training set, so the shortcut does not satisfy the
nesting condition and **is not the source of any value reported in the
manuscript**. It is retained only so that the two can be compared: the nested
variant scores higher (0.9162 against 0.9128 in macro-F1), and the two differ in
21 of the 6,285 paired windows.

## Dataset

The processed dataset is available on Zenodo:

**DOI:** [10.5281/zenodo.22900705](https://doi.org/10.5281/zenodo.22900705)

The dataset includes:

- 7,892 processed 5-second accelerometer windows;
- 6,285 synchronized audio–accelerometer samples;
- 6,285 corresponding 5-second WAV audio files;
- 6,285 log-Mel spectrogram files;
- metadata linking accelerometer windows, audio files, and spectrograms;
- a class dictionary and file manifest.

| Class | Description |
|---|---|
| lying | Awake lying and sleeping, combining the original labels `deitadoac` and `dormindo` |
| eating | Feeding behavior |
| walking | Walking behavior |
| drinking | Water intake behavior |

Dataset files are downloaded separately and are not included in this repository.

**Note on file naming.** The log-Mel directory is named `logmel_512`, a name
inherited from preliminary experiments that used 512 Mel bands. The released
spectrograms have **128** Mel bands, as described in the manuscript and in the
dataset record. The directory name does not reflect the content.

**Note on class counts.** Annotation was carried out throughout the recordings
with priority given to the rarer behaviors, targeting 800 to 1,200 windows per
animal. The per-class counts are therefore not ethological estimates of the
behavioral time budget: locomotion and water intake are over-represented
relative to their natural frequency.

## Notebook

**`multimodal_fusion_accelerometer_audio.ipynb`**

The notebook contains the experimental code, explanatory Markdown cells, and
saved outputs. It covers:

- Dataset inspection and class distributions.
- Preliminary feature selection (Algorithm 1): L1-regularized multiclass
  logistic regression followed by sequential Random Forest removal, reducing a
  49-descriptor candidate set to the 46 features used by MDRF-CS. This stage
  used all eight animals and is **not** nested inside the outer evaluation
  folds; it removed only the three descriptors added as candidates for the
  screening, leaving the 46 reported features unchanged.
- Accelerometer feature extraction, circular-shift augmentation, and MDRF-CS
  evaluation under leave-one-animal-out validation.
- Accelerometry reference methods: AD-BL-SMOTE plus MLP, the Arablouei filter
  bank, a GRU over the raw signal, and ConvTran.
- An embedded-oriented Random Forest variant with 100 trees.
- Feature importance ranking.
- LMAAN training under outer leave-one-animal-out validation.
- Pretrained bioacoustic comparisons: AST (frozen and fine-tuned),
  EfficientAT MN40, and PANNs CNN14.
- Inner out-of-fold predictions for both modalities, used for fusion-weight
  estimation.
- Eight late-fusion strategies, paired animal-level statistical comparisons with
  Holm correction, and paired bootstrap confidence intervals.
- Class-specific fusion gains and the distribution of missing audio recordings.

## Requirements

A Python environment with Jupyter Notebook or JupyterLab is required.
Dependencies used across the experiments include:

- NumPy, pandas, and SciPy;
- scikit-learn and joblib;
- Matplotlib and seaborn;
- PyTorch;
- Transformers;
- librosa, soundfile, and torchlibrosa.

The EfficientAT and PANNs experiments also use external model repositories and
pretrained checkpoints, as specified in their respective cells. Downloading
these resources requires an internet connection.

A CUDA-capable GPU is recommended for neural-network training.

## Dataset setup

1. Download and extract the dataset from Zenodo.
2. Open the notebook.
3. Update the local paths in the cells you intend to run, including `BASE`,
   `CSV`, `LOGMEL`, and `WAVDIR`, where applicable.
4. Run the preparation cells required by the selected experiment.

The notebook retains absolute paths from the original Windows machines on which
the experiments were run, and these differ between cells. There is no
centralized configuration file, so paths must be checked in each relevant cell
before execution.

The main accelerometer file is:

`dataset_treinamento_suinos.csv`

The `janela` column identifies each window and is used to pair modalities.

Several experimental cells expect audio and spectrogram filenames to contain
only the numeric window identifier, for example:

- `6006.wav`
- `6006.npy`

If the downloaded files include prefixes, consult the dataset metadata and file
manifest to establish the correspondence and adapt the filenames or loading code
before running those cells.

## Evaluation protocol

Experiments use leave-one-animal-out (LOAO) validation, holding out one animal
for testing in each outer fold. Within each outer fold, no window from the test
animal is used for model fitting, checkpoint selection, or fusion-weight
estimation. The preliminary feature-selection stage described above is the one
exception to full nesting, and is reported as such in the manuscript.

Accelerometer-only experiments may use all 7,892 accelerometer windows. Audio
and paired multimodal experiments use the corresponding synchronized subset of
6,285 windows.

Two forms of performance reporting are distinguished:

- **Pooled metrics:** calculated after combining held-out predictions across
  animals.
- **Per-animal metrics:** calculated separately for each animal and summarized
  as mean ± standard deviation.

These summaries are not interchangeable. Paired statistical comparisons use
animal-level scores.

## Saved outputs and execution

Saved outputs document previous experimental runs and can be inspected without
rerunning the notebook.

Training cells can be computationally expensive, especially those generating
nested out-of-fold predictions. Run the relevant experiment sections and their
prerequisites rather than executing the entire notebook indiscriminately.

Local datasets, dependency versions, hardware, and random seeds may affect
reproduced results. Some cells save files with fixed names, which may overwrite
outputs from earlier runs.

## Citation

If you use this code or dataset, please cite the associated manuscript and the
Zenodo dataset:

[https://doi.org/10.5281/zenodo.22900705](https://doi.org/10.5281/zenodo.22900705)

## License

The code is released under the MIT License.
