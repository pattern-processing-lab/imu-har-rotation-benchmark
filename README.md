# IMU HAR Rotation Benchmark

Code for the paper:

> **Rotation Augmentation as Approximate Sensor-Orientation Symmetry: A Subject-Independent Benchmark of Lightweight Inertial Human Activity Recognition Models**
> Koki Hirooka, Yuto Mimura, and Jungpil Shin (The University of Aizu)
> Manuscript submitted to *Symmetry* (MDPI).

The paper benchmarks inertial-only human activity recognition models (DeepConvLSTM, 1D ResNet, TinyHAR, an inertial Transformer, Mamba, LSTM, GRU, and a lightweight temporal convolutional network) on UTD-MHAD, USC-HAD, PAMAP2, and MM-Fit under subject-independent evaluation, with and without rotation augmentation.

## Status

The code will be released in this repository upon publication of the paper. It will include the preprocessing of the four datasets, the model implementations, the training and evaluation scripts, the job lists of all experiments, and the scripts that compute the statistics, tables, and figures of the paper.

During the review process, the code is available from the corresponding author upon request.
