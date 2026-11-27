# Assignment 6: Perceptron

CSCI 580 Artificial Intelligence, Fall 2026
Geraldo Castro

This folder has my work for the perceptron assignment. A single neuron learns to separate the two groups of points in `data.csv`, first with the heuristic perceptron update and then with a sigmoid neuron trained by stochastic gradient descent.

## Files

| File | What it is |
|---|---|
| `Assignment6_Perceptron.ipynb` | All the code and plots (runs top to bottom) |
| `data.csv` | The dataset (100 points: x1, x2, label) |
| `CSCI580_A6_Report_Geraldo_Castro.pdf` | Report with code snippets, plots and analysis |
| `figures/` | The plots saved by the notebook |

## What's in the notebook

* **Part 1:** heuristic perceptron with step function. Learning rates 0.01, 0.1 and 1 for 65 iterations (red = initial line, dashed green = each iteration, black = final), plus a longer run up to 500 iterations.
* **Part 2:** sigmoid neuron with SGD. Main run with lr = 0.1 and 100 epochs with the log loss error plot, then a grid of learning rates (0.01, 0.1, 1) and epochs (100, 1000).
* **Extra credit:** weights and bias vs epoch, full-dataset gradient magnitude vs epoch, and a creative look at how the order of the data makes SGD zig-zag inside each epoch.

## Main results

| Method | Setting | Result |
|---|---|---|
| Heuristic | lr 0.01 / 0.1 / 1, 65 iterations | 15 / 21 / 25 misclassified at the end (best was 7 for all three) |
| Heuristic | any lr, 500 iterations | settles at 9 misclassified |
| SGD | lr 0.1, 100 epochs | log loss 0.162, accuracy 93% |
| SGD | lr 0.1, 1000 epochs | log loss 0.138, accuracy 94% (best of all runs) |

The data is not linearly separable (I checked with a linear program), so no straight line can get 100%.
