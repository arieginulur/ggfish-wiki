---
description: Daftar lengkap seluruh placeholder %ggfish_*% untuk TAB, Scoreboard, Nametag Badge, dan Hologram Leaderboard.
icon: tags
---

# PlaceholderAPI Reference

Identifier expansion: **`ggfish`** (otomatis terdaftar saat **PlaceholderAPI** terpasang di server).

---

## Daftar Placeholder

{% tabs %}
{% tab title="Profil & Statistik" %}
| Placeholder | Contoh Output | Deskripsi |
| :--- | :--- | :--- |
| `%ggfish_level%` | `24` | Fishing Level pemain |
| `%ggfish_xp%` | `1450` | Fishing XP saat ini |
| `%ggfish_xp_next%` | `2800` | Sisa XP menuju level berikutnya |
| `%ggfish_total_caught%` | `318` | Total ikan yang pernah ditangkap |
| `%ggfish_fishnet_weight%` | `24.5 / 120.0 kg` | Berat isi Fish Net / kapasitas maksimal |
| `%ggfish_physical_fish_count%` | `3` | Jumlah Ikan Fisik di Inventory pemain |
| `%ggfish_bestiary_unlocked%` | `32` | Jumlah spesies reguler yang terbuka |
| `%ggfish_bestiary_total%` | `45` | Total spesies reguler terdaftar |
| `%ggfish_bestiary_pct%` | `71.1%` | Persentase kelengkapan Bestiary reguler |
| `%ggfish_bestiary_event_unlocked%` | `2` | Jumlah spesies event khusus yang terbuka |
| `%ggfish_badge%` | `§6★ Apex Slayer` | Badge aktif *(format legacy untuk TAB/Nametag)* |
| `%ggfish_badge_raw%` | `<gold>★ Apex Slayer</gold>` | Badge aktif *(format MiniMessage mentah)* |
{% endtab %}

{% tab title="Zona, Forecast, & Event" %}
| Placeholder | Contoh Output | Deskripsi |
| :--- | :--- | :--- |
| `%ggfish_zone_current%` | `Coastal Bay — Coral Shores` | Nama zona lokasi pemain saat ini |
| `%ggfish_forecast_status%` | `PEAK` | Status aktivitas Peak Hour zona saat ini |
| `%ggfish_clock%` | `14:30` | Jam internal memancing (`ServerFishingClock`) |
| `%ggfish_event_active%` | `MEGALODON HUNT (11m)` | Ringkasan event aktif utama *(kosong jika tidak ada)* |
{% endtab %}

{% tab title="Leaderboard & Hologram" %}
Kategori valid: **`level`** · **`caught`** · **`weight`** · **`bestiary`** · **`heaviest`**

| Placeholder | Contoh Penggunaan | Output |
| :--- | :--- | :--- |
| `%ggfish_top_<cat>_<rank>_name%` | `%ggfish_top_level_1_name%` | Nama pemain peringkat #1 |
| `%ggfish_top_<cat>_<rank>_value%` | `%ggfish_top_heaviest_1_value%` | Nilai statistik peringkat #1 |
| `%ggfish_top_<cat>_<rank>_line%` | `%ggfish_top_caught_1_line%` | Baris siap pakai (`#1 Ardgin - 318`) |
| `%ggfish_rank_<cat>%` | `%ggfish_rank_level%` | Peringkat milik pemain sendiri (`#4` atau `-`) |

{% hint style="success" %}
Cocok dipakai langsung di **DecentHolograms** atau **FancyHolograms** cukup dengan menempel `%ggfish_top_heaviest_1_line%` sampai `%ggfish_top_heaviest_10_line%`!
{% endhint %}
{% endtab %}
{% endtabs %}
