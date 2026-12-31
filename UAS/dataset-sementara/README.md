# Dataset Pendukung — Game Edukasi 2D Simon Petrus

**Peneliti:** Christian Bimo Aryoputro  
**Mata Kuliah:** Riset Informatika Paralel C Gasal 2026/2027  
**Judul:** Pengembangan Game Edukasi 2D Berbasis Roblox Studio sebagai Media Pembelajaran Tokoh Alkitab Simon Petrus untuk Anak Sekolah Minggu  
**Metode:** Game Development Life Cycle (GDLC)

## 1. Deskripsi

Dataset pendukung digunakan untuk menyusun materi pembelajaran, memeriksa kesesuaian narasi game dengan Injil, merancang instrumen penelitian dan menentukan struktur pencatatan aktivitas pemain dalam game edukasi 2D single-player berbasis Roblox Studio.

Data penelitian dibedakan menjadi data sekunder dari sumber publik, data kurasi materi berdasarkan rancangan game, dan data primer yang akan diperoleh melalui pengujian. Data hasil penelitian terdahulu dengan topik dan subjek yang sebanding sulit diperoleh. Perbedaan materi pembelajaran, karakteristik peserta, konteks Sekolah Minggu, rancangan permainan, dan instrumen evaluasi juga membatasi penggunaan data tersebut secara langsung. Oleh karena itu, dataset eksternal hanya digunakan sebagai referensi pendukung pengembangan dan metodologi, bukan sebagai pengganti data primer penelitian ini.

Pengambilan data primer direncanakan di GKJW Jemaat Waru, Sidoarjo, yang merupakan tempat peneliti beribadah. Data akan diperoleh melalui pengujian game terhadap anak Sekolah Minggu sesuai kelompok usia yang telah ditetapkan, setelah izin dan persetujuan yang diperlukan diperoleh.

## 2. Sumber dataset

| ID | Dataset / sumber | Format | Kegunaan |
| --- | --- | --- | --- |
| D01 | [Alkitab Terjemahan Sederhana Indonesia (TSI)](https://ebible.org/details.php?id=ind) — Albata dan Pioneer Bible Translators International | USFM, USFX, teks, VPL/SQL | Korpus bahasa Indonesia yang diusulkan sebagai dasar penyusunan narasi dan soal. |
| D02 | [World English Bible Updated (WEBU)](https://www.ebible.org/details.php?id=engwebu) — eBible.org | USFM, USFX, teks, VPL/SQL | Korpus pembanding untuk memeriksa konteks perikop Injil. |
| D03 | [Bible Cross References](https://www.openbible.info/labs/cross-references/) — OpenBible.info | Arsip ZIP | Menelusuri hubungan perikop dan ayat paralel pada kitab Injil. |
| D04 | [Jo Wilder Dataset](https://the-learning-agency-lab.com/learning-exchange/jo-wilder-dataset/) — The Learning Agency Lab | Data log permainan dan asesmen | Referensi desain pencatatan aktivitas pemain, sesi dan progres game edukasi. |
| D05 | Dataset pemetaan materi dan level (Bagian 3) | Tabel Markdown | Menghubungkan level dengan perikop Injil dan indikator pembelajaran. |
| D06 | Dataset evaluasi game (Bagian 4) | Rancangan CSV | Mencatat fungsionalitas, kelayakan isi, usability dan pemahaman anak. |

### Akses dan unduh

- **D01:** [Halaman unduh resmi TSI](https://ebible.org/details.php?id=ind) menyediakan USFM atau VPL + SQL. [Arsip VPL/SQL](https://ebible.org/Scriptures/ind_vpl.zip) dan [korpus daring](https://ebible.org/ind/) tersedia sebagai pilihan.
- **D02:** [Halaman unduh resmi WEBU](https://www.ebible.org/details.php?id=engwebu) menyediakan USFM atau VPL + SQL. Pilih kitab Matius, Markus, Lukas dan Yohanes.
- **D03:** [Arsip Cross References](https://a.openbible.info/data/cross-references.zip) berasal dari OpenBible.info. Gunakan hubungan antar ayat untuk menelusuri kisah paralel; bukan kutipan terjemahan ESV pada situs.
- **D04:** [Jo Wilder Dataset — Learning Exchange](https://the-learning-agency-lab.com/learning-exchange/jo-wilder-dataset/) serta [Open Game Data](https://opengamedata.fielddaylab.wisc.edu/gamedata.php?game=JOWILDER). Pada portal Open Game Data, pilih bulan historis yang memiliki data dan unduh raw data atau session features. [Halaman Kaggle](https://www.kaggle.com/competitions/predict-student-performance-from-game-play/data) tersedia dengan ketentuan akses tersendiri.

## 3. Dataset kurasi materi pembelajaran

Dataset ini berisi **9 entri referensi perikop untuk 3 kisah** yang ditetapkan dalam draft penelitian. Satu baris merepresentasikan satu perikop, bukan responden. Ringkasan merupakan parafrasa penelitian, bukan kutipan teks terjemahan Alkitab.

### 3.1 Pemetaan perikop (bible_passages.csv)

| passage_id | level_id | Kelompok | Kitab | Pasal | Ayat awal | Ayat akhir | Fokus materi |
| --- | --- | --- | --- | ---: | ---: | ---: | --- |
| BP01 | L01 | Semua | Matius | 14 | 13 | 21 | Yesus memberi makan lima ribu orang; murid membantu mendistribusikan makanan. |
| BP02 | L01 | Semua | Markus | 6 | 30 | 44 | Murid terlibat dalam pembagian roti dan ikan kepada orang banyak. |
| BP03 | L01 | Semua | Lukas | 9 | 10 | 17 | Yesus melibatkan para murid dalam pemberian makanan. |
| BP04 | L01 | Semua | Yohanes | 6 | 1 | 14 | Pemberian makan lima ribu orang dengan lima roti dan dua ikan. |
| BP05 | L02 | Pratama | Matius | 14 | 22 | 33 | Petrus berjalan menuju Yesus di atas air, menjadi takut, dan ditolong Yesus. |
| BP06 | L03 | Remaja | Matius | 26 | 69 | 75 | Petrus menyangkal Yesus tiga kali dan menyadari perkataan Yesus. |
| BP07 | L03 | Remaja | Markus | 14 | 66 | 72 | Penyangkalan Petrus dan pengingat melalui kokok ayam. |
| BP08 | L03 | Remaja | Lukas | 22 | 54 | 62 | Petrus menyangkal Yesus dan menyesali tindakannya. |
| BP09 | L03 | Remaja | Yohanes | 18 | 15 | 27 | Rangkaian penyangkalan Petrus pada malam penangkapan Yesus. |

**Catatan akurasi:** Level L01 menampilkan Petrus sebagai representasi salah satu murid. Injil tidak secara eksplisit menyatakan bahwa Petrus sendiri yang membagikan makanan. Yohanes menekankan tindakan Yesus dalam membagikan makanan; perikop paralel perlu dibaca bersama tanpa menyamakan seluruh rincian narasi. Mekanik game merupakan adaptasi edukatif.

### 3.2 Pemetaan level dan indikator (level_metadata.csv)

| level_id | Nama level | Sasaran | Indikator pembelajaran (rancangan) | Arah mekanik (usulan) |
| --- | --- | --- | --- | --- |
| L01 | Lima Roti dan Dua Ikan | Pratama 7–9 tahun dan Remaja 12 tahun ke atas | Mengidentifikasi peristiwa dan menjelaskan peran murid dalam membantu pembagian makanan. | Membantu mendistribusikan makanan kepada orang banyak. |
| L02 | Petrus Berjalan di Atas Air | Pratama 7–9 tahun | Mengenali tokoh dan menjelaskan bahwa Petrus ditolong ketika ketakutan. | Mengikuti adegan kisah dengan narasi konkret. |
| L03 | Penyangkalan Petrus | Remaja 12 tahun ke atas | Mengurutkan peristiwa penyangkalan dan memahami keputusan serta penyesalan Petrus. | Mengikuti narasi interaktif dan memahami konsekuensi pilihan. |

Indikator dan mekanik masih berupa rancangan untuk ditelaah saat pre-production, bukan fitur yang sudah diimplementasikan. Usia 10–11 tahun berada di luar cakupan penelitian. Jumlah kata narasi dan target durasi belum ditentukan.

## 4. Rencana dataset evaluasi

Nama berkas berikut merupakan skema yang direncanakan, bukan klaim bahwa CSV atau data responden sudah tersedia.

| Berkas rencana | Unit data | Kolom utama |
| --- | --- | --- |
| learning_scores.csv | Satu peserta | participant_id, age_group, pre_score, post_score, max_score |
| gameplay_logs.csv | Satu sesi per peserta per level | participant_id, session_id, level_id, duration_seconds, level_score, completion_status |
| content_validation.csv | Satu penilaian indikator oleh validator | validator_id, level_id, criterion_id, score, max_score, notes |
| blackbox_testing.csv | Satu eksekusi skenario uji | test_id, scenario, expected_result, actual_result, status |
| usability_sus.csv | Satu respons SUS | respondent_id, respondent_group, q1, q2, q3, q4, q5, q6, q7, q8, q9, q10, sus_score |
| usability_smileyometer.csv | Satu respons anak Pratama | participant_id, face_rating |
| level_metadata.csv | Satu level | level_id, age_group, narrative_word_count, target_duration_seconds |

### Kamus variabel utama

| Variabel | Definisi | Format/aturan |
| --- | --- | --- |
| participant_id | Kode peserta internal | String pseudonim, bukan username Roblox. |
| age_group | Kelompok usia | Pratama atau Remaja. |
| pre_score, post_score | Skor pemahaman sebelum dan sesudah bermain | Numerik; gunakan skala sama pada pasangan tes. |
| max_score | Skor maksimum instrumen | Numerik positif; belum ditetapkan. |
| level_id | Kode level | L01, L02, L03. |
| duration_seconds | Lama sesi pada level | Numerik nonnegatif, detik. |
| completion_status | Status penyelesaian level | Selesai / tidak selesai. |
| respondent_group | Kelompok pengisi SUS | Guru atau Remaja; dianalisis terpisah. |
| q1–q10 | Respons sepuluh butir SUS | Bilangan 1–5. |
| face_rating | Usability anak Pratama | Pengodean skala wajah ditetapkan saat instrumen difinalisasi. |
| status | Hasil uji fungsional | Lulus / gagal. |
| narrative_word_count | Jumlah kata narasi yang ditampilkan | Bilangan bulat nonnegatif. |

## 5. Integrasi dengan metodologi

1. **Initiation dan pre-production:** gunakan D01–D03 dan D05 untuk menetapkan cakupan kisah, memvalidasi materi, serta merancang storyboard dan soal.
2. **Production:** gunakan metadata level untuk menyusun narasi dan struktur log game pada Roblox Studio (Luau).
3. **Testing:** dokumentasikan hasil black box dan validasi materi. D04 menjadi referensi pencatatan peristiwa dan sesi, bukan data yang digabungkan dengan data peserta.
4. **Beta:** kumpulkan skor pre-test/post-test, log permainan, SUS pada guru dan Remaja, serta skala wajah pada Pratama.
5. **Analisis:** hitung statistik deskriptif dan N-Gain per kelompok, kemudian lakukan uji berpasangan sesuai asumsi. Analisis SUS dan skala wajah secara terpisah.

Rumus N-Gain per peserta:

    g = (post_score - pre_score) / (max_score - pre_score)

Jika skor pre-test sama dengan skor maksimum, N-Gain tidak terdefinisi dan kasus tersebut perlu dilaporkan terpisah. Desain satu kelompok pre-test/post-test mengukur perubahan skor teramati, tetapi tidak membuktikan hubungan sebab-akibat yang kuat tanpa kelompok kontrol.

## 6. Lisensi dan atribusi dataset

| Dataset | Lisensi | Atribusi dan ketentuan penggunaan |
| --- | --- | --- |
| Alkitab Terjemahan Sederhana Indonesia (TSI) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | © 2021 Yayasan Alkitab Bahasa Kita (Albata) dan Pioneer Bible Translators International. Cantumkan nama pemegang hak cipta, [sumber dataset](https://ebible.org/details.php?id=ind), lisensi, serta keterangan perubahan apabila ada. Distribusi adaptasi mengikuti lisensi yang sama. |
| World English Bible Updated (WEBU) | Public domain | Cantumkan eBible.org dan [sumber korpus WEBU](https://www.ebible.org/details.php?id=engwebu) sebagai atribusi akademik. Teks yang diubah tidak boleh dinamai World English Bible. |
| Bible Cross References | Creative Commons Attribution, kecuali dinyatakan lain | Cantumkan OpenBible.info, [sumber dataset](https://www.openbible.info/labs/cross-references/), lisensi yang berlaku, dan keterangan perubahan apabila ada. Kutipan ESV tunduk pada hak cipta terpisah. |
| Jo Wilder Dataset | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | © 2024 The Learning Agency Lab. Cantumkan [sumber dataset](https://the-learning-agency-lab.com/learning-exchange/jo-wilder-dataset/), nama pemegang hak cipta, lisensi, dan keterangan perubahan jika ada. |

## 7. Referensi dataset

1. Yayasan Alkitab Bahasa Kita (Albata) dan Pioneer Bible Translators International, *Alkitab Terjemahan Sederhana Indonesia*, ed. 3, 2021. [eBible.org](https://ebible.org/details.php?id=ind).
2. eBible.org, *World English Bible Updated*. [Dataset](https://www.ebible.org/details.php?id=engwebu).
3. OpenBible.info, *Bible Cross References*. [Dataset dan dokumentasi](https://www.openbible.info/labs/cross-references/).
4. The Learning Agency Lab, *Jo Wilder Dataset*, 2024. [Learning Exchange](https://the-learning-agency-lab.com/learning-exchange/jo-wilder-dataset/).
5. Field Day Lab, University of Wisconsin–Madison, *Open Game Data: Jo Wilder and the Capitol Case*. [Portal data](https://opengamedata.fielddaylab.wisc.edu/gamedata.php?game=JOWILDER).
