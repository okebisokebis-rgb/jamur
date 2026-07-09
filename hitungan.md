# Perhitungan Sistem Pakar Diagnosis Jamur Tiram

---

## Tabel Gejala (G01–G25)

| Kode | Nama Gejala |
|------|-------------|
| G01 | Jamur tiram terlihat membusuk |
| G02 | Jamur tiram terlihat keriput |
| G03 | Jamur tiram terlihat berlendir |
| G04 | Batang jamur tiram terlihat berlubang |
| G05 | Jamur tiram hanya tumbuh kecil |
| G06 | Pertumbuhan jamur tiram lambat |
| G07 | Jamur tiram tidak tumbuh |
| G08 | Plastik baglog terlihat berlubang |
| G09 | Baglog/media jamur tiram rusak |
| G10 | Bau jamur tiram menyengat |
| G11 | Pada media baglog terdapat noda warna hitam |
| G12 | Pada media baglog terdapat bintik-bintik noda hijau |
| G13 | Pada permukaan baglog terdapat tepung warna orange |
| G14 | Terdapat bintik-bintik kuning coklat pada jamur tiram |
| G15 | Terdapat warna biru pada ujung jamur tiram |
| G16 | Jamur tiram terdapat bekas luka |
| G17 | Perubahan aroma dan rasa |
| G18 | Terdapat noda hijau di daun jamur |
| G19 | Perakaran jamur tiram lembek |
| G20 | Jamur tiram rontok |
| G21 | Ukuran dan bentuk spora tidak normal |
| G22 | Perubahan tekstur jamur lembek |
| G23 | Pada miselium terdapat warna coklat atau merah tua |
| G24 | Kerusakan pada tubuh buah jamur tiram |
| G25 | Batang jamur tiram terlihat berlubang |

## Tabel Penyakit (P01–P10)

| Kode | Nama Penyakit | Tipe |
|------|---------------|------|
| P01 | Trichoderma spp (Jamur Hijau) | Jamur |
| P02 | Neurospora spp | Jamur |
| P03 | Mucor spp | Jamur |
| P04 | Penicilium spp | Jamur |
| P05 | Pseudomonas tolaasii (Brown Blotch) | Bakteri |
| P06 | Chaetomium spp | Jamur |
| P07 | Coprinus spp (Jamur Liar) | Jamur |
| P08 | Tikus | Hama Binatang |
| P09 | Lalat | Hama Serangga |
| P10 | Tunggu/Gurem (Acari) | Hama Serangga |

---

## Forward Chaining

### Aturan (Rule) Sistem Pakar

| Rule | Penyakit | Gejala Wajib |
|------|----------|-------------|
| R1 | **Trichoderma spp** (P01) | G12, G18, G06, G07 |
| R2 | **Neurospora spp** (P02) | G13, G06, G07 |
| R3 | **Mucor spp** (P03) | G11, G06, G07 |
| R4 | **Penicilium spp** (P04) | G12, G23, G06 |
| R5 | **Pseudomonas tolaasii** (P05) | G01, G10, G14, G16, G17, G22 |
| R6 | **Chaetomium spp** (P06) | G23, G06, G09 |
| R7 | **Coprinus spp** (P07) | G15, G24, G20 |
| R8 | **Tikus** (P08) | G09, G18, G06 |
| R9 | **Lalat** (P09) | G01, G02, G25 |
| R10 | **Tunggu/Gurem** (P10) | G05, G19, G25 |

### Contoh Forward Chaining

**Kasus:** User memilih gejala G12, G18, G06, G07

| Kode Gejala | Nama Gejala | CF Pakar | CF User | Keterangan |
|-------------|-------------|----------|---------|------------|
| G12 | Bintik-bintik noda hijau pada baglog | 1.0 | 0.8 | Cocok dengan R1 |
| G18 | Noda hijau di daun jamur | 0.8 | 0.8 | Cocok dengan R1 |
| G06 | Pertumbuhan jamur tiram lambat | 0.6 | 0.8 | Cocok dengan R1 |
| G07 | Jamur tiram tidak tumbuh | 0.8 | 0.8 | Cocok dengan R1 |

**Hasil Forward Chaining:** Rule R1 terpenuhi → **Trichoderma spp** (P01)

---

## Certainty Factor

### Rumus

**Langkah 1:** Hitung CF untuk setiap gejala

$$CF[H,E] = CF[User] \times CF[Pakar]$$

**Langkah 2:** Kombinasikan seluruh gejala

$$CF_{combine} = CF_1 + CF_2 \times (1 - CF_1)$$

**Langkah 3:** Konversi ke persentase

$$CF_{\%} = CF_{final} \times 100$$

### Contoh 1: Trichoderma spp (P01)

**Gejala dipilih:** G12, G18, G06, G07 — semua CF User = 0.8

| Langkah | Gejala | CF Pakar | CF User | $CF[H,E]$ |
|---------|--------|----------|---------|-----------|
| 1 | G12 | 1.0 | 0.8 | $1.0 \times 0.8 = 0.80$ |
| 2 | G18 | 0.8 | 0.8 | $0.8 \times 0.8 = 0.64$ |
| 3 | G06 | 0.6 | 0.8 | $0.6 \times 0.8 = 0.48$ |
| 4 | G07 | 0.8 | 0.8 | $0.8 \times 0.8 = 0.64$ |

**Kombinasi:**

$$CF_1 = 0.80$$

$$CF_2 = 0.80 + 0.64 \times (1 - 0.80) = 0.80 + 0.128 = 0.928$$

$$CF_3 = 0.928 + 0.48 \times (1 - 0.928) = 0.928 + 0.03456 = 0.96256$$

$$CF_4 = 0.96256 + 0.64 \times (1 - 0.96256) = 0.96256 + 0.02396 = 0.98652$$

$$CF_{\%} = 0.98652 \times 100 = 98.65\%$$

**Kesimpulan:** **Trichoderma spp** (P01) dengan keyakinan **98.65%** — Sangat Yakin

### Contoh 2: Pseudomonas tolaasii (P05)

**Gejala dipilih:** G01, G10, G14, G22 — semua CF User = 0.8

| Langkah | Gejala | CF Pakar | CF User | $CF[H,E]$ |
|---------|--------|----------|---------|-----------|
| 1 | G01 | 1.0 | 0.8 | $1.0 \times 0.8 = 0.80$ |
| 2 | G10 | 0.8 | 0.8 | $0.8 \times 0.8 = 0.64$ |
| 3 | G14 | 0.8 | 0.8 | $0.8 \times 0.8 = 0.64$ |
| 4 | G22 | 0.8 | 0.8 | $0.8 \times 0.8 = 0.64$ |

**Kombinasi:**

$$CF_1 = 0.80$$

$$CF_2 = 0.80 + 0.64 \times (1 - 0.80) = 0.928$$

$$CF_3 = 0.928 + 0.64 \times (1 - 0.928) = 0.97408$$

$$CF_4 = 0.97408 + 0.64 \times (1 - 0.97408) = 0.99067$$

$$CF_{\%} = 0.99067 \times 100 = 99.07\%$$

**Kesimpulan:** **Pseudomonas tolaasii** (P05) dengan keyakinan **99.07%** — Sangat Yakin

### Contoh 3: Neurospora spp (P02)

**Gejala dipilih:** G13, G06, G07 — semua CF User = 0.8

| Langkah | Gejala | CF Pakar | CF User | $CF[H,E]$ |
|---------|--------|----------|---------|-----------|
| 1 | G13 | 1.0 | 0.8 | $1.0 \times 0.8 = 0.80$ |
| 2 | G06 | 0.6 | 0.8 | $0.6 \times 0.8 = 0.48$ |
| 3 | G07 | 0.8 | 0.8 | $0.8 \times 0.8 = 0.64$ |

**Kombinasi:**

$$CF_1 = 0.80$$

$$CF_2 = 0.80 + 0.48 \times (1 - 0.80) = 0.896$$

$$CF_3 = 0.896 + 0.64 \times (1 - 0.896) = 0.96256$$

$$CF_{\%} = 0.96256 \times 100 = 96.26\%$$

**Kesimpulan:** **Neurospora spp** (P02) dengan keyakinan **96.26%** — Sangat Yakin

### Contoh 4: Penicilium spp (P04) — Partial Match

**Gejala dipilih:** G12 (CF 0.8), G23 (CF 0.6), G06 (CF 0.8)

| Langkah | Gejala | CF Pakar | CF User | $CF[H,E]$ |
|---------|--------|----------|---------|-----------|
| 1 | G12 | 1.0 | 0.8 | $1.0 \times 0.8 = 0.80$ |
| 2 | G23 | 0.8 | 0.6 | $0.8 \times 0.6 = 0.48$ |
| 3 | G06 | 0.8 | 0.8 | $0.8 \times 0.8 = 0.64$ |

> **Catatan:** Untuk penyakit **Trichoderma spp** (P01) yang juga memiliki G12, perhitungan akan berbeda karena gejala yang cocok tidak sama.

**Kombinasi:**

$$CF_1 = 0.80$$

$$CF_2 = 0.80 + 0.48 \times (1 - 0.80) = 0.896$$

$$CF_3 = 0.896 + 0.64 \times (1 - 0.896) = 0.96256$$

$$CF_{\%} = 0.96256 \times 100 = 96.26\%$$

**Kesimpulan:** **Penicilium spp** (P04) dengan keyakinan **96.26%** — Sangat Yakin

### Contoh 5: Multipenyakit (CF User Berbeda)

**Gejala dipilih:** G01 (CF 0.6), G14 (CF 0.8), G22 (CF 0.4)

Forward Chaining: tidak ada exact match → fallback ke penyakit dengan gejala terkait

**P05 — Pseudomonas tolaasii** (memiliki G01, G14, G22)

| Langkah | Gejala | CF Pakar | CF User | $CF[H,E]$ |
|---------|--------|----------|---------|-----------|
| 1 | G01 | 1.0 | 0.6 | $1.0 \times 0.6 = 0.60$ |
| 2 | G14 | 0.8 | 0.8 | $0.8 \times 0.8 = 0.64$ |
| 3 | G22 | 0.8 | 0.4 | $0.8 \times 0.4 = 0.32$ |

$$CF_1 = 0.60$$

$$CF_2 = 0.60 + 0.64 \times (1 - 0.60) = 0.60 + 0.256 = 0.856$$

$$CF_3 = 0.856 + 0.32 \times (1 - 0.856) = 0.856 + 0.04608 = 0.90208$$

$$CF_{\%} = 0.90208 \times 100 = 90.21\%$$

**P09 — Lalat** (memiliki G01)

$$\text{Hanya 1 gejala: } CF = 0.6 \times 0.6 = 0.36$$

$$CF_{\%} = 36\%$$

**Hasil Akhir:**

| Peringkat | Penyakit | Keyakinan | Status |
|-----------|----------|-----------|--------|
| 1 | **Pseudomonas tolaasii** (P05) | 90.21% | Sangat Yakin |
| 2 | **Lalat** (P09) | 36% | Tidak Yakin |

### Tabel Kategori Keyakinan

| CF Value | Status |
|----------|--------|
| $\geq 0.9$ | Sangat Yakin |
| $0.8 - 0.9$ | Yakin |
| $0.6 - 0.8$ | Cukup Yakin |
| $0.4 - 0.6$ | Sedikit Yakin |
| $< 0.4$ | Tidak Yakin |
