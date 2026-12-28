# Mapping tin and tungsten deposits with machine learning

Can geophysical surveys alone show where tin and tungsten deposits are likely in northeast Tasmania? This project trains a neural network on seven survey layers and tests it on areas it has never seen.

Full analysis: [tin_tungsten_prospectivity.ipynb](tin_tungsten_prospectivity.ipynb)

Final project for Physics 5680, Big Data Analytics for Physics, Ohio State University, Autumn 2026.

## Results

Scores on held-out test areas containing 52 known deposits:

| Model | ROC AUC | Precision-recall AUC, relative to chance | Share of map needed to capture 90% of deposits |
|---|---|---|---|
| **Neural network with Monte Carlo dropout** | **0.929** | **12.4x** | **15.2%** |
| Logistic regression | 0.912 | 8.2x | 19.3% |
| Gradient-boosted trees | 0.818 | 6.5x | 51.3% |

**The model I selected was not the best one.** My selection rule, set before I opened the test set, picked the boosted trees because they scored 126 times chance on validation. They fell to 6.5 times on test. Their validation score came from a few deposits at block edges, right next to training deposits. The neural network was the stronger model on new ground.

![Maps of predicted prospectivity, uncertainty, and the training, validation and test blocks](figures/prospectivity_map.png)

## Data

- About 4 million grid cells at 50 m spacing, with 208 known deposits
- Seven layers: magnetic intensity and its vertical derivative, gravity and its vertical derivative, potassium, thorium, and uranium
- Deposit records from the Mineral Resources Tasmania occurrence database

The data files are not included in this repository, so the notebook shows saved results but will not run without them.

## Method

1. Split the map into 5 km blocks (60% train, 20% validation, 20% test) so nearby cells mostly stay together.
2. Train on all training deposits plus a sample of background cells, since deposits are only about 1 cell in 17,000.
3. Compare the models on ROC AUC, precision-recall AUC, and the share of deposits captured, with paired bootstrap tests.
4. Use Monte Carlo dropout to estimate the network's uncertainty.

## Limitations

- Blocks have no buffer between them, so some deposits sit close to training deposits.
- Unlabeled cells may contain undiscovered deposits.
- The uncertainty estimate is only a weak sign of unfamiliar geology (rank correlation about 0.2 to 0.3).
- High scores mark places that resemble known deposits. They do not confirm a deposit.

## Tools

Python, Keras, scikit-learn, pandas, matplotlib, Ohio Supercomputer Center
