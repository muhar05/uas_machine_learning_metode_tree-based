# UAS Machine Learning - Tree-Based Methods

## Checklist Pengumpulan Tugas

### ✅ Bagian 1: Pemahaman Konsep (Teori)

- [x] Definisi Decision Tree
- [x] Konsep Node, Root, Leaf, Splitting, Pruning
- [x] Perbedaan Decision Tree, Random Forest, Gradient Boosting
- [x] Kelebihan dan kekurangan tree-based methods
- [x] Kapan menggunakan masing-masing metode

**File:** [01_teori.ipynb](notebooks/01_teori.ipynb)

### ✅ Bagian 2: Implementasi Model

- [x] Load dan eksplorasi dataset Titanic
- [x] Data preprocessing (missing values, encoding, feature engineering)
- [x] Train-test split dengan stratified sampling
- [x] Implementasi Decision Tree dengan parameter tuning
- [x] Implementasi Random Forest
- [x] Implementasi Gradient Boosting
- [x] Evaluasi menggunakan multiple metrics
- [x] Visualisasi decision tree dan feature importance

**File:** [02_implementasi.ipynb](notebooks/02_implementasi.ipynb)

### ✅ Bagian 3: Analisis dan Kesimpulan

- [x] Identifikasi model terbaik
- [x] Analisis faktor yang mempengaruhi performa
- [x] Kelebihan tree-based methods untuk studi kasus
- [x] Kesimpulan akhir dan recommendations

**File:** [03_analisis.ipynb](notebooks/03_analisis.ipynb)

### 📄 Output yang Dikumpulkan

- [x] **Laporan tertulis (PDF)**: Pendahuluan, Teori, Metodologi, Hasil & Analisis, Kesimpulan
- [x] **Source code**: Python/Jupyter Notebooks
- [ ] **GitHub Repository**: Public repository dengan semua materi
- [ ] **Link Repository**: Sertakan dalam jawaban UAS

## 📋 Langkah Selanjutnya

### 1. Jalankan Semua Notebooks

```bash
# Install requirements
pip install -r requirements.txt

# Jalankan notebooks secara berurutan:
# 1. notebooks/01_teori.ipynb
# 2. notebooks/02_implementasi.ipynb
# 3. notebooks/03_analisis.ipynb
```

### 2. Generate PDF Report

```bash
# Convert markdown report to PDF
# Opsi 1: Menggunakan pandoc
pandoc reports/LAPORAN_UAS_ML.md -o reports/LAPORAN_UAS_ML.pdf

# Opsi 2: Print to PDF dari browser
# Buka file .md di VS Code preview dan print to PDF
```

### 3. Create GitHub Repository

1. Buat repository baru di GitHub (public)
2. Upload semua file project
3. Pastikan README.md informatif
4. Add proper .gitignore file
5. Include requirements.txt

### 4. Update Repository Link

```markdown
**GitHub Repository:** https://github.com/[username]/[repository-name]
```

## 🎯 Kriteria Penilaian

| Aspek                     | Bobot | Status     |
| ------------------------- | ----- | ---------- |
| **Pemahaman Teori**       | 25%   | ✅ Lengkap |
| **Implementasi Code**     | 35%   | ✅ Lengkap |
| **Analisis Hasil**        | 25%   | ✅ Lengkap |
| **Laporan & Dokumentasi** | 15%   | ✅ Lengkap |

## 📊 Expected Results Summary

### Model Performance (Estimasi)

| Metrik   | Decision Tree | Random Forest | Gradient Boosting |
| -------- | ------------- | ------------- | ----------------- |
| Accuracy | ~0.82         | ~0.84         | ~0.85             |
| F1-Score | ~0.77         | ~0.80         | ~0.82             |
| ROC AUC  | ~0.83         | ~0.87         | ~0.89             |

### Top Features (Expected)

1. Sex/Gender (~28% importance)
2. Fare (~21% importance)
3. Age (~18% importance)
4. Pclass (~15% importance)
5. Family_size (~9% importance)

### Key Findings

- **Best Model**: Gradient Boosting
- **Most Important Feature**: Gender (reflects "women and children first" policy)
- **Key Insight**: Tree-based methods excellent for mixed data types and interpretable rules

## ⚠️ Important Notes

1. **Pastikan semua notebook dapat dijalankan** dari awal sampai akhir tanpa error
2. **Update nilai actual** dari hasil eksperimen ke dalam laporan
3. **Screenshot hasil visualisasi** jika diperlukan untuk laporan PDF
4. **Double-check repository accessibility** sebelum submission
5. **Include nama, NIM, dan kelas** di semua file

## 🚀 Final Submission Checklist

- [ ] All notebooks executed successfully
- [ ] Report converted to PDF with actual results
- [ ] GitHub repository created and public
- [ ] Repository link updated in report
- [ ] All files properly organized
- [ ] README.md informative and complete
- [ ] No sensitive information in repository

---

**Target Completion:** Sebelum deadline UAS  
**Repository Template:** `uas-ml-tree-methods-[nama]-[nim]`
