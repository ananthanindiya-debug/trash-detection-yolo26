::: {align="center"}
# Sistem Deteksi Kondisi Tempat Sampah Menggunakan YOLO26

**Aplikasi deteksi objek berbasis browser untuk mengenali kondisi tempat
sampah kosong dan penuh.**

```{=html}
<p>
```
`<img alt="YOLO26" src="https://img.shields.io/badge/YOLO26-Computer%20Vision-111827?style=flat-square">`{=html}
`<img alt="Model" src="https://img.shields.io/badge/Model-ONNX-00599C?style=flat-square">`{=html}
`<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=111827">`{=html}
`<img alt="GitHub Pages" src="https://img.shields.io/badge/Hosting-GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white">`{=html}
```{=html}
</p>
```
*Proyek pembelajaran AI · Object Detection · Browser-based inference*
:::

```{=html}
<p align="center">
```
`<a href="#bahasa-indonesia">`{=html}Bahasa Indonesia`</a>`{=html} ·
`<a href="#english">`{=html}English`</a>`{=html}
```{=html}
</p>
```

------------------------------------------------------------------------

`<a id="bahasa-indonesia">`{=html}`</a>`{=html}

# 🇮🇩 Bahasa Indonesia

## Apa itu proyek ini?

Proyek ini merupakan aplikasi **Artificial Intelligence (AI)** dan
**Computer Vision** untuk mendeteksi kondisi tempat sampah menggunakan
model **YOLO26**. Sistem mengenali dua kategori, yaitu **kosong** dan
**penuh**, berdasarkan gambar yang diberikan pengguna.

Dataset disiapkan dan dianotasi melalui Roboflow. Model dilatih dan
dievaluasi menggunakan Google Colab, kemudian diekspor ke format ONNX
dan diintegrasikan ke website berbasis HTML, CSS, dan JavaScript.

## Tujuan

-   Menerapkan AI dan Computer Vision untuk mendeteksi kondisi tempat
    sampah.
-   Mempelajari proses pengumpulan dataset, anotasi, training, dan
    evaluasi model YOLO26.
-   Mengintegrasikan model hasil training ke dalam website.
-   Menampilkan hasil deteksi berupa kelas objek, bounding box, dan
    confidence score.

## Kategori deteksi

  -----------------------------------------------------------------------
  Kelas                               Keterangan
  ----------------------------------- -----------------------------------
  `kosong`                            Tempat sampah yang terlihat kosong
                                      atau hanya berisi sedikit sampah.

  `penuh`                             Tempat sampah yang terlihat telah
                                      terisi banyak sampah atau mencapai
                                      kondisi penuh.
  -----------------------------------------------------------------------

## Teknologi yang digunakan

  -------------------------------------------------------------------------------------------------------------------
  Teknologi                                                                       Fungsi dalam proyek
  ------------------------------------------------------------------------------- -----------------------------------
  [Ultralytics YOLO26](https://docs.ultralytics.com/models/yolo26/)               Model AI untuk melakukan object
                                                                                  detection.

  [Roboflow](https://roboflow.com/)                                               Mengelola dataset dan melakukan
                                                                                  anotasi gambar.

  [Google Colab](https://colab.research.google.com/)                              Menjalankan training dan evaluasi
                                                                                  model.

  [ONNX](https://onnx.ai/)                                                        Format model yang digunakan oleh
                                                                                  aplikasi browser.

  [`@ultralytics/yolo`](https://github.com/ultralytics/inference/tree/main/web)   Library browser untuk memuat model
                                                                                  dan menjalankan inferensi.

  HTML                                                                            Menyusun struktur halaman website.

  CSS                                                                             Mengatur tampilan dan tata letak
                                                                                  website.

  JavaScript                                                                      Mengatur pemuatan model dan proses
                                                                                  deteksi.

  GitHub Pages                                                                    Mempublikasikan website secara
                                                                                  online.
  -------------------------------------------------------------------------------------------------------------------

## Alur kerja proyek

1.  **Pengumpulan dataset** --- mengumpulkan gambar tempat sampah dalam
    kondisi kosong dan penuh.
2.  **Anotasi gambar** --- memberi label dan bounding box pada objek
    menggunakan Roboflow.
3.  **Persiapan dataset** --- membagi dataset menjadi data training,
    validation, dan testing.
4.  **Training model** --- melatih model YOLO26 menggunakan Google
    Colab.
5.  **Evaluasi model** --- mengukur performa menggunakan Precision,
    Recall, mAP50, dan mAP50-95.
6.  **Ekspor model** --- mengekspor model hasil training ke format ONNX.
7.  **Implementasi website** --- menghubungkan model ONNX ke website.
8.  **Pengujian** --- mencoba model melalui gambar dan mengamati hasil
    deteksinya.

## Dataset dan pengaturan training

Dataset memiliki dua kelas, yaitu `kosong` dan `penuh`. Pembagian
dataset menggunakan konfigurasi **70% training, 20% validation, dan 10%
testing**.

  Pengaturan             Nilai
  ---------------------- ------------------------------
  Model                  YOLO26 Medium (`yolo26m.pt`)
  Epochs                 25
  Batch size             32
  Image size             640 × 640
  Project name           `trash-detection`
  Format model website   ONNX

## Hasil evaluasi model

Berikut hasil evaluasi model pada data validasi setelah proses training
selesai.

  Kelas           Precision   Recall   mAP50   mAP50-95
  ------------- ----------- -------- ------- ----------
  Semua kelas         0.928    0.903   0.946      0.681
  Kosong              0.921    0.856   0.921      0.686
  Penuh               0.922    0.950   0.972      0.680

### Pengertian metrik

  -----------------------------------------------------------------------
  Metrik                              Penjelasan
  ----------------------------------- -----------------------------------
  **Precision**                       Mengukur ketepatan prediksi objek
                                      yang dinyatakan terdeteksi oleh
                                      model.

  **Recall**                          Mengukur kemampuan model menemukan
                                      objek yang memang ada pada data.

  **mAP50**                           Nilai rata-rata performa deteksi
                                      pada ambang IoU 0,50.

  **mAP50-95**                        Nilai rata-rata mAP pada rentang
                                      ambang IoU 0,50 sampai 0,95.
  -----------------------------------------------------------------------

Nilai tersebut merupakan hasil evaluasi pada dataset pengujian model dan
bukan jaminan bahwa semua gambar di kondisi nyata akan terdeteksi dengan
hasil yang sama.

## Implementasi website

Model hasil training diekspor ke format ONNX dan disimpan pada folder
`models/`. Website memuat model tersebut melalui konfigurasi aplikasi,
kemudian menjalankan deteksi pada gambar yang dipilih pengguna.

**Lokasi model:**

``` text
models/best(1).onnx
```

Website menampilkan hasil deteksi berupa:

-   **Bounding box** untuk menandai lokasi objek.
-   **Nama kelas** untuk menunjukkan kondisi tempat sampah (`kosong`
    atau `penuh`).
-   **Confidence score** untuk menunjukkan tingkat keyakinan model
    terhadap prediksi.

*Confidence score bukan nilai akurasi keseluruhan model. Nilai tersebut
menunjukkan tingkat keyakinan model pada satu prediksi.*

## Struktur proyek

``` text
.
├── .github/
│   └── workflows/
│       └── pages.yml       # Workflow deployment GitHub Pages
├── models/
│   └── best(1).onnx        # Model hasil training dalam format ONNX
├── app.js                  # Logika pemuatan model dan proses deteksi
├── index.html              # Struktur halaman website
├── style.css               # Tampilan dan tata letak website
└── README.md               # Dokumentasi proyek
```

## Cara menggunakan website

1.  Buka website proyek melalui browser setelah berhasil dipublikasikan.
2.  Tunggu hingga model selesai dimuat.
3.  Pilih gambar tempat sampah dari perangkat.
4.  Tunggu proses deteksi selesai.
5.  Perhatikan bounding box, nama kelas, dan confidence score yang
    ditampilkan.
6.  Bandingkan hasil deteksi dengan kondisi tempat sampah pada gambar.

**Alamat website:** `[Tambahkan URL GitHub Pages proyek di sini]`

## Batasan proyek

-   Sistem hanya memiliki dua kategori deteksi, yaitu tempat sampah
    kosong dan penuh.
-   Hasil deteksi dipengaruhi kualitas gambar, pencahayaan, sudut
    pengambilan gambar, dan variasi dataset.
-   Objek yang tertutup atau tidak terlihat jelas dapat memengaruhi
    hasil deteksi.
-   Confidence score pada satu gambar tidak sama dengan akurasi
    keseluruhan model.
-   Hasil deteksi merupakan bantuan pengenalan objek dan masih dapat
    mengalami kesalahan.

## Pengembangan selanjutnya

-   Menambah variasi gambar pada dataset.
-   Menguji model menggunakan gambar dari lingkungan yang berbeda.
-   Menyempurnakan tampilan website dan informasi hasil deteksi.
-   Mengembangkan deteksi melalui kamera secara langsung apabila fitur
    tersebut diterapkan.

------------------------------------------------------------------------

`<a id="english">`{=html}`</a>`{=html}

# 🇬🇧 English

## Project overview

This project is an **Artificial Intelligence (AI)** and **Computer
Vision** application developed to detect trash-bin conditions using
**YOLO26**. The model identifies two categories: **empty** and **full**,
based on images provided by the user.

The dataset is prepared and annotated using Roboflow. The model is
trained and evaluated in Google Colab, exported to ONNX format, and
integrated into a website built with HTML, CSS, and JavaScript.

## Detection classes

  -----------------------------------------------------------------------
  Class                               Description
  ----------------------------------- -----------------------------------
  `kosong`                            A trash bin that appears empty or
                                      contains very little waste.

  `penuh`                             A trash bin that appears to contain
                                      a large amount of waste or is full.
  -----------------------------------------------------------------------

## Technologies

  -----------------------------------------------------------------------
  Technology                          Role
  ----------------------------------- -----------------------------------
  Ultralytics YOLO26                  Object detection model.

  Roboflow                            Dataset management and image
                                      annotation.

  Google Colab                        Model training and evaluation.

  ONNX                                Model format used by the browser
                                      application.

  `@ultralytics/yolo`                 Browser library for model loading
                                      and inference.

  HTML, CSS, JavaScript               Website structure, styling, and
                                      functionality.

  GitHub Pages                        Website hosting.
  -----------------------------------------------------------------------

## Workflow

1.  Collect images of empty and full trash bins.
2.  Annotate images using Roboflow.
3.  Split the dataset into training, validation, and testing sets.
4.  Train the YOLO26 model using Google Colab.
5.  Evaluate the model using Precision, Recall, mAP50, and mAP50-95.
6.  Export the trained model to ONNX format.
7.  Integrate the ONNX model into the website.
8.  Test the detection results using images.

## Training configuration

  Setting                Value
  ---------------------- ------------------------------
  Model                  YOLO26 Medium (`yolo26m.pt`)
  Epochs                 25
  Batch size             32
  Image size             640 × 640
  Project name           `trash-detection`
  Website model format   ONNX

The dataset split is **70% training, 20% validation, and 10% testing**.

## Evaluation results

  Class                Precision   Recall   mAP50   mAP50-95
  ------------------ ----------- -------- ------- ----------
  All classes              0.928    0.903   0.946      0.681
  Empty (`kosong`)         0.921    0.856   0.921      0.686
  Full (`penuh`)           0.922    0.950   0.972      0.680

These values are the model evaluation results on the evaluation dataset.
They do not guarantee identical performance on every real-world image.

## Website implementation

The trained model is exported to ONNX format and stored in the `models/`
directory.

``` text
models/best(1).onnx
```

The website loads the model and runs object detection on the image
selected by the user. Results include bounding boxes, predicted class
names, and confidence scores.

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

## How to use

1.  Open the published project website in a browser.
2.  Wait for the model to load.
3.  Select a trash-bin image from your device.
4.  Wait for detection to finish.
5.  Review the bounding box, class name, and confidence score.
6.  Compare the prediction with the actual condition in the image.

**Website URL:** `[Add your GitHub Pages URL here]`

## Limitations

-   The system detects only two classes: empty and full trash bins.
-   Detection results depend on image quality, lighting, camera angle,
    and dataset variety.
-   Partially hidden or unclear objects may affect detection.
-   A confidence score for one prediction is not the same as overall
    model accuracy.
-   The system is an object-recognition aid and may still produce
    incorrect predictions.

## Future improvements

-   Add more varied images to the dataset.
-   Test the model in different environments.
-   Improve the website interface and detection information.
-   Develop real-time camera detection if the feature is implemented.

------------------------------------------------------------------------

::: {align="center"}
**Developed as a learning project in Artificial Intelligence and
Computer Vision.**
:::
