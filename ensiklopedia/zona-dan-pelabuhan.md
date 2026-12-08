---
description: Daftar 5 Zona Frontier (Freshwater & Saltwater), syarat Open Water alami, 4 Pelabuhan utama, serta urutan prioritas deteksi zona.
icon: map
---

# Zona & Pelabuhan

Dunia **GukGukCraft-CustomFishing** terdiri dari **5 Zona Perairan Natural** dan **4 Pelabuhan Utama** (`P1`, `P2`, `P5`, `P8`).

---

## Lima Zona Frontier

| ID Zona | Nama Tampilan | Tipe Air | Level | Gate Mode |
| :--- | :--- | :---: | :---: | :---: |
| `home_great_lake` | Home Island — Great Lake | `FRESHWATER` | **Lv 1+** | `SOFT` |
| `deepwood_rivers` | Deepwood — Forest Rivers | `FRESHWATER` | **Lv 5+** | `SOFT` |
| `coastal_bay` | Coastal Bay — Coral Shores | `SALTWATER` | **Lv 10+** | `SOFT` |
| `deep_open_sea` | Deep Open Sea | `SALTWATER` | **Lv 20+** | `SOFT` |
| `mirefen_sunken_ruins` | Mirefen — Sunken Ruins (D4) | `FRESHWATER` | **Lv 25+** | `SOFT` |

{% hint style="info" %}
**`SOFT` vs `HARD` Gate Mode:** Pada mode default **`SOFT`**, pemain level rendah tetap diizinkan bereksperimen di zona tinggi namun mendapat peringatan risiko `LINE SNAP` besar. Admin dapat mengubahnya menjadi **`HARD`** di `zones.yml` untuk memblokir cast di bawah level.
{% endhint %}

---

## Empat Pelabuhan Utama

Setiap pelabuhan memiliki **Daily Harbour Demand (`+15%`)** dan kuota harian (**`15 ekor / pelabuhan / hari`**) terpisah yang reset pukul **00:00 WIB**:

| ID | Nama Pelabuhan | Fokus Wilayah |
| :---: | :--- | :--- |
| **`P1`** | Spawn Harbour (P1) | Home Island & Deepwood |
| **`P2`** | Coastal Bay Pier (P2) | Coastal Bay & terumbu karang |
| **`P5`** | Mirefen Harbour (P5) | Rawa & sungai predator Mirefen |
| **`P8`** | Deep Sea Outpost (P8) | Laut lepas & pemburu ikan raksasa |

---

## Syarat Open Water & Prioritas Deteksi

{% tabs %}
{% tab title="Syarat Open Water" %}
Untuk mencegah kolam AFK buatan (`1×1`), setiap lemparan mengecek:

1. **Open Water Radius:** Ruang permukaan air terbuka di sekitar bobber tanpa blok solid penghalang.
2. **Kedalaman Minimal (`min-depth`):** Kedalaman kolom air dari permukaan hingga dasar.
3. **Sky Light (`require-sky-light`):** Jika aktif, air wajib terpapar langit terbuka (`Sky Light >= 12`).
4. **Tunggangan Air (`require-boat`):** Jika aktif, pemain wajib berada di atas `Boat`, `ChestBoat`, `BambooRaft`, atau `Nautilus` (`1.21.11+`).
{% endtab %}

{% tab title="Prioritas Deteksi (Custom Map)" %}
Urutan deteksi zona (dikonfigurasi di `zones.yml`):

1. **WorldGuard Region** (`worldguard-regions`) — prioritas tertinggi, ideal untuk Custom Map.
2. **Built-in Cuboid** (`cuboids`) — kotak koordinat `minX,minY,minZ:maxX,maxY,maxZ`.
3. **Radius POI** (`radius-points`) — lingkaran `centerX,centerZ,radius`.
4. **Biome Vanilla** (`biomes`) — fallback otomatis bila aturan spasial tidak dipasang.
{% endtab %}
{% endtabs %}

---

## Lihat Katalog Ikan

{% content-ref url="katalog-ikan.md" %}
[katalog-ikan.md](katalog-ikan.md)
{% endcontent-ref %}
