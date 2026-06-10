⚾ Baseball Pitch Prediction Framework
An advanced data science framework designed to predict the next pitch family (FAST, BREAKING, or SLOWER) using situational game contexts, player profiles, and chronological sequence memory. This project implements a rigorous evaluation methodology, comparing rule-based cascading heuristics against cost-sensitive machine learning architectures to maximize Macro F1-score.

📌 Project Architecture
The repository is structured as a progressive pipeline across separate notebooks:

Notebook 1 & 2: Data ingestion, cleaning, and structural formatting.

Notebook 3: Feature engineering, temporal sequence creation (Lag 1 through 5), and feature grouping.

Notebook 4: Baseline implementation and cascading evaluation.

Notebook 5: Advanced model exploration (Random Forest, LightGBM, and Deep Learning).

🚀 Key Insights & Metrics
The 4-Lag Sweet Spot: Ablation studies prove that a 4-pitch sequential window represents the optimal memory horizon—perfectly capturing a single batter matchup without introducing noisy data from previous hitters.

Context Ablation Dominance: Removing Game Context (Score, Inning, Outs) causes the steepest performance drops, proving that macro-level game situations dictate pitch selection far more than micro-level features like the immediate balls-and-strikes count.

Familiarity Overfitting: Removing same-day batter-vs-pitcher faceoff counts unlocked massive performance gains, revealing that the feature acted as predictive noise that caused standard estimators to severely overfit.
