# Skin Cancer Classification with CNN

A deep learning project that classifies skin lesion images using a Convolutional Neural Network, with a Streamlit web application for easy image upload and diagnosis support.

---

## English

### About

This project builds a CNN model to classify skin cancer types from lesion images, providing an AI-assisted tool that can support early detection. A Streamlit web application allows users to upload an image and receive a classification result instantly.

### Features

- CNN-based skin lesion image classification
- Streamlit web application for real-time predictions
- Easy-to-use upload interface — no coding required to use the app

### Dataset

The dataset used for training is the **Skin Cancer MNIST: HAM10000** dataset (or similar skin lesion dataset), which contains dermoscopy images of various skin lesion types.

Training details and class labels are available in the Jupyter Notebook: `Deri Kanseri Sınıflandırma.ipynb`.

### Model Architecture

A custom Sequential CNN built with TensorFlow/Keras:

- Multiple `Conv2D` layers with `ReLU` activation
- `MaxPooling2D` layers for spatial downsampling
- `Flatten` + `Dense` layers
- Softmax output layer for multi-class classification

Saved model: `my_cnn_model.h5`

### How to Run

**1. Install dependencies**
```bash
pip install -r requirements.txt
```

**2. Ensure the model file is present**

Place `my_cnn_model.h5` in the project root directory. Without it, the app cannot run.

> If the model file is large, you may need to use [Git LFS](https://git-lfs.github.com/) to store it on GitHub.

**3. Launch the Streamlit app**
```bash
streamlit run app.py
```

Upload a skin lesion image through the web interface to receive the classification result.

### Project Structure

```
├── app.py                              # Streamlit web application
├── my_cnn_model.h5                     # Trained CNN model
├── Deri Kanseri Sınıflandırma.ipynb    # Training notebook (Turkish)
├── requirements.txt
└── README.md
```

### Requirements

```
tensorflow
keras
streamlit
pillow
numpy
```

---

## Türkçe

### Hakkında

Bu proje, lezyon görüntülerinden deri kanseri türlerini sınıflandırmak için bir CNN modeli oluşturur ve erken tespiti destekleyebilecek yapay zeka destekli bir araç sunar. Streamlit web uygulaması, kullanıcıların görüntü yükleyerek anında sınıflandırma sonucu almasına olanak tanır.

### Özellikler

- CNN tabanlı cilt lezyonu görüntüsü sınıflandırması
- Gerçek zamanlı tahminler için Streamlit web uygulaması
- Kullanımı kolay yükleme arayüzü — uygulamayı kullanmak için kodlama gerekmez

### Veri Seti

Eğitim için kullanılan veri seti, çeşitli cilt lezyonu türlerinin dermoskopi görüntülerini içeren **Skin Cancer MNIST: HAM10000** veri kümesidir (veya benzer bir cilt lezyonu veri seti).

Eğitim detayları ve sınıf etiketleri Jupyter Notebook'ta mevcuttur: `Deri Kanseri Sınıflandırma.ipynb`.

### Model Mimarisi

TensorFlow/Keras ile oluşturulmuş özel Sequential CNN:

- `ReLU` aktivasyonlu birden fazla `Conv2D` katmanı
- Uzamsal küçültme için `MaxPooling2D` katmanları
- `Flatten` + `Dense` katmanları
- Çok sınıflı sınıflandırma için Softmax çıkış katmanı

Kaydedilen model: `my_cnn_model.h5`

### Nasıl Çalıştırılır

**1. Bağımlılıkları yükleyin**
```bash
pip install -r requirements.txt
```

**2. Model dosyasının mevcut olduğundan emin olun**

`my_cnn_model.h5` dosyasını proje kök dizinine yerleştirin. Bu dosya olmadan uygulama çalışmaz.

> Model dosyası büyükse, GitHub'da saklamak için [Git LFS](https://git-lfs.github.com/) kullanmanız gerekebilir.

**3. Streamlit uygulamasını başlatın**
```bash
streamlit run app.py
```

Sınıflandırma sonucunu almak için web arayüzü üzerinden bir cilt lezyonu görüntüsü yükleyin.

### Proje Yapısı

```
├── app.py                              # Streamlit web uygulaması
├── my_cnn_model.h5                     # Eğitilmiş CNN modeli
├── Deri Kanseri Sınıflandırma.ipynb    # Eğitim not defteri (Türkçe)
├── requirements.txt
└── README.md
```

### Gereksinimler

```
tensorflow
keras
streamlit
pillow
numpy
```
