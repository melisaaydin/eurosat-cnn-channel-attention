# EuroSAT Satellite Image Classification

A comparative deep learning study of a Baseline Convolutional Neural Network (CNN) and a Squeeze-and-Excitation (SE) Channel Attention CNN for satellite image classification.

## Project Objective

The objective of this project is to investigate whether incorporating a channel attention mechanism into a CNN improves land use and land cover classification performance.

Both models are trained from scratch using the same dataset partitions and training configuration.

## Dataset

The EuroSAT RGB dataset consists of satellite images collected from Sentinel-2 imagery.

| Property | Value |
|---|---|
| Total Images | 27,000 |
| Number of Classes | 10 |
| Image Resolution | 64 × 64 |
| Color Channels | RGB |
| Training Set | 18,900 (70%) |
| Validation Set | 4,050 (15%) |
| Test Set | 4,050 (15%) |

Stratified sampling is used to preserve class proportions across all dataset partitions.

## Technologies

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Model Architectures

### Baseline CNN

- Three convolutional blocks
- Six convolutional layers
- 32, 64, and 128 filters
- Batch normalization
- ReLU activation
- Max pooling
- Global average pooling
- Fully connected classification layers
- Dropout
- Softmax output

### Channel Attention CNN

The second model extends the baseline architecture with a Squeeze-and-Excitation block that dynamically recalibrates feature channels.

The SE block introduces 4,240 additional trainable parameters, increasing the total model size by approximately 1.38%.

## Training Configuration

| Hyperparameter | Value |
|---|---|
| Random Seed | 42 |
| Batch Size | 32 |
| Maximum Epochs | 30 |
| Optimizer | Adam |
| Initial Learning Rate | 0.001 |
| Loss Function | Sparse Categorical Crossentropy |
| Dropout Rate | 0.4 |
| Early Stopping Patience | 5 |
| Learning Rate Reduction Factor | 0.5 |
| SE Reduction Ratio | 8 |

## Experimental Results

The following results were obtained from the checkpoints selected according to minimum validation loss.

| Metric | Baseline CNN | Attention CNN |
|---|---:|---:|
| Total Parameters | 306,154 | 310,394 |
| Trainable Parameters | 305,258 | 309,498 |
| Completed Epochs | 19 | 19 |
| Best Epoch | 14 | 14 |
| Training Accuracy | 94.42% | 94.65% |
| Validation Accuracy | 93.60% | 93.04% |
| Validation Loss | 0.177197 | 0.185798 |
| Training Time | 5.98 min | 5.97 min |

### Preliminary Findings

Both models achieved validation accuracy above 93%.

The attention-enhanced model demonstrated slightly higher training accuracy, while the baseline model achieved better validation accuracy and lower validation loss.

The current results do not demonstrate a validation performance improvement from the SE block. Further evaluation on the independent test set is required.

## Project Progress

- [x] Dataset acquisition
- [x] Exploratory data analysis
- [x] Class distribution analysis
- [x] RGB and pixel analysis
- [x] Stratified dataset splitting
- [x] File overlap checks
- [x] Image normalization
- [x] TensorFlow data pipelines
- [x] Data augmentation
- [x] Baseline CNN implementation
- [x] Channel Attention CNN implementation
- [x] Model training
- [x] Learning curves
- [x] Preliminary overfitting analysis
- [ ] Test set evaluation
- [ ] Precision, recall, and F1-score
- [ ] Confusion matrices
- [ ] Misclassification analysis
- [ ] Channel attention visualization
- [ ] Final model comparison
- [ ] Discussion and conclusion

## Reproducibility

The experiments use a fixed random seed, stratified dataset partitions, identical training configurations, and validation-based model checkpointing.

The dataset is downloaded during notebook execution. Trained model checkpoints and training histories are stored separately in Google Drive.

Exact numerical results may vary depending on hardware, software versions, and nondeterministic operations.

## References

- EuroSAT Dataset: https://github.com/phelber/EuroSAT
- EuroSAT RGB Dataset: https://zenodo.org/records/7711810
- Squeeze-and-Excitation Networks: https://arxiv.org/abs/1709.01507
- TensorFlow Documentation: https://www.tensorflow.org/

## Project Status

In development — model training completed, final evaluation pending.

