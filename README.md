# Healigram

**Live demo:** https://healigram.vercel.app

AI-powered heart disease (coronary artery disease) risk prediction. A Random Forest + XGBoost ensemble trained on 68,700+ patient records (0.80 ROC-AUC, 89% recall at the screening threshold) is fused 60/40 with a ResNet18 CNN that reads ECG images.

**Stack:** Next.js, Flask, scikit-learn, XGBoost, PyTorch (ResNet18), Supabase

**Team project.** My contributions:
- Worked on the Random Forest + XGBoost ensemble that predicts risk from patient health data
- Calibrated the risk thresholds for the 3-tier risk display
- Built the prediction UI: auto-detected input modes, confidence ring, PDF reports
- Added 4-language support and voice input
- Fixed Supabase authentication

---
