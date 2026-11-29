Sistem Deteksi Kondisi Tempat Sampah Menggunakan YOLO26

A browser-based object detection system to identify empty and full trash bins using YOLO26.

<p align="center">
  <img alt="YOLO26" src="https://img.shields.io/badge/YOLO26-Object%20Detection-7C3AED?style=flat-square">
  <img alt="ONNX" src="https://img.shields.io/badge/Model-ONNX-00599C?style=flat-square">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?style=flat-square">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/Hosting-GitHub%20Pages-222222?style=flat-square">
</p><p align="center"><em>Computer Vision · Object Detection · Artificial Intelligence · Responsive Website</em></p>"🇮🇩 Bahasa Indonesia" (#bahasa-indonesia) | "🇬🇧 English" (#english)

---

<a id="bahasa-indonesia"></a>

🇮🇩 Bahasa Indonesia

---

Apa itu Sistem Deteksi Kondisi Tempat Sampah?

Sistem Deteksi Kondisi Tempat Sampah merupakan proyek berbasis Artificial Intelligence (AI) dan Computer Vision yang dikembangkan untuk mendeteksi kondisi tempat sampah menggunakan algoritma YOLO26.

Proyek ini bertujuan untuk mengenali dua kategori kondisi tempat sampah, yaitu kosong dan penuh. Sistem menggunakan teknologi object detection untuk menemukan dan mengidentifikasi objek tempat sampah pada gambar atau melalui kamera.

Model AI dilatih menggunakan dataset yang dikumpulkan dan dianotasi melalui Roboflow. Proses training dilakukan menggunakan Google Colab, kemudian model diekspor ke format ONNX agar dapat digunakan pada website.

Proses inferensi dilakukan langsung di browser pengguna tanpa memerlukan server inferensi khusus.

---

Fitur Utama

* Deteksi Kondisi Tempat Sampah: Mengenali dua kategori, yaitu tempat sampah kosong dan tempat sampah penuh.
* Pemuatan Model ONNX: Memuat model AI menggunakan file "best(1).onnx".
* Pengujian Melalui Kamera: Menjalankan deteksi menggunakan webcam atau kamera perangkat yang didukung.
* Pengujian Gambar: Mengunggah gambar tempat sampah dari perangkat untuk diperiksa.
* Kotak Deteksi: Menampilkan bounding box pada objek yang berhasil terdeteksi.
* Label Kelas: Menampilkan nama kelas hasil deteksi, yaitu kosong atau penuh.
* Confidence Score: Menampilkan nilai keyakinan model terhadap hasil deteksi.
* Pengaturan Confidence Threshold: Mengatur batas minimum nilai confidence untuk menampilkan hasil deteksi.
* Panel Hasil Deteksi: Menampilkan informasi objek yang berhasil dikenali.
* Indikator Performa: Menampilkan informasi waktu inferensi dan FPS sesuai kemampuan aplikasi dan perangkat.
* Antarmuka Responsif: Tampilan dapat menyesuaikan ukuran layar komputer maupun perangkat seluler.

---

Teknologi yang Digunakan

Teknologi| Peran dalam proyek
"Ultralytics YOLO26" (https://docs.ultralytics.com/models/yolo26/)| Model object detection untuk mengenali kondisi tempat sampah
"Roboflow" (https://roboflow.com/)| Pengelolaan dataset, anotasi, dan preprocessing gambar
"Google Colab" (https://colab.research.google.com/)| Lingkungan untuk proses training model
"ONNX" (https://onnx.ai/)| Format model agar dapat digunakan pada browser
""@ultralytics/yolo"" (https://github.com/ultralytics/inference/tree/main/web)| Library browser untuk memuat model dan menjalankan inferensi
WebGPU| Akselerasi inferensi jika didukung perangkat dan browser
WebAssembly (WASM) / CPU| Jalur alternatif untuk menjalankan inferensi
HTML, CSS, JavaScript| Struktur, tampilan, dan interaksi website
GitHub Pages + GitHub Actions| Hosting website dan deployment

---

Struktur Proyek

.
├── .github/
│   └── workflows/
│       └── pages.yml       # Workflow deployment GitHub Pages
├── models/
│   └── best(1).onnx        # Model YOLO26 hasil training
├── app.js                  # Pemuatan model dan proses deteksi
├── index.html              # Struktur halaman website
├── style.css               # Tampilan dan desain website
├── LICENSE                 # Lisensi proyek
└── README.md               # Dokumentasi proyek

Model ONNX yang digunakan pada website berada di lokasi:

models/best(1).onnx

Pastikan nama file dan lokasi model sesuai dengan pengaturan pada "app.js" dan input model di "index.html".

---

Dataset dan Pelatihan Model

Dataset proyek ini terdiri dari dua kelas:

Kelas| Keterangan
Kosong| Gambar tempat sampah dalam kondisi kosong
Penuh| Gambar tempat sampah dalam kondisi penuh

Pengelolaan dataset dilakukan menggunakan Roboflow. Setiap gambar diberi anotasi atau bounding box sesuai objek dan kelasnya.

Pengaturan dataset yang digunakan:

Pengaturan| Keterangan
Platform dataset| Roboflow
Jumlah kelas| 2
Preprocessing| Auto-Orient dan Resize 512 × 512
Pembagian dataset| 70% Training, 20% Validation, 10% Testing
Augmentation| Tidak menggunakan augmentation

Proses training dilakukan menggunakan Google Colab dengan model YOLO26 Medium (YOLO26m).

Pengaturan training yang digunakan:

Pengaturan| Nilai
Model| YOLO26m
Epoch| 25
Image Size| 640
Platform| Google Colab
Format ekspor| ONNX

Setelah proses training selesai, model diekspor ke format ONNX dengan nama "best(1).onnx" untuk digunakan pada website.

---

Cara Penggunaan

1. Buka website proyek. Akses website melalui browser menggunakan alamat GitHub Pages jika sudah di-deploy.
2. Muat model AI. Pastikan model "best(1).onnx" berhasil dimuat melalui bagian pemuatan model.
3. Pilih metode pengujian. Gunakan kamera atau unggah gambar dari perangkat.
4. Jalankan deteksi. Sistem akan memproses gambar dan mengenali kondisi tempat sampah.
5. Lihat hasil deteksi. Hasil ditampilkan berupa bounding box, nama kelas, dan confidence score.
6. Atur confidence threshold. Jika diperlukan, sesuaikan nilai ambang kepercayaan untuk mengatur hasil yang ditampilkan.

Arti Hasil Deteksi

Hasil| Keterangan
Kosong| Model mendeteksi tempat sampah dalam kondisi kosong
Penuh| Model mendeteksi tempat sampah dalam kondisi penuh
Tidak terdeteksi| Model tidak menemukan objek yang memenuhi kriteria deteksi

Tips pengujian: gunakan gambar dengan pencahayaan cukup, objek terlihat jelas, dan posisi tempat sampah tidak terlalu tertutup agar hasil deteksi lebih mudah dikenali.

---

Evaluasi Model AI

Evaluasi dilakukan untuk mengetahui kemampuan model dalam mendeteksi objek pada dataset pengujian.

Beberapa metrik yang digunakan dalam evaluasi object detection adalah:

Metrik| Keterangan
Precision| Mengukur ketepatan prediksi positif model
Recall| Mengukur kemampuan model menemukan objek yang sebenarnya ada
mAP50| Mengukur rata-rata ketepatan deteksi pada IoU 50%
mAP50-95| Mengukur rata-rata ketepatan deteksi pada rentang IoU 50% hingga 95%

Nilai evaluasi diambil dari hasil training atau evaluasi model yang digunakan pada proyek ini.

Catatan: masukkan nilai Precision, Recall, mAP50, dan mAP50-95 berdasarkan hasil evaluasi model yang sebenarnya. Jangan mengisi nilai perkiraan.

---

Batasan Sistem

* Hasil deteksi bergantung pada kualitas dataset dan proses pelatihan model.
* Sistem hanya mengenali dua kategori, yaitu tempat sampah kosong dan penuh.
* Hasil deteksi dapat dipengaruhi oleh pencahayaan, sudut pengambilan gambar, jarak, dan kondisi objek.
* Objek yang tertutup atau tidak terlihat jelas dapat memengaruhi hasil prediksi.
* Sistem menggunakan gambar dan kamera sebagai input pengujian. Pengolahan video atau CCTV secara langsung belum menjadi fitur utama proyek.
* Hasil deteksi merupakan bantuan berbasis AI dan tetap perlu diperiksa kembali oleh pengguna.

---

Deployment ke GitHub Pages

Proyek dapat dipublikasikan menggunakan GitHub Pages.

Langkah-langkah umum:

1. Pastikan seluruh file proyek sudah tersimpan di repository GitHub.
2. Pastikan file model "models/best(1).onnx" sudah tersedia di repository.
3. Pastikan konfigurasi model pada "app.js" dan "index.html" menggunakan nama file yang benar.
4. Buka menu Settings → Pages pada repository.
5. Atur sumber deployment sesuai workflow GitHub Actions yang tersedia.
6. Periksa tab Actions untuk memastikan proses deployment berhasil.
7. Buka alamat website yang ditampilkan pada pengaturan Pages setelah deployment selesai.

---

Catatan Browser dan Privasi

* Gunakan browser modern yang mendukung JavaScript Modules.
* Akses kamera membutuhkan izin pengguna dan alamat HTTPS atau localhost.
* WebGPU bergantung pada dukungan browser, perangkat, dan driver.
* Jika WebGPU tidak tersedia, inferensi dapat menggunakan jalur WASM/CPU sesuai dukungan library.
* Performa deteksi dapat berbeda bergantung pada perangkat dan ukuran model.
* Gambar yang diproses oleh inferensi browser tidak perlu dikirim ke server inferensi khusus. Browser tetap perlu mengunduh model dan library yang dibutuhkan.

---

Lisensi dan Referensi

Proyek ini menggunakan teknologi dan library dari ekosistem Ultralytics YOLO serta ONNX.

Referensi:

- "Ultralytics YOLO26" (https://docs.ultralytics.com/models/yolo26/)
- "Roboflow" (https://roboflow.com/)
- "Google Colab" (https://colab.research.google.com/)
- "ONNX" (https://onnx.ai/)
- "Ultralytics Browser Inference" (https://github.com/ultralytics/inference/tree/main/web)
- "GitHub Pages" (https://pages.github.com/)

Perhatikan ketentuan lisensi masing-masing teknologi dan komponen pihak ketiga yang digunakan.

---

<a id="english"></a>

🇬🇧 English

---

What is the Trash Bin Condition Detection System?

The Trash Bin Condition Detection System is a project based on Artificial Intelligence (AI) and Computer Vision, developed to detect trash bin conditions using the YOLO26 algorithm.

The project aims to identify two trash bin categories: empty and full. The system uses object detection technology to recognize trash bins in images or through a camera.

The AI model is trained using a dataset collected and annotated with Roboflow. Model training is performed using Google Colab, and the trained model is exported to ONNX format for website integration.

Inference runs directly in the user's browser without requiring a dedicated inference server.

---

Key Features

* Trash Bin Condition Detection: Recognizes empty and full trash bins.
* ONNX Model Loading: Loads the AI model using "best(1).onnx".
* Camera Testing: Runs detection using a supported webcam or device camera.
* Image Testing: Uploads an image from the device for detection.
* Detection Boxes: Displays bounding boxes around detected objects.
* Class Labels: Shows the detected class, either empty or full.
* Confidence Score: Displays the model's confidence for each detection.
* Confidence Threshold: Adjusts the minimum confidence required to display detections.
* Detection Panel: Displays information about detected objects.
* Performance Indicators: Shows inference time and FPS according to the application and device capabilities.
* Responsive Interface: Adapts to desktop and mobile screens.

---

Technologies Used

Technology| Role in the project
"Ultralytics YOLO26" (https://docs.ultralytics.com/models/yolo26/)| Object detection model for recognizing trash bin conditions
"Roboflow" (https://roboflow.com/)| Dataset management, annotation, and image preprocessing
"Google Colab" (https://colab.research.google.com/)| Environment for model training
"ONNX" (https://onnx.ai/)| Model format used by the browser
""@ultralytics/yolo"" (https://github.com/ultralytics/inference/tree/main/web)| Browser library for loading the model and running inference
WebGPU| Hardware acceleration when supported by the browser and device
WebAssembly (WASM) / CPU| Alternative inference execution path
HTML, CSS, JavaScript| Website structure, styling, and interaction
GitHub Pages + GitHub Actions| Website hosting and deployment

---

Project Structure

.
├── .github/
│   └── workflows/
│       └── pages.yml       # GitHub Pages deployment workflow
├── models/
│   └── best(1).onnx        # Trained YOLO26 model
├── app.js                  # Model loading and detection logic
├── index.html              # Website page structure
├── style.css               # Website styling and design
├── LICENSE                 # Project license
└── README.md               # Project documentation

The ONNX model used by the website is located at:

models/best(1).onnx

Make sure the model filename and location match the configuration in "app.js" and the model input in "index.html".

---

Dataset and Model Training

The project dataset consists of two classes:

Class| Description
Empty| Images of empty trash bins
Full| Images of full trash bins

The dataset is managed using Roboflow. Each image is annotated with bounding boxes according to its object and class.

Dataset configuration:

Setting| Description
Dataset platform| Roboflow
Number of classes| 2
Preprocessing| Auto-Orient and Resize 512 × 512
Dataset split| 70% Training, 20% Validation, 10% Testing
Augmentation| No augmentation

Model training is performed using Google Colab with YOLO26 Medium (YOLO26m).

Training configuration:

Setting| Value
Model| YOLO26m
Epochs| 25
Image Size| 640
Platform| Google Colab
Export format| ONNX

After training, the model is exported to ONNX format with the filename "best(1).onnx" for website integration.

---

How to Use

1. Open the project website. Access the website through a browser using its GitHub Pages address if it has been deployed.
2. Load the AI model. Make sure "best(1).onnx" is loaded successfully through the model-loading section.
3. Choose a testing method. Use the camera or upload an image from your device.
4. Run detection. The system processes the image and identifies the trash bin condition.
5. View the detection results. Results are displayed through bounding boxes, class labels, and confidence scores.
6. Adjust the confidence threshold. If necessary, change the confidence threshold to control which detections are displayed.

Detection Results

Result| Description
Empty| The model detects an empty trash bin
Full| The model detects a full trash bin
Not detected| The model does not find an object that meets the detection criteria

Testing tips: use images with sufficient lighting, clearly visible objects, and minimal obstruction to help the model recognize the trash bin.

---

AI Model Evaluation

Model evaluation is performed to understand the model's ability to detect objects in the testing dataset.

The following object detection metrics are used:

Metric| Description
Precision| Measures the correctness of positive predictions
Recall| Measures the model's ability to find actual objects
mAP50| Measures mean average precision at IoU 50%
mAP50-95| Measures mean average precision across IoU thresholds from 50% to 95%

Evaluation values should be taken from the actual training or evaluation results of the model used in this project.

Note: enter the actual Precision, Recall, mAP50, and mAP50-95 values from the model evaluation. Do not use estimated values.

---

System Limitations

* Detection results depend on dataset quality and model training.
* The system only recognizes two categories: empty and full trash bins.
* Detection may be affected by lighting, camera angle, distance, and object conditions.
* Obstructed or unclear objects may affect prediction results.
* The system uses images and camera input for testing. Direct video or CCTV processing is not a main project feature.
* AI detection results are intended as assistance and should still be reviewed by the user.

---

Deployment to GitHub Pages

The project can be published using GitHub Pages.

General steps:

1. Make sure all project files are saved in the GitHub repository.
2. Make sure "models/best(1).onnx" is available in the repository.
3. Check that the model configuration in "app.js" and "index.html" uses the correct filename.
4. Open Settings → Pages in the repository.
5. Configure the deployment source according to the available GitHub Actions workflow.
6. Check the Actions tab to confirm that deployment succeeds.
7. Open the website address displayed in Pages settings after deployment.

---

Browser Support and Privacy

* Use a modern browser with JavaScript Modules enabled.
* Camera access requires user permission and an HTTPS or localhost address.
* WebGPU availability depends on browser, device, and driver support.
* If WebGPU is unavailable, inference may use the WASM/CPU path supported by the library.
* Detection performance may vary depending on the device and model size.
* Images processed through browser inference do not need to be sent to a dedicated inference server. The browser still needs to download the required model and libraries.

---

License and References

This project uses technologies and libraries from the Ultralytics YOLO and ONNX ecosystems.

References:

- "Ultralytics YOLO26" (https://docs.ultralytics.com/models/yolo26/)
- "Roboflow" (https://roboflow.com/)
- "Google Colab" (https://colab.research.google.com/)
- "ONNX" (https://onnx.ai/)
- "Ultralytics Browser Inference" (https://github.com/ultralytics/inference/tree/main/web)
- "GitHub Pages" (https://pages.github.com/)

Please review the licensing terms of each technology and third-party component used in this project.

---

<div align="center">Developed for learning and experimenting with Artificial Intelligence and Computer Vision.

</div>
