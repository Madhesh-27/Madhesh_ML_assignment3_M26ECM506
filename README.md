# ML Assignment 3: MLP vs CNN, Convolutional Autoencoders, SVM / Clustering on CIFAR10

**Author:** Madhesh | **Roll No.:** M26ECM506 | **Seed:** 26506 (digits of the roll number, in order)

Repository: https://github.com/Madhesh-27/Madhesh_ML_assignment3_M26ECM506

## Contents
| Question | Topic |
|---|---|
| Q1 | MLP vs CNN at matched parameter count; memorisation with noisy / random labels |
| Q2 | What the CNN's advantage rests on (pixel shuffling, colour removal) |
| Q3 | Convolutional autoencoders, reconstruction MSE vs linear-probe accuracy |

## Setup and run
```bash
git clone https://github.com/Madhesh-27/Madhesh_ML_assignment3_M26ECM506
cd Madhesh_ML_assignment3_M26ECM506
pip install -r requirements.txt
jupyter notebook ML_Assignment3.ipynb   # run cells in order: Q1 -> Q2 -> Q3
```
CIFAR10 is downloaded automatically by torchvision. The fixed 45,000 / 5,000 stratified train/val split is stored in `data/saved_split.npz`.

## Repository layout
```
ML_Assignment3.ipynb   executed notebook (code + printed outputs)
data/saved_split.npz   stratified 45,000 / 5,000 train/val split (seed 26506)
logs/                  result JSON / CSV files
figures/               PNG figures
report/                LaTeX source (main.tex) and the figures it uses
requirements.txt       Python dependencies
```

## Report and commit hash
The report (`report/main.tex`) cites the commit that contains the final code and results. Check it with:
```bash
git log --oneline
git show <hash-from-report>
```
