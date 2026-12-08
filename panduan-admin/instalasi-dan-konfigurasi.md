---
description: Persyaratan server, langkah instalasi pertama kali, pemasangan aset ItemsAdder, panduan migrasi nama plugin, dan referensi config.yml.
icon: download
---

# Instalasi & Konfigurasi

---

## Persyaratan Sistem

| Komponen | Minimum | Rekomendasi |
| :--- | :--- | :--- |
| **Server Software** | Paper / Purpur / Pufferfish / Leaf **`1.21.3+`** | **Purpur `1.21.11`** *(tidak mendukung Spigot / Folia)* |
| **Java Runtime** | Java **21** | Java **21 LTS** |
| **Database** | MySQL **8.0+** / MariaDB kompatibel | **MySQL 8.x** *(HikariCP pool 100% async)* |
| **Java Client** | `1.21.4+` *(model rod cast ItemsAdder 4.x)* | `1.21.6 – 1.21.11+` *(penuh model 3D Megalodon)* |
| **Bedrock Client** | GeyserMC + Floodgate terbaru | GeyserMC + Floodgate terbaru |

---

## Langkah Instalasi

{% stepper %}
{% step %}
### Siapkan Database MySQL

Buat 1 database kosong di MySQL (misalnya `ggfish`). Kamu tidak perlu mengimpor file SQL manual — plugin otomatis membuat seluruh tabel `gf_*` beserta index leaderboard pada saat pertama kali menyala.
{% endstep %}

{% step %}
### Pasang JAR & Generate Config

Salin **`GukGukCraft-CustomFishing-1.0.0.jar`** ke folder `plugins/` server, lalu jalankan server 1× agar folder **`plugins/GukGukCraft-CustomFishing/`** terbentuk.
{% endstep %}

{% step %}
### Konfigurasi Koneksi MySQL

Buka `plugins/GukGukCraft-CustomFishing/config.yml` dan isi kredensial database:

{% code title="plugins/GukGukCraft-CustomFishing/config.yml" %}
```yaml
database:
  host: "127.0.0.1"
  port: 3306
  name: "ggfish"
  username: "root"
  password: "password_mysql_kamu"
  use-ssl: false
```
{% endcode %}
{% endstep %}

{% step %}
### Pasang Resource Pack ItemsAdder *(Direkomendasikan)*

Salin isi folder `resourcepack/itemsadder/contents/ggfish/` ke `plugins/ItemsAdder/contents/ggfish/`, lalu jalankan **`/iazip`** di server dan rejoin agar 126 aset (10 rod normal/cast, 46 ikan 2D, 3D Megalodon, & custom UI) aktif.
{% endstep %}

{% step %}
### Restart & Verifikasi

Restart server, pastikan banner **`GukGukCraft-CustomFishing | v1.0.0`** tampil dengan `Database: Connected`, lalu jalankan `/ggfish info`.
{% endstep %}
{% endstepper %}

---

## Migrasi dari Build Lama (`GGFish-0.1.0-SNAPSHOT.jar`)

{% hint style="warning" %}
Hapus file JAR lama `GGFish-*.jar` dari folder `plugins/` agar tidak terjadi bentrok. Karena nama plugin berubah menjadi **`GukGukCraft-CustomFishing`**, folder config baru adalah **`plugins/GukGukCraft-CustomFishing/`** — pindahkan `config.yml` lama jika ingin melanjutkan database yang sama. Seluruh tabel MySQL (`gf_*`) dan PDC item (`ggfish:*`) **100% kompatibel tanpa reset**.
{% endhint %}

---

## Referensi `config.yml` (`config-version: 6`)

<details>
<summary>Lihat seluruh opsi penting di config.yml</summary>

| Bagian | Kunci Utama | Default | Fungsi |
| :--- | :--- | :---: | :--- |
| **`progression`** | `max-level`, `xp-curve.base`, `out-of-zone-xp-cap` | `50` / `100.0` / `true` | Kurva XP Fishing & batas penalti XP zona rendah. |
| **`rig.line-snap`** | `overload-grace-seconds`, `low-durability-warn-pct` | `0.95s` / `20%` | Grace period tension mentok (`>= 96%`) & ambang warning durability. |
| **`harbour-demand`** | `timezone`, `bonus-multiplier`, `daily-quota-per-harbour` | `Asia/Jakarta` / `1.15` / `15` | Daily Harbour Demand (`+15%`, reset 00:00 WIB). |
| **`hud`** | `minigame-mode` | `BOTTOM_ONLY` | `BOTTOM_ONLY`, `SPLIT_BOSSBAR`, atau `BOSSBAR_ONLY` (anti-flicker). |
| **`starter-gear`** | `enabled` | `true` | Berikan 1 set Starter Rig gratis ke pemain baru. |
| **`fish-storage`** | `mode`, `prevent-vanilla-use`, `use-3d-model-when-available` | `PHYSICAL` / `true` / `true` | Mode `PHYSICAL` (overflow inv) atau `VIRTUAL` (100% Fish Net). |
| **`discord-webhooks`** | `broadcast-url`, `events-url`, `staff-alerts-url` | `""` | Embed Discord otomatis untuk Unique Catch, Record, Event, & Anti-Macro. |
| **`auraskills`** | `enabled`, `xp-multiplier`, `luck-synergy`, `pause-actionbar-during-fight` | `true` / `0.35` / `+8.0` / `true` | Integrasi seimbang AuraSkills 2.x. |

</details>
