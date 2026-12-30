# Path predictors (test drives, mean of 3 seeds)

Test drives of TartanDrive.
Same data, splits, 12-trial search. Path error in metres (lower is better), warning AP (higher is better).

| Model | err 1s | err 2s | err 3s | AP 1s | AP 2s | AP 3s | camera-only AP 3s | params |
|---|---|---|---|---|---|---|---|---|
| Ours (GRU) | 1.51 | 3.21 | 5.31 | 0.814 | 0.722 | 0.704 | 0.349 | 412,963 |
| Transformer | 1.46 | 3.20 | 5.27 | 0.800 | 0.738 | 0.723 | 0.346 | 70,019 |
| MLP | 1.50 | 3.29 | 5.39 | 0.822 | 0.742 | 0.718 | 0.356 | 44,690 |
| TCN | 1.49 | 3.28 | 5.39 | 0.824 | 0.723 | 0.699 | 0.339 | 154,130 |
| LSTM | 1.55 | 3.22 | 5.30 | 0.817 | 0.730 | 0.719 | 0.328 | 101,251 |
| Linear | 1.92 | 4.07 | 6.48 | 0.800 | 0.735 | 0.717 | 0.317 | 3,636 |
| Rule: keep mean motion | 2.08 | 4.41 | 7.01 | 0.755 | 0.635 | 0.581 | 0.297 | 0 |
| Rule: keep last motion | 2.15 | 4.52 | 7.16 | 0.783 | 0.648 | 0.607 | 0.340 | 0 |
| Rule: keep straight | 2.29 | 4.81 | 7.50 | 0.652 | 0.600 | 0.601 | 0.273 | 0 |

Reading: the learned predictors are tied (within seed-to-seed spread); ours is not the best. All beat the fixed rules on path error.
The extra picture description did not help in any search.
