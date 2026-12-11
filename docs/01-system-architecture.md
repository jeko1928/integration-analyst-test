# Analisis Arsitektur Sistem

## Ruang Lingkup dan Bukti

Dokumen ini merupakan analisis proposed architecture berdasarkan requirement technical
assessment. Gambar assessment asli tidak tersedia pada workspace, sehingga dokumen ini
tidak menganggap komponen pada logo atau istilah umum sebagai produk yang sudah digunakan
oleh PT. XYZ.

## Analisis Komponen

| Komponen | Definisi | Fungsi | Peran dalam Arsitektur | Hubungan | Kontribusi Integrasi |
|---|---|---|---|---|---|
| Mobile Application | Client yang digunakan Customer | Mengumpulkan data pengajuan dan menampilkan status | External client | Memanggil Backend Service melalui HTTPS | Mengirim niat transaksi dan menerima hasil |
| Backend Service | Lapisan orkestrasi bisnis | Validasi, pengelolaan status, dan koordinasi proses | Lapisan aplikasi utama | Memanggil credit, approval, dan Integration Service | Menyediakan kontrak REST API |
| Service Worker | [ASUMSI] Proses background atau asynchronous worker | [ASUMSI] Memproses job dan reconciliation | [ASUMSI] Lapisan asynchronous | Membaca job, memanggil status provider, memperbarui status | Menyelesaikan unknown result secara terkontrol |
| SOA / Integration Layer | Pola integrasi antar service | Adaptasi protocol, mapping, dan keamanan | Lapisan middleware | Menghubungkan Backend dan Core Banking | Menjaga Core Banking tidak terlalu terikat pada aplikasi |
| Credit Assessment Service | [ASUMSI] Layanan penilaian kelayakan | Menghasilkan skor atau keputusan kredit | Layanan domain | Dipanggil Backend dan mengembalikan hasil | Menentukan kelayakan sebelum approval |
| Approval Service | [ASUMSI] Layanan workflow keputusan | Menerapkan policy dan mencatat keputusan approval | Layanan domain | Dipanggil Backend; dapat melibatkan approver manusia | Mencegah pencairan tanpa approval |
| Core Banking System | Sistem pencatatan rekening dan transaksi | Memproses pencairan serta menyimpan ledger | Downstream system of record | Diakses melalui Integration/Service Layer | Melaksanakan transaksi keuangan |
| Kibana | Konsep bernama pada requirement [Bila teridentifikasi] | [ASUMSI] Analisis dan visualisasi log | Lapisan operasi | Mengonsumsi centralized logs | Mendukung pencarian incident dan audit |
| Jenkins | Konsep bernama pada requirement [Bila teridentifikasi] | [ASUMSI] Otomasi build, test, dan deployment | Lapisan CI/CD | Menjalankan pipeline terhadap source dan artefak | Menjaga quality gate |
| OpenAPI 3.1 | Standar dokumentasi API | Mendefinisikan kontrak HTTP | Artefak bersama | Dibaca provider dan consumer | Menjaga konsistensi implementasi |
| Monitoring System | Platform telemetry operasional | Mengumpulkan metrics, logs, dan alert | Cross-cutting capability | Membaca telemetry aplikasi dan dependency | Mendukung incident response dan availability |

## Proposed Architecture

```mermaid
flowchart LR
  C[Mobile Application] --> B[Backend Service]
  B --> A[Credit Assessment Service]
  B --> AP[Approval Service]
  B --> I[Integration or SOA Layer]
  I --> CB[Core Banking System]
  B --> M[Monitoring dan Audit]
  I --> M
  J[Jenkins dan CI-CD] --> B
  J --> I
  O[OpenAPI 3.1] -.mendefinisikan kontrak.-> B
  O -.mendefinisikan kontrak.-> I
  M -.log dan dashboard.-> K[Kibana atau Monitoring]
```

## Prinsip Arsitektur

- Backend menjadi lapisan orkestrasi customer-facing.
- Integration/Service Layer mengisolasi format dan protocol proprietary Core Banking.
- Core Banking menjadi authoritative source untuk pencairan dan status transaksi.
- Idempotency wajib untuk submission aplikasi dan pencairan.
- Trace ID digunakan lintas seluruh integration boundary.

## Pembatasan Gambar Asli

[source-assessment.png](../diagrams/source-assessment.png) saat ini merupakan placeholder
yang dibuat untuk repository. Ia tidak merepresentasikan gambar assessment asli dan tidak
dapat digunakan sebagai bukti komponen yang benar-benar terlihat pada diagram.
