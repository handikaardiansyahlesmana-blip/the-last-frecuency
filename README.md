# The Last Frequency

Horor first person untuk browser (Rust, Bevy 0.20, Avian 0.8, Kira 0.12).
Target ringan: Unisoc T7250, Mali-G57 MP1, RAM 4 GB.

**Status: belum pernah di-compile atau dimainkan.** Jalankan build pertama dan perbaiki error yang muncul.

## Build dari HP lewat GitHub (disarankan)

1. Buat repository baru di GitHub.
2. Unggah seluruh isi folder ini, termasuk `.github`, ke branch `main`.
3. Di Settings > Pages, pilih Source: **GitHub Actions**.
4. Buka tab Actions dan tunggu build selesai (build pertama cukup lama).
5. Buka alamat yang muncul di Chrome.

Jika folder `.github` sulit diunggah, buat file `.github/workflows/build.yml` lewat "Add file > Create new file".

## Build di PC

    rustup target add wasm32-unknown-unknown
    cargo install wasm-bindgen-cli   # versinya harus sama dengan wasm-bindgen di Cargo.lock
    npm run build
    npm run serve                    # buka http://localhost:8080

## Kontrol

Desktop: WASD, mouse, Shift lari, E interaksi, F senter, Tab tas, Esc jeda.
HP (landscape): geser kiri untuk jalan, geser kanan untuk melihat.

## Grafis

| Preset | Tinggi render | Bayangan senter | MSAA |
|--------|---------------|-----------------|------|
| Low    | 480p          | tidak           | tidak |
| Medium | 600p          | tidak           | tidak |
| High   | 720p          | ya              | tidak |
| Ultra  | 1080p         | ya              | 4x    |

Untuk T7250 mulai dari Low atau Medium.

## Sudah ditulis

Halaman, lobby, kantor, gudang, lorong; kamera FPP; kontrol sentuh; senter dan baterai;
dokumen, tas, pintu dan kunci, puzzle radio, listrik, kode; checkpoint; kejadian horor;
suara sintetis berarah.

## Belum ada

Monster The Listener, Chapter 2-5, tiga ending, pemilihan chapter, perekam suara,
model Blender/GLB, normal map, bloom, WebGPU.

## Spoiler: jalan cerita Chapter 1

Kursi tunggu (kunci) > kantor barat > radio 91.7 > gudang timur (sekering) >
panel di lobby > pintu utara, kode 0412.
