# Log Loss Calculator

Interactive multi-class log loss (cross-entropy) calculator: **https://myhlow.github.io/log-loss-calculator/**

- **Single prediction:** drag class probabilities, tap the true class, and watch the penalty move along the −ln p curve against the uniform ln K baseline.
- **Batch / CSV:** paste rows of probabilities plus the true class index to get the mean log loss, per-row losses and the worst row's share of the total (clip ε of 1e-15 like scikit-learn, 1e-7, or none).
- **Practice:** estimate −ln p for random predictions; within 0.05 counts as correct.
- Presets include the Kaggle LMSYS Chatbot Arena layout (A wins / B wins / tie), binary and up to 8 classes.

Single HTML file, no dependencies, nothing uploaded. Open a tab directly with `?tab=batch` or `?tab=quiz`.

Background: [Multi-Class Log Loss Explained: Math, MLE & Python Code](https://malcolmlow.com/2026/10/26/multiclass-log-loss-explained-cross-entropy-mle-python/) · More tools: [malcolmlow.com/tools](https://malcolmlow.com/tools/)

By [Malcolm Low](https://malcolmlow.com/about/). MIT licence.
