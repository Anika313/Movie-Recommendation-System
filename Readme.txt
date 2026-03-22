🎬 Movie Recommendation System
🚀 Overview
Deep learning implementations of movie recommendation algorithms using MovieLens dataset. Features RBM, Autoencoder, and DNN models with comprehensive evaluation framework. ⭐

✨ Features
🔴 Restricted Boltzmann Machine (RBM) with multi-rating encoding

🟡 Autoencoder (AutoRec) architecture

📊 Full evaluation suite (RMSE, MAE, Hit Rate, Diversity, Novelty)

🎥 MovieLens Small dataset (100K ratings, 9K movies)

⚙️ Hyperparameter optimization via GridSearchCV

🏭 Production-ready Surprise library integration

🏃‍♂️ Quick Start
bash
pip install -r requirements.txt
python run_evaluation.py
🆚 Model Performance
Model	RMSE	Hit Rate @10	Diversity	🎯
RBM (Tuned)	1.281	16.4%	71.6%	🥇
AutoRec	2.013	0.5%	22.8%	🥈
📁 Repository Structure
text
📂 Movie_Recommandation_System_Using_DNN.ipynb     # DNN Model
📂 Movie_Recommendation_System_using_Autoencoders.ipynb  # AutoRec
📂 Movie_Recommendation_System_Using_RBM.ipynb     # RBM (Best)
📄 requirements.txt
📄 README.md
📈 Key Results
text
🔥 RBM Tuned: RMSE=1.2808, Coverage=100%, Novelty=45.2
⭐ AutoRec: RMSE=2.0127, Diversity=22.8%, Coverage=100%
🎮 Usage
Run any notebook directly in Colab/Jupyter:

✅ Install requirements

▶️ Execute cells sequentially

📋 View evaluation results + sample recommendations

Sample Output:

text
🎬 User 85 Recommendations:
1. South Park: Bigger, Longer & Uncut (4.8/5) ⭐⭐⭐⭐⭐
2. Matrix, The (4.7/5) ⭐⭐⭐⭐⭐
3. Shawshank Redemption (4.6/5) ⭐⭐⭐⭐⭐
🎥 Dataset
MovieLens Latest Small (ml-latest-small)

👥 610 users

🎞️ 9,742 movies

⭐ 100,836 ratings (0.5-5.0 scale)

🛠️ Tech Stack
text
🐍 Python 3.7+
🧠 TensorFlow 2.x
⚡ scikit-surprise 1.1.1
📊 NumPy, pandas, scipy