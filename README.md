# 🗑️ Waste Generation Predictor
### SEED ML Internship — Project 4

---

## 📁 Files in This Project

| File | What it does |
|------|-------------|
| `waste_prediction_notebook.ipynb` | Jupyter notebook — trains the model step by step |
| `waste_app.py` | Streamlit web app — interactive prediction interface |
| `project4_waste_generation.csv` | The dataset (10,000 rows) |
| `waste_model.pkl` | Saved trained model (created when you run the notebook) |
| `label_encoder.pkl` | Saves neighborhood name encoding (created when you run the notebook) |

---

## 🚀 How to Run

### Step 1: Install Required Libraries
Open your terminal and run:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib streamlit notebook
```

### Step 2: Run the Jupyter Notebook (Train the Model)
```bash
jupyter notebook waste_prediction_notebook.ipynb
```
- Run all cells from top to bottom
- This will train the model and save `waste_model.pkl` and `label_encoder.pkl`

### Step 3: Run the Streamlit App
```bash
streamlit run waste_app.py
```
- A browser window will open automatically
- If not, go to: http://localhost:8501

---

## 📊 Model Performance

| Model | R² Score | MAE |
|-------|----------|-----|
| Linear Regression | ~0.50 | ~500 kg |
| **Random Forest** ✅ | **~0.91** | **~161 kg** |
| Gradient Boosting | ~0.88 | ~200 kg |

**Random Forest was chosen as the best model with 91% accuracy!**

---

## 💡 Tips for Beginners

1. **R² Score**: Between 0 and 1. Closer to 1 = better model
2. **MAE**: Average error in kg. Lower = better
3. **Random Forest**: Works like asking 100 different "experts" and taking a vote
4. **Feature Importance**: Tells you which factors matter most for predictions

---

## 🌿 Built for SEED ML Internship · Cameroon, North-West Region
