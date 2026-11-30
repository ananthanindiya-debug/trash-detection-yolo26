<div align="center">

Sistem Deteksi Kondisi Tempat Sampah Menggunakan YOLO26

A browser-based AI project for detecting whether a trash bin is empty or full using YOLO26.

<p>
<img alt="YOLO26" src="https://img.shields.io/badge/YOLO26-Object%20Detection-111827?style=flat-square">
<img alt="ONNX" src="https://img.shields.io/badge/Model-ONNX-00599C?style=flat-square">
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=111827">
<img alt="Google Colab" src="https://img.shields.io/badge/Training-Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white">
<img alt="Roboflow" src="https://img.shields.io/badge/Dataset-Roboflow-6700F5?style=flat-square">
<img alt="GitHub Pages" src="https://img.shields.io/badge/Hosting-GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white">
</p>

<p><em>Artificial Intelligence · Computer Vision · Object Detection · YOLO26</em></p>

</div>

<p align="center">
<a href="#english"><img alt="Read in English" src="https://img.shields.io/badge/READ-ENGLISH-2563EB?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
<a href="#bahasa-indonesia"><img alt="Baca dalam Bahasa Indonesia" src="https://img.shields.io/badge/BACA-BAHASA%20INDONESIA-DC2626?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
</p>

<a id="bahasa-indonesia"></a>

🇮🇩 Bahasa Indonesia
Apa itu Sistem Deteksi Kondisi Tempat Sampah?

Sistem Deteksi Kondisi Tempat Sampah merupakan proyek berbasis Artificial Intelligence (AI) dan Computer Vision yang dikembangkan untuk mengenali kondisi tempat sampah menggunakan algoritma YOLO26.

Sistem ini dirancang untuk mendeteksi dua kondisi tempat sampah, yaitu kosong dan penuh. Dengan teknologi object detection, sistem dapat mengenali objek pada gambar dan menampilkan hasil deteksi berupa kotak pembatas (bounding box), nama kelas, serta nilai confidence.

Proyek ini dibuat sebagai penerapan teknologi kecerdasan buatan untuk membantu mengenali kondisi tempat sampah secara otomatis.

Tujuan Proyek
Mengembangkan sistem deteksi kondisi tempat sampah menggunakan YOLO26.
Mengenali dua kategori objek, yaitu tempat sampah kosong dan penuh.
Menerapkan proses pengolahan dataset, anotasi, dan pelatihan model AI.
Mengimplementasikan model hasil training ke dalam website berbasis browser.
Fitur Utama
Fitur	Deskripsi
Deteksi objek otomatis	Mengenali kondisi tempat sampah kosong dan penuh
Pengujian gambar	Memilih gambar dari perangkat untuk dilakukan deteksi
Bounding box	Menampilkan kotak pada objek yang berhasil dikenali
Label kelas	Menampilkan nama kelas hasil deteksi
Confidence score	Menampilkan nilai keyakinan dari hasil prediksi
Model ONNX	Menggunakan model hasil training yang telah diekspor ke format ONNX
Antarmuka responsif	Tampilan dapat digunakan melalui komputer maupun perangkat seluler
Browser inference	Menjalankan proses deteksi langsung melalui browser
Kategori Deteksi

Sistem menggunakan dua kelas utama:

Kelas	Keterangan
kosong	Tempat sampah dalam kondisi kosong atau belum terisi sampah
penuh	Tempat sampah dalam kondisi penuh atau terisi banyak sampah
Teknologi yang Digunakan
Teknologi	Peran dalam proyek
YOLO26	Algoritma object detection untuk mengenali kondisi tempat sampah
Roboflow	Mengelola dataset, melakukan anotasi, preprocessing, dan pembagian dataset
Google Colab	Menjalankan proses training dan evaluasi model
Python	Bahasa pemrograman untuk proses training model
ONNX	Format model untuk digunakan pada aplikasi browser
HTML	Membuat struktur halaman website
CSS	Mengatur tampilan dan desain website
JavaScript	Mengatur interaksi dan proses deteksi pada browser
GitHub Pages	Mempublikasikan website secara online
Dataset dan Anotasi

Dataset digunakan sebagai bahan pembelajaran model agar dapat mengenali kondisi tempat sampah.

Dataset terdiri dari dua kelas, yaitu kosong dan penuh. Gambar yang digunakan melalui proses anotasi untuk memberikan label pada objek yang akan dikenali oleh model.

Pengelolaan dataset dilakukan menggunakan Roboflow.

Tahapan pengolahan dataset
Pengumpulan gambar: Mengumpulkan gambar tempat sampah kosong dan penuh.
Anotasi: Memberikan bounding box dan label pada objek.
Preprocessing: Melakukan Auto-Orient dan mengubah ukuran gambar menjadi 512 × 512 piksel.
Pembagian dataset: Membagi dataset menjadi training, validation, dan testing.
Pembagian dataset
Dataset	Persentase	Fungsi
Training	70%	Data untuk melatih model
Validation	20%	Data untuk memantau proses pembelajaran model
Testing	10%	Data untuk menguji hasil model
Proses Training Model

Proses pelatihan model dilakukan menggunakan Google Colab dengan memanfaatkan YOLO26 Medium.

Pengaturan training
Parameter	Nilai
Model weights	yolo26m.pt
Epochs	25
Batch size	32
Image size	640 × 640
Project name	trash-detection
Model hasil training	best.pt
Format ekspor	ONNX
Nama file model website	best(1).onnx

Setelah proses training selesai, model terbaik disimpan dan diekspor ke format ONNX agar dapat digunakan pada website.

Evaluasi Model AI

Evaluasi dilakukan untuk mengetahui kemampuan model dalam mendeteksi objek berdasarkan beberapa metrik, yaitu Precision, Recall, mAP50, dan mAP50-95.

Hasil evaluasi keseluruhan
Metrik	Hasil
Precision	0.928
Recall	0.903
mAP50	0.946
mAP50-95	0.681
Hasil evaluasi setiap kelas
Kelas	Images	Instances	Precision	Recall	mAP50	mAP50-95
Kosong	71	97	0.921	0.856	0.921	0.686
Penuh	88	101	0.922	0.950	0.972	0.680
Pengertian metrik evaluasi
Metrik	Pengertian
Precision	Mengukur ketepatan hasil prediksi objek yang diberikan oleh model
Recall	Mengukur kemampuan model menemukan objek yang sebenarnya ada
mAP50	Mengukur rata-rata ketepatan deteksi dengan nilai IoU 50%
mAP50-95	Mengukur rata-rata ketepatan deteksi pada rentang IoU 50% sampai 95%

Hasil evaluasi menunjukkan bahwa model dapat mengenali kedua kelas dengan nilai performa yang berbeda pada setiap metrik. Nilai tersebut merupakan hasil pengujian model pada dataset evaluasi.

Implementasi Website

Model yang telah dilatih kemudian diintegrasikan ke dalam website menggunakan HTML, CSS, dan JavaScript.

Model ONNX ditempatkan pada folder models/ dan dipanggil melalui konfigurasi aplikasi.

Lokasi model:

text
models/best(1).onnx


Website digunakan sebagai media untuk mencoba hasil deteksi model melalui gambar yang dipilih pengguna.

Struktur Proyek
text
.
├── .github/
│   └── workflows/
│       └── pages.yml       # Workflow deployment GitHub Pages
├── models/
│   └── best(1).onnx        # Model hasil training YOLO26
├── app.js                  # Logika pemuatan model dan deteksi
├── index.html              # Struktur halaman website
├── style.css               # Tampilan dan desain website
└── README.md               # Dokumentasi proyek

Cara Menggunakan Website
Buka website melalui browser jika sudah berhasil dipublikasikan.
Tunggu hingga model ONNX selesai dimuat.
Pilih gambar tempat sampah dari perangkat.
Tunggu proses deteksi selesai.
Perhatikan hasil deteksi berupa bounding box, nama kelas, dan confidence score.

Catatan: Penggunaan kamera langsung hanya dapat dilakukan apabila fitur tersebut tersedia pada aplikasi dan browser memberikan izin akses kamera.

Batasan Proyek
Sistem hanya memiliki dua kategori deteksi, yaitu tempat sampah kosong dan penuh.
Hasil deteksi bergantung pada kualitas gambar dan dataset yang digunakan.
Kondisi pencahayaan, sudut pengambilan gambar, dan objek yang menutupi tempat sampah dapat memengaruhi hasil deteksi.
Nilai confidence bukan merupakan nilai akurasi keseluruhan model.
Hasil deteksi masih dapat mengalami kesalahan sehingga perlu dilakukan pemeriksaan kembali.
Pengembangan Selanjutnya
Menambah variasi gambar pada dataset.
Meningkatkan kualitas anotasi dan pelatihan model.
Mengembangkan fitur deteksi secara langsung melalui kamera.
Meningkatkan tampilan dan fungsi website.
Menguji model menggunakan lebih banyak kondisi tempat sampah yang berbeda.

<div align="center">

Dikembangkan sebagai proyek pembelajaran Artificial Intelligence dan Computer Vision.

🇬🇧 Read in English · Kembali ke atas

</div>

<a id="english"></a>

🇬🇧 English

🇮🇩 Baca dalam Bahasa Indonesia · Back to top

What is the Trash Bin Condition Detection System?

The Trash Bin Condition Detection System is a project based on Artificial Intelligence (AI) and Computer Vision, developed to recognize trash bin conditions using the YOLO26 algorithm.

The system is designed to detect two trash bin conditions: empty and full. Using object detection technology, the system identifies objects in an image and displays the detection results through bounding boxes, class labels, and confidence scores.

This project demonstrates the application of artificial intelligence technology to automatically recognize trash bin conditions.

Project Objectives
Develop a trash bin condition detection system using YOLO26.
Recognize two object categories: empty and full trash bins.
Apply dataset preparation, annotation, and AI model training.
Implement the trained model into a browser-based website.
Key Features
Feature	Description
Automatic object detection	Recognizes empty and full trash bins
Image testing	Selects an image from the device for detection
Bounding boxes	Displays boxes around detected objects
Class labels	Shows the detected class name
Confidence score	Displays the confidence value of each prediction
ONNX model	Uses the trained model exported to ONNX format
Responsive interface	Supports computer and mobile screens
Browser inference	Runs detection directly in the browser
Detection Classes

The system uses two main classes:

Class	Description
kosong	An empty trash bin or a bin that has not been filled with waste
penuh	A full trash bin or a bin containing a large amount of waste
Technologies Used
Technology	Role in the project
YOLO26	Object detection algorithm for recognizing trash bin conditions
Roboflow	Dataset management, annotation, preprocessing, and splitting
Google Colab	Model training and evaluation
Python	Programming language used for model training
ONNX	Model format used by the browser application
HTML	Website structure
CSS	Website styling and layout
JavaScript	Browser interaction and detection logic
GitHub Pages	Online website hosting
Dataset and Annotation

The dataset is used to train the model to recognize trash bin conditions.

It consists of two classes: kosong and penuh. Images are annotated to provide bounding boxes and labels for the objects that the model needs to recognize.

Dataset management is performed using Roboflow.

Dataset preparation steps
Image collection: Collecting images of empty and full trash bins.
Annotation: Adding bounding boxes and object labels.
Preprocessing: Applying Auto-Orient and resizing images to 512 × 512 pixels.
Dataset splitting: Dividing the dataset into training, validation, and testing sets.
Dataset split
Dataset	Percentage	Purpose
Training	70%	Used to train the model
Validation	20%	Used to monitor the model's learning process
Testing	10%	Used to evaluate the trained model
Model Training

Model training is performed using Google Colab with YOLO26 Medium.

Training configuration
Parameter	Value
Model weights	yolo26m.pt
Epochs	25
Batch size	32
Image size	640 × 640
Project name	trash-detection
Training output	best.pt
Export format	ONNX
Website model filename	best(1).onnx

After training, the best model is saved and exported to ONNX format so it can be used in the website.

AI Model Evaluation

The model is evaluated using several performance metrics: Precision, Recall, mAP50, and mAP50-95.

Overall evaluation results
Metric	Result
Precision	0.928
Recall	0.903
mAP50	0.946
mAP50-95	0.681
Evaluation results by class
Class	Images	Instances	Precision	Recall	mAP50	mAP50-95
Kosong	71	97	0.921	0.856	0.921	0.686
Penuh	88	101	0.922	0.950	0.972	0.680
Evaluation metric descriptions
Metric	Description
Precision	Measures how many predicted objects are correctly identified
Recall	Measures the model's ability to find actual objects
mAP50	Measures mean average precision at an IoU threshold of 50%
mAP50-95	Measures mean average precision across IoU thresholds from 50% to 95%

The evaluation results show that the model can recognize both classes, with different performance values for each metric. These values are obtained from the model evaluation dataset.

Website Implementation

The trained model is integrated into a website using HTML, CSS, and JavaScript.

The ONNX model is stored in the models/ directory and loaded through the application configuration.

Model location:

text
models/best(1).onnx


The website is used to test the model's detection results using images selected by the user.

Project Structure
text
.
├── .github/
│   └── workflows/
│       └── pages.yml       # GitHub Pages deployment workflow
├── models/
│   └── best(1).onnx        # YOLO26 trained model
├── app.js                  # Model loading and detection logic
├── index.html              # Website structure
├── style.css               # Website styling
└── README.md               # Project documentation

How to Use the Website
Open the website in a browser once it has been published.
Wait until the ONNX model has finished loading.
Select a trash bin image from your device.
Wait for the detection process to finish.
Review the bounding boxes, class labels, and confidence scores.

Note: Live camera detection is only available if the feature is implemented in the application and the browser grants camera permission.

Project Limitations
The system only supports two detection categories: empty and full trash bins.
Detection results depend on image quality and the dataset used.
Lighting conditions, camera angles, and objects covering the trash bin may affect detection results.
Confidence scores do not represent the overall model accuracy.
Detection results may contain errors and should be checked when necessary.
Future Development
Add more image variations to the dataset.
Improve annotation quality and model training.
Develop live camera detection.
Improve the website interface and functionality.
Test the model under more diverse trash bin conditions.

<div align="center">

Developed as an Artificial Intelligence and Computer Vision learning project.

🇮🇩 Bahasa Indonesia · Back to top

</div>
