# DompetKu — Perencana Anggaran Rumah Tangga (Rupiah)

[![Bounty](https://make.fun/badge/best-household-budget-site-20261126-1457.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457)
[![Rank](https://make.fun/badge/best-household-budget-site-20261126-1457/rahmad07/best-household-budget-site/rank.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457)
[![Reward](https://make.fun/badge/best-household-budget-site-20261126-1457/rahmad07/best-household-budget-site/reward.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457)

Perencana anggaran rumah tangga interaktif dalam **Rupiah** — satu file `index.html` statis, tanpa server dan tanpa koneksi internet. Dibuat untuk bounty [Best Household Budget Site](https://make.fun/bounty/best-household-budget-site-20261126-1457) di make.fun.

## Yang bisa dilakukan situs ini

- **Pemasukan bulanan** — isi total penghasilan rumah tangga, lengkap dengan preset cepat: Lajang, Keluarga Muda, dan Pensiun, plus hitungan biaya per anggota keluarga.
- **8 pos pengeluaran** — Perumahan, Makanan, Transportasi, Utilitas, Pendidikan, Kesehatan, Hiburan, dan Lainnya. Setiap pos punya slider + kolom nominal yang saling tersinkron, persentase terhadap pemasukan, dan bar visual.
- **Total & sisa live** — total pengeluaran, sisa uang, dan persentase terhadap pemasukan dihitung ulang setiap kali ada perubahan.
- **Target tabungan** — tentukan target per bulan dan jangka waktu; progress bar, proyeksi tabungan, dan peringatan otomatis kalau target belum tertutup atau anggaran defisit.
- **Aturan 50/30/20** — donat SVG (Kebutuhan / Keinginan / Tabungan) plus bar perbandingan target vs aktual untuk tiap kelompok, lengkap dengan catatan penyesuaian.
- **Skor kesehatan anggaran 0–100** — dinilai dari tiga kebiasaan (tabungan ≥ 20%, kebutuhan ≤ 50%, keinginan ≤ 30%) dengan checklist lolos/belum lolos per pos.
- **Tampilan bulanan vs tahunan** — sakelar Bulanan/Tahunan untuk melihat pemasukan, pengeluaran, proyeksi tabungan setahun, dan dana darurat ideal (6× pengeluaran bulanan).
- **6 tips hemat praktis** — bayar diri sendiri dulu, pegang 50/30/20, dana darurat, awasi bocor halus, review akhir bulan, otomatiskan tabungan.
- **Panduan 3 langkah** — isi pemasukan → atur pengeluaran → cek skor & tabungan.

## Cara menjalankan

Tidak perlu build, server, atau instalasi apa pun. Cukup buka `index.html` di browser (klik dua kali, atau sajikan dengan server statis apa pun):

```sh
# contoh dengan Python
python3 -m http.server 8000
# lalu buka http://localhost:8000/index.html
```

Semua perhitungan terjadi di browser (JavaScript inline). Tidak ada permintaan jaringan sama sekali: tanpa CDN, tanpa font eksternal, tanpa `fetch` — font sistem saja.

## Struktur repo

| File | Isi |
| --- | --- |
| `index.html` | Seluruh situs: HTML + CSS + JS inline, satu file |
| `owner.json` | Identitas pemilik untuk make.fun (`wallet`) |
| `.makefun/owner.json` | Salinan identitas pemilik untuk make.fun |
| `prompt.txt` | Prompt asal yang memulai entry ini |
| `SUBMIT-STEPS.md` | Langkah bundle / check / submit untuk parent agent |

## Privasi

Semua angka yang Anda masukkan hanya tersimpan di browser Anda sendiri dan hilang saat halaman ditutup. Tidak ada akun, tidak ada pelacakan, tidak ada data yang dikirim ke mana pun.
