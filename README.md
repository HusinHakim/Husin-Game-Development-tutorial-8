# Tutorial 8 - Game Polishing & Balancing

Repositori ini berisi pengerjaan Tutorial 8 mata kuliah Game Development:
**Game Polishing & Balancing** menggunakan Godot 4.

## Daftar Isi

- [Latihan 1: Percepatan/Perlambatan Pergerakan Player](#latihan-1-percepatanperlambatan-pergerakan-player)
- [Latihan 2: Partikel Lari](#latihan-2-partikel-lari)
- [Latihan 3: Balancing Spawn Rate](#latihan-3-balancing-spawn-rate)
- [Opini terhadap Hasil Polishing](#opini-terhadap-hasil-polishing)
- [Referensi](#referensi)

---

## Latihan 1: Percepatan/Perlambatan Pergerakan Player

Pada [scripts/Player.gd](scripts/Player.gd) variabel `speed` diubah dari `int`
menjadi `float` agar dapat digunakan sebagai parameter interpolasi
`lerp()`. Ditambahkan dua konstanta baru:

```gdscript
const ACCELERATION = 400.0
const DECELERATION = 400.0

@export var speed: float = 400.0
```

Penetapan `velocity.x` di dalam `get_input()` diubah menjadi menggunakan
`lerp()` sehingga pergerakan kanan/kiri naik perlahan dari kecepatan saat
ini menuju `speed`, dan ketika tidak ada tombol yang ditekan kecepatan
turun perlahan menuju 0.

```gdscript
if Input.is_action_pressed("right"):
    sprite.flip_h = false
    velocity.x = lerp(velocity.x, speed, ACCELERATION / speed)
elif Input.is_action_pressed("left"):
    sprite.flip_h = true
    velocity.x = lerp(velocity.x, -speed, ACCELERATION / speed)
else:
    velocity.x = lerp(velocity.x, 0.0, DECELERATION / speed)
```

Hasilnya, karakter terasa lebih punya momentum (tidak lagi langsung
diam atau langsung kecepatan penuh).

## Latihan 2: Partikel Lari

Ditambahkan node `GPUParticles2D` sebagai child node dari root scene
[scenes/Player.tscn](scenes/Player.tscn) dengan konfigurasi berikut:

- **Process Material:** `ParticleProcessMaterial` baru
- **Texture:** `assets/kenney_platformerpack/PNG/Particles/brickGrey_small.png`
- **Gravity (y):** `-100` (partikel terbang ke atas)
- **Spread:** `180°`
- **Initial Velocity:** `50`
- **Emission Shape:** `Box`, dengan `emission_box_extents.x = 30`
- **Lifetime:** `0.5`
- **Position (y):** `40` (sejajar kaki karakter)
- **Emitting:** `false` (default mati, dinyalakan via script)

Pada [scripts/Player.gd](scripts/Player.gd) ditambahkan referensi node
partikel dan fungsi `set_particles()`:

```gdscript
@onready var particle = $GPUParticles2D

func set_particles():
    if abs(velocity.x) == speed and is_on_floor():
        particle.set_emitting(true)
    else:
        particle.set_emitting(false)
```

`set_particles()` dipanggil di dalam `_physics_process()` sehingga
partikel hanya muncul ketika karakter benar-benar berlari pada kecepatan
maksimum dan menapak tanah (tidak muncul saat melompat atau saat masih
berakselerasi).

## Latihan 3: Balancing Spawn Rate

Default `spawn_rate` di [scripts/Spawner.gd](scripts/Spawner.gd) diubah
dari `0.3` detik menjadi **`1.8` detik**.

**Alasan pemilihan nilai 1.8 detik:**

| Spawn Rate | Pengalaman |
|------------|------------|
| 0.3 detik (default) | Terlalu agresif — pemain tidak bisa melewati spawner sama sekali. |
| 5.0 detik (saran tutorial) | Terlalu mudah — pemain hampir tidak melihat musuh saat melewati level. |
| **1.8 detik (dipilih)** | Pemain perlu mengamati ritme spawn, menunggu celah, dan melompati 1–2 musuh untuk lewat. Tetap menantang tanpa membuat frustrasi (FLOW). |

Nilai 1.8 detik memberi jendela ±1 detik bagi pemain untuk berlari di
antara dua spawn musuh — cukup untuk satu lompatan tepat waktu, namun
tetap menghukum pemain yang tidak memperhatikan timing.

## Opini terhadap Hasil Polishing

Polishing yang ditambahkan pada Latihan 1 dan 2 **secara signifikan
meningkatkan game feel** dari level platformer ini:

1. **Acceleration/deceleration** membuat karakter tidak lagi terasa
   seperti "kotak yang teleport" — ada bobot dan momentum, sehingga
   pemain harus mengantisipasi pergerakan (terutama saat berdiri di
   tepi platform).
2. **Partikel lari** memberikan *feedback visual* yang jelas kapan
   karakter sudah mencapai kecepatan penuh. Tanpa partikel, pemain tidak
   tahu pasti apakah animasi "Walk" yang berjalan sudah merepresentasikan
   kecepatan maksimum atau belum.
3. Kombinasi keduanya membuat level yang sebelumnya terasa "hambar"
   menjadi lebih *engaging*: setiap pergerakan terasa punya konsekuensi
   dan setiap akselerasi terlihat secara visual.

Polishing memang tidak mengubah *sistem* di balik game (karakter masih
bisa berjalan, melompat, dan kalah dengan cara yang sama), tapi ia
mengubah *pengalaman* yang dirasakan pemain — sesuai konsep Game Feel
yang dipelajari di tutorial.

## Cara Menjalankan

1. Buka project di Godot 4.x melalui file `project.godot`.
2. Jalankan scene `scenes/Level 1.tscn` (atau Main Scene jika sudah
   dikonfigurasi di project settings).
3. Kontrol:
   - `←` / `→` untuk bergerak (perhatikan akselerasi & partikel)
   - `Space` untuk melompat

## Referensi

- [Interpolation — Godot Docs](https://docs.godotengine.org/en/stable/tutorials/math/interpolation.html)
- [GPUParticles2D — Godot Docs](https://docs.godotengine.org/en/stable/classes/class_gpuparticles2d.html)
- [2D Particle Systems — Godot Docs](https://docs.godotengine.org/en/stable/tutorials/2d/particle_systems_2d.html)
- [Kenney Assets](https://kenney.nl/assets)
- Materi tutorial Tutorial 8 — Game Polishing & Balancing,
  Game Development semester genap 2024/2025, Fakultas Ilmu Komputer
  Universitas Indonesia.
