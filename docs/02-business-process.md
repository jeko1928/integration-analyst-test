# Business Process Pengajuan Pinjaman

## Deskripsi Proses

Customer login, mengisi formulir pinjaman, dan mengirim Request kepada Mobile Application.
Backend memvalidasi data, melakukan credit assessment, meneruskan hasil ke approval,
memproses pencairan bagi aplikasi yang disetujui, dan memperbarui status akhir.

## Mermaid Flowchart

```mermaid
flowchart TD
  A[Customer login] --> B[Isi formulir pengajuan]
  B --> C[Mobile mengirim Request ke Backend]
  C --> D[Backend validasi data]
  D -->|Validasi gagal| E[422 Validation Error]
  D -->|Valid| F[Credit assessment]
  F -->|Ditolak| G[Pengajuan ditolak]
  F -->|Diterima| H[Approval process]
  H -->|Approval ditolak| G
  H -->|Disetujui| I[Kirim instruksi pencairan]
  I --> J{Response Core Banking}
  J -->|Timeout| K[DISBURSEMENT_PENDING]
  K --> L[Reconciliation atau status query]
  J -->|Pencairan gagal| M[DISBURSEMENT_FAILED]
  J -->|Pencairan berhasil| N[DISBURSED]
  N --> O[Perbarui status aplikasi]
  M --> O
  G --> O
  E --> P[Customer memperbaiki data]
  P --> B
  L --> Q{Hasil final}
  Q -->|Berhasil| N
  Q -->|Gagal| M
  Q -->|Belum diketahui| K
  O --> R[Customer melihat status]
```

## Status Hasil

| Kondisi | Status Backend | Penanganan |
|---|---|---|
| Pengajuan valid dan tersimpan | `SUBMITTED` | Mengembalikan application ID |
| Credit assessment atau approval ditolak | `REJECTED` | Menyimpan reason atau rejection code |
| Validasi gagal | Tidak ada status approval | Mengembalikan field-level validation details |
| Core Banking timeout | `DISBURSEMENT_PENDING` | Menjadwalkan reconciliation |
| Pencairan berhasil dikonfirmasi | `DISBURSED` | Menyimpan transaction ID |
| Pencairan ditolak secara final | `DISBURSEMENT_FAILED` | Tidak melakukan retry buta |
