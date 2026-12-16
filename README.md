# Healigram

**Live demo:** https://healigram.vercel.app

AI-powered heart disease (coronary artery disease) risk prediction. A Random Forest + XGBoost ensemble trained on 68,700+ patient records (0.80 ROC-AUC, 89% recall at the screening threshold) is fused 60/40 with a ResNet18 CNN that reads ECG images.

**Stack:** Next.js, Flask, scikit-learn, XGBoost, PyTorch (ResNet18), Supabase

