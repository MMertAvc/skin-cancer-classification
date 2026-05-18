# Skin Cancer Classification

Basit bir Streamlit uygulaması ile cilt kanseri sınıflandırması yapan bir proje.

## İçerik

- `app.py`: Streamlit ile kullanıcıdan resim alır, CNN modelini kullanarak sınıflandırma yapar.
- `Deri Kanseri Sınıflandırma.ipynb`: Proje için hazırlanmış Jupyter Notebook.

## Gereksinimler

Python ortamında aşağıdaki paketleri yükleyin:

```bash
pip install -r requirements.txt
```

## Çalıştırma

```bash
streamlit run app.py
```

## Dikkat

- `app.py` içinde `my_cnn_model.h5` modeli yükleniyor. Bu dosya bu depoda yoksa uygulama çalışmaz.
- Model dosyanız varsa proje kök dizinine ekleyin. Model dosyası büyükse GitHub'a yükleme için Git LFS kullanmanız gerekebilir.
