# Diagram Loan Application Flow

```mermaid
flowchart TD
  A[Customer login] --> B[Isi formulir pinjaman]
  B --> C[Mobile mengirim Request]
  C --> D{Validasi Backend}
  D -->|Tidak valid| E[422 Validation Error]
  D -->|Valid| F[Credit assessment]
  F -->|Ditolak| G[Pengajuan ditolak]
  F -->|Lulus| H[Proses approval]
  H -->|Ditolak| G
  H -->|Disetujui| I[Kirim pencairan]
  I --> J{Hasil Core Banking}
  J -->|Berhasil| K[Pencairan berhasil]
  J -->|Gagal final| L[Pencairan gagal]
  J -->|Timeout atau unknown| M[DISBURSEMENT_PENDING]
  M --> N[Reconciliation]
  N -->|Berhasil| K
  N -->|Gagal| L
  N -->|Belum diketahui| M
  K --> O[Perbarui status]
  L --> O
  G --> O
  E --> P[Customer memperbaiki data]
  P --> B
  O --> Q[Customer melihat status]
```
