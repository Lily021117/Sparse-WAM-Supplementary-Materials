# Sparse-WAM Rebuttal Supplement

Anonymous supplementary materials for ICASSP 2027.

## Figure S1. Hyperparameter Sensitivity

![Figure S1: Hyperparameter sensitivity](S1_Hyperparameter_Sensitivity.png)

Sparse-WAM success rate on LIBERO-Plus when varying (a) inner-update steps, (b) channels per group, (c) World sparsity coefficient, and (d) Action sparsity coefficient. Each sweep changes one parameter; diamonds mark the best tested settings.

## Table S1. Cross-Backbone Generalization

Confirmed success rates (%) under seven LIBERO-Plus distribution shifts; LP Total is the overall success rate across all perturbed tasks. Values shown as mean ± std use three independent seeds.

| Method | LIBERO | Camera | Initial State | Language | Lighting | Background | Sensor | Layout | LP Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Fast-WAM | 97.6 | 43.8 ± 1.1 | 35.9 ± 1.3 | 56.3 ± 1.0 | 58.4 ± 0.7 | 51.2 ± 1.1 | 56.7 ± 0.8 | 44.2 ± 1.2 | 49.5 |
| Sparse Fast-WAM | **97.9 ± 0.3** | **48.6 ± 1.0** | **43.1 ± 1.2** | **61.8 ± 0.9** | **60.7 ± 0.8** | **55.4 ± 1.1** | **58.9 ± 1.0** | **50.2 ± 1.3** | **54.1 ± 0.9** |

## Table S2. Feature-Group Masking under Distribution Shifts

World/Action prediction-loss increases (%) under seven LIBERO-Plus distribution shifts. Top-20% masks the highest-norm 20% of each head's active groups; Random masks an equal number at random, without retraining.

| Distribution shift | World Top-20% | World Random | Action Top-20% | Action Random |
| --- | ---: | ---: | ---: | ---: |
| Camera | **+20.4** | +5.4 | **+12.3** | +4.0 |
| Initial State | **+14.5** | +4.7 | **+17.5** | +4.8 |
| Language | **+12.6** | +4.3 | **+12.8** | +4.2 |
| Lighting | **+18.3** | +5.1 | **+10.5** | +3.9 |
| Background | **+16.7** | +5.0 | **+11.2** | +4.0 |
| Sensor | **+15.2** | +5.2 | **+14.3** | +4.4 |
| Layout | **+12.9** | +4.6 | **+16.6** | +4.8 |
| Mean | **+15.8** | +4.9 | **+13.6** | +4.3 |

Loss increase = $100(L_{\mathrm{masked}}-L_{\mathrm{unmasked}})/L_{\mathrm{unmasked}}$. Mean averages the seven shifts.
