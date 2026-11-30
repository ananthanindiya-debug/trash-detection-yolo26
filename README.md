# Sistem Deteksi Kondisi Tempat Sampah Menggunakan YOLO26

**Aplikasi berbasis browser untuk mendeteksi kondisi tempat sampah ke
dalam dua kategori, yaitu kosong dan penuh.**

**Teknologi utama:** Artificial Intelligence (AI) · Computer Vision ·
Object Detection · YOLO26 · ONNX

[🇮🇩 Bahasa Indonesia | 🇬🇧 English](#bahasa-indonesia) \| [🇬🇧 English](#english)

------------------------------------------------------------------------

# 🇮🇩 Bahasa Indonesia

## Apa itu proyek ini?

Proyek ini merupakan aplikasi **Artificial Intelligence (AI)** dan
**Computer Vision** yang dikembangkan untuk mendeteksi kondisi tempat
sampah menggunakan model **YOLO26**. Sistem mengenali dua kategori
objek, yaitu **kosong** dan **penuh**, berdasarkan gambar yang dipilih
pengguna.

Dataset disiapkan dan dianotasi menggunakan **Roboflow**. Model dilatih
dan dievaluasi melalui **Google Colab**, kemudian diekspor ke format
**ONNX** agar dapat digunakan pada website berbasis HTML, CSS, dan
JavaScript.

Proses deteksi dilakukan langsung melalui browser menggunakan model ONNX
yang dimuat oleh aplikasi.

## Tujuan

- Menerapkan teknologi AI dan Computer Vision untuk mendeteksi kondisi
  tempat sampah.
- Mempelajari tahapan pengumpulan dataset, anotasi, training, dan
  evaluasi model YOLO26.
- Mengintegrasikan model hasil training ke dalam website.
- Menampilkan hasil deteksi berupa nama kelas, bounding box, dan
  confidence score.

## Kategori deteksi

| Kelas    | Keterangan                                                                          |
|----------|-------------------------------------------------------------------------------------|
| `kosong` | Tempat sampah yang terlihat kosong atau hanya berisi sedikit sampah.                |
| `penuh`  | Tempat sampah yang terlihat telah terisi banyak sampah atau mencapai kondisi penuh. |

## Fitur utama

- **Deteksi objek:** mengenali tempat sampah dalam kategori kosong dan
  penuh.
- **Pengujian gambar:** pengguna dapat memilih gambar dari perangkat
  untuk diperiksa.
- **Bounding box:** menampilkan kotak pada objek yang terdeteksi.
- **Label kelas:** menampilkan kategori hasil deteksi.
- **Confidence score:** menampilkan tingkat keyakinan model terhadap
  prediksi.
- **Tampilan berbasis browser:** aplikasi dapat digunakan melalui
  website setelah dipublikasikan.
- **Pemilihan model ONNX:** aplikasi memuat model yang telah disiapkan
  pada folder proyek.

## Teknologi yang digunakan

| Teknologi                                                                     | Fungsi dalam proyek                                           |
|-------------------------------------------------------------------------------|---------------------------------------------------------------|
| [Ultralytics YOLO26](https://docs.ultralytics.com/models/yolo26/)             | Model AI yang digunakan untuk melakukan object detection.     |
| [Roboflow](https://roboflow.com/)                                             | Mengelola dataset serta melakukan anotasi gambar.             |
| [Google Colab](https://colab.research.google.com/)                            | Menjalankan proses training dan evaluasi model.               |
| [ONNX](https://onnx.ai/)                                                      | Format model yang digunakan pada aplikasi browser.            |
| [`@ultralytics/yolo`](https://github.com/ultralytics/inference/tree/main/web) | Library browser untuk memuat model dan menjalankan inferensi. |
| HTML                                                                          | Menyusun struktur halaman website.                            |
| CSS                                                                           | Mengatur tampilan dan tata letak website.                     |
| JavaScript                                                                    | Mengatur pemuatan model serta proses deteksi.                 |
| GitHub Pages                                                                  | Mempublikasikan website agar dapat diakses secara online.     |

## Alur kerja proyek

1.  **Pengumpulan dataset** — mengumpulkan gambar tempat sampah dalam
    kondisi kosong dan penuh.
2.  **Anotasi gambar** — memberikan label dan bounding box pada objek
    menggunakan Roboflow.
3.  **Persiapan dataset** — membagi dataset menjadi data training,
    validation, dan testing.
4.  **Training model** — melatih model YOLO26 menggunakan Google Colab.
5.  **Evaluasi model** — mengukur performa model menggunakan Precision,
    Recall, mAP50, dan mAP50-95.
6.  **Ekspor model** — mengekspor model hasil training ke format ONNX.
7.  **Implementasi website** — mengintegrasikan model ONNX ke dalam
    website.
8.  **Pengujian** — mencoba model menggunakan gambar dan mengamati hasil
    deteksinya.

## Dataset dan pengaturan training

Dataset terdiri dari dua kelas, yaitu `kosong` dan `penuh`. Pembagian
dataset menggunakan konfigurasi **70% training, 20% validation, dan 10%
testing**.

| Pengaturan           | Nilai                        |
|----------------------|------------------------------|
| Model                | YOLO26 Medium (`yolo26m.pt`) |
| Epochs               | 25                           |
| Batch size           | 32                           |
| Image size           | 640 × 640                    |
| Project name         | `trash-detection`            |
| Format model website | ONNX                         |
| Nama file model      | `best(1).onnx`               |

## Hasil evaluasi model

Berikut merupakan hasil evaluasi model yang ditampilkan pada proses
validasi setelah training.

| Kelas             | Precision | Recall | mAP50 | mAP50-95 |
|-------------------|----------:|-------:|------:|---------:|
| Semua kelas       |     0.921 |  0.903 | 0.945 |    0.683 |
| Kosong (`kosong`) |     0.921 |  0.856 | 0.921 |    0.686 |
| Penuh (`penuh`)   |     0.922 |  0.950 | 0.972 |    0.680 |

### Pengertian metrik evaluasi

| Metrik        | Penjelasan                                                                    |
|---------------|-------------------------------------------------------------------------------|
| **Precision** | Mengukur ketepatan prediksi objek yang dinyatakan terdeteksi oleh model.      |
| **Recall**    | Mengukur kemampuan model menemukan objek yang memang ada pada data.           |
| **mAP50**     | Mengukur rata-rata performa deteksi pada ambang IoU 0,50.                     |
| **mAP50-95**  | Mengukur rata-rata performa deteksi pada rentang ambang IoU 0,50 sampai 0,95. |

Nilai tersebut merupakan hasil evaluasi model pada dataset validasi.
Hasil pada gambar atau kondisi nyata dapat berbeda, bergantung pada
kualitas gambar dan kondisi pengambilan gambar.

## Implementasi website

Model hasil training diekspor ke format ONNX dan ditempatkan pada folder
`models/`. Website memuat model tersebut melalui konfigurasi aplikasi,
kemudian menjalankan deteksi pada gambar yang dipilih pengguna.

**Lokasi model:**

``` text
models/best(1).onnx
```

Hasil deteksi ditampilkan dalam bentuk:

- Bounding box pada objek yang terdeteksi.
- Nama kelas, yaitu `kosong` atau `penuh`.
- Confidence score dari hasil prediksi.

## Struktur proyek

``` text
.
├── .github/
│   └── workflows/
│       └── pages.yml
├── models/
│   └── best(1).onnx
├── app.js
├── index.html
├── style.css
└── README.md
```

| File atau folder     | Fungsi                                                 |
|----------------------|--------------------------------------------------------|
| `.github/workflows/` | Menyimpan konfigurasi workflow GitHub Pages.           |
| `models/`            | Menyimpan model ONNX yang digunakan website.           |
| `app.js`             | Mengatur pemuatan model, inferensi, dan hasil deteksi. |
| `index.html`         | Menyusun struktur halaman website.                     |
| `style.css`          | Mengatur tampilan dan desain website.                  |
| `README.md`          | Menyimpan dokumentasi proyek.                          |

## Cara menggunakan website

1.  Buka website proyek melalui browser.
2.  Tunggu hingga model selesai dimuat.
3.  Pilih gambar tempat sampah dari perangkat.
4.  Tunggu proses deteksi selesai.
5.  Perhatikan bounding box, nama kelas, dan confidence score yang
    muncul.
6.  Bandingkan hasil prediksi dengan kondisi tempat sampah pada gambar.

**Website:** https://ananthanindiya-debug.github.io/trash-detection-yolo26/

## Batasan proyek

- Sistem hanya memiliki dua kategori deteksi, yaitu tempat sampah kosong
  dan penuh.
- Hasil deteksi dipengaruhi oleh kualitas gambar, pencahayaan, sudut
  pengambilan gambar, dan variasi dataset.
- Objek yang tertutup atau tidak terlihat jelas dapat memengaruhi hasil
  deteksi.
- Confidence score pada satu prediksi tidak sama dengan nilai akurasi
  keseluruhan model.
- Hasil deteksi merupakan alat bantu dan masih dapat menghasilkan
  prediksi yang kurang tepat.

## Pengembangan selanjutnya

- Menambahkan variasi gambar pada dataset.
- Menguji model pada lebih banyak kondisi dan lingkungan.
- Mengembangkan tampilan website dan informasi hasil deteksi.
- Menambahkan fitur deteksi melalui kamera secara langsung apabila fitur
  tersebut telah diterapkan.

------------------------------------------------------------------------

# 🇬🇧 English

## What is this project?

This project is an **Artificial Intelligence (AI)** and **Computer
Vision** application developed to detect the condition of trash bins
using the **YOLO26** model. The system recognizes two categories:
**empty** and **full**, based on an image selected by the user.

The dataset is prepared and annotated using **Roboflow**. The model is
trained and evaluated with **Google Colab**, then exported to the
**ONNX** format so it can be used in a website built with HTML, CSS, and
JavaScript.

Detection runs directly in the browser using the ONNX model loaded by
the application.

## Objectives

- Apply AI and Computer Vision to detect trash-bin conditions.
- Learn the dataset collection, annotation, training, and evaluation
  process for YOLO26.
- Integrate the trained model into a website.
- Display detection results, including class names, bounding boxes, and
  confidence scores.

## Detection categories

| Class            | Description                                                                            |
|------------------|----------------------------------------------------------------------------------------|
| `kosong` (empty) | A trash bin that appears empty or contains only a small amount of waste.               |
| `penuh` (full)   | A trash bin that appears to contain a large amount of waste or is in a full condition. |

## Main features

- **Object detection:** recognizes trash bins in empty and full
  categories.
- **Image testing:** allows users to select an image from their device.
- **Bounding boxes:** displays boxes around detected objects.
- **Class labels:** displays the predicted category.
- **Confidence scores:** displays the model's confidence in its
  prediction.
- **Browser-based interface:** the application can be accessed through
  the published website.
- **ONNX model loading:** loads the prepared model from the project
  folder.

## Technologies used

| Technology                                                                    | Role in the project                                          |
|-------------------------------------------------------------------------------|--------------------------------------------------------------|
| [Ultralytics YOLO26](https://docs.ultralytics.com/models/yolo26/)             | AI model used for object detection.                          |
| [Roboflow](https://roboflow.com/)                                             | Manages the dataset and image annotations.                   |
| [Google Colab](https://colab.research.google.com/)                            | Runs model training and evaluation.                          |
| [ONNX](https://onnx.ai/)                                                      | Model format used by the browser application.                |
| [`@ultralytics/yolo`](https://github.com/ultralytics/inference/tree/main/web) | Browser library for loading the model and running inference. |
| HTML                                                                          | Builds the website structure.                                |
| CSS                                                                           | Controls the website layout and appearance.                  |
| JavaScript                                                                    | Handles model loading and detection processes.               |
| GitHub Pages                                                                  | Publishes the website online.                                |

## Project workflow

1.  **Dataset collection** — collect images of empty and full trash
    bins.
2.  **Image annotation** — add labels and bounding boxes using Roboflow.
3.  **Dataset preparation** — split the dataset into training,
    validation, and testing sets.
4.  **Model training** — train the YOLO26 model using Google Colab.
5.  **Model evaluation** — evaluate performance using Precision, Recall,
    mAP50, and mAP50-95.
6.  **Model export** — export the trained model to ONNX format.
7.  **Website implementation** — integrate the ONNX model into the
    website.
8.  **Testing** — test the model with images and review the detection
    results.

## Dataset and training settings

The dataset contains two classes: `kosong` (empty) and `penuh` (full).
The dataset split is **70% training, 20% validation, and 10% testing**.

| Setting              | Value                        |
|----------------------|------------------------------|
| Model                | YOLO26 Medium (`yolo26m.pt`) |
| Epochs               | 25                           |
| Batch size           | 32                           |
| Image size           | 640 × 640                    |
| Project name         | `trash-detection`            |
| Website model format | ONNX                         |
| Model filename       | `best(1).onnx`               |

## Model evaluation results

The following results are shown in the model validation output after
training.

| Class            | Precision | Recall | mAP50 | mAP50-95 |
|------------------|----------:|-------:|------:|---------:|
| All classes      |     0.921 |  0.903 | 0.945 |    0.683 |
| Empty (`kosong`) |     0.921 |  0.856 | 0.921 |    0.686 |
| Full (`penuh`)   |     0.922 |  0.950 | 0.972 |    0.680 |

These values are evaluation results on the validation dataset. Results
on real-world images may vary depending on image quality and capture
conditions.

## Website implementation

The trained model is exported to ONNX format and placed in the `models/`
folder. The website loads the model through the application
configuration and runs detection on the image selected by the user.

**Model location:**

``` text
models/best(1).onnx
```

Detection results include bounding boxes, predicted class names
(`kosong` or `penuh`), and confidence scores.

## Project structure

``` text
.
├── .github/
│   └── workflows/
│       └── pages.yml
├── models/
│   └── best(1).onnx
├── app.js
├── index.html
├── style.css
└── README.md
```

| File or folder       | Description                                              |
|----------------------|----------------------------------------------------------|
| `.github/workflows/` | Stores the GitHub Pages workflow configuration.          |
| `models/`            | Stores the ONNX model used by the website.               |
| `app.js`             | Handles model loading, inference, and detection results. |
| `index.html`         | Defines the website structure.                           |
| `style.css`          | Controls the website appearance and layout.              |
| `README.md`          | Contains the project documentation.                      |

## How to use the website

1.  Open the project website in a browser.
2.  Wait for the model to finish loading.
3.  Select a trash-bin image from your device.
4.  Wait for the detection process to finish.
5.  Review the bounding box, class name, and confidence score.
6.  Compare the prediction with the actual condition of the trash bin in
    the image.

**Website:** https://ananthanindiya-debug.github.io/trash-detection-yolo26/

## Project limitations

- The system detects only two categories: empty and full trash bins.
- Detection results are affected by image quality, lighting, camera
  angle, and dataset variety.
- Covered or unclear objects may affect detection results.
- A confidence score for one prediction is not the same as the model's
  overall accuracy.
- The detection system is an aid and may still produce incorrect
  predictions.

## Future improvements

- Add more image variations to the dataset.
- Test the model in more environments and conditions.
- Improve the website interface and detection information.
- Add live camera detection if the feature is implemented.

------------------------------------------------------------------------

**Developed as a learning project in Artificial Intelligence and
Computer Vision.**
