---
description: Kurva Fishing Level, Peak Hour Forecast dengan jam internal anti-Night-Skip, Bestiary, Global Records, 12 Zone Missions, dan 8 Badges.
icon: trophy
---

# Progresi, Forecast, & Misi

---

## Sistem Level & Bonus XP

* **Batas Level:** `Lv 1 – Lv 50` (kurva XP `base: 100.0`, `exponent: 1.65`).
* **Auto-Release Bonus (`+35% XP`):** Aktifkan mode **`AUTO_RELEASE`** di `/fish settings` bila sedang mengejar level cepat. Nyalakan **Trophy Safeguard** agar ikan `TROPHY` & `UNIQUE` tetap otomatis tersimpan.
* **Out-of-Zone XP Cap:** Menggunakan gear jauh di atas level zona (selisih `> 5 Lv`) mengurangi bonus XP agar progresi tetap menantang dan mendorong eksplorasi zona baru.
* **Sinergi AuraSkills 2.x:** Bila server memasang AuraSkills, setiap tangkapan otomatis memberi tambahan XP Fishing AuraSkills (`0.35×` XP GGFish) dan sinergi stat `LUCK` (maks `+8.0`).

---

## Peak Hour Forecast (`/fish forecast`)

**GukGukCraft-CustomFishing** memiliki jam internal **`ServerFishingClock`** (1 Hari Mancing = `20 menit` real-time, dibagi menjadi 12 slot 2-jam `00:00 – 22:00`).

{% hint style="info" %}
Jam memancing internal **persisten di MySQL** dan **100% kebal terhadap Night Skip (tidur)** maupun perintah `/time set`, sehingga kalender *Peak Hour* (`LOW`, `NORMAL`, `HIGH`, `PEAK`) selalu akurat!
{% endhint %}

Di GUI `/fish forecast`, kamu dapat melihat jadwal *Peak Hour* hari ini & besok serta mengklik **slot 17** untuk mengecek daftar **Daily Harbour Demand** di semua pelabuhan (`P1`, `P2`, `P5`, `P8`).

---

## Bestiary, Missions, & Badges

{% tabs %}
{% tab title="Bestiary & Global Records" %}
Buka **`/fish bestiary`** untuk memantau progres koleksimu:

* Mencatat seluruh **45 spesies reguler** + **3 spesies event khusus**.
* Menampilkan jumlah tangkapan pribadi, **Personal Best (PB)** berat `kg`, tier tertinggi (`YOUNG` → `UNIQUE`), serta **Global Server Record** pemegang rekor ikan terberat se-server!
* Memecahkan *Global Server Record* memicu pengumuman publik & embed Discord otomatis.
{% endtab %}

{% tab title="12 Zone Missions" %}
Buka **`/fish missions`** untuk menyelesaikan misi progresif berhadiah XP, uang Vault, dan unlock Badge (otomatis diurutkan: *Siap Klaim → Aktif → Selesai*):

| Zona | Daftar Misi |
| :--- | :--- |
| **Home Island** | `Pemanasan Home Island` · `Panen Mas Great Lake` · `Legenda Ikan Mas Emas` |
| **Deepwood** | `Pemburu Dasar Sungai` · `Migrasi Chinook Salmon` · `Raja Purba Deepwood` |
| **Coastal Bay** | `Patroli Karang Coastal Bay` · `Sambaran Great Barracuda` |
| **Mirefen** | `Apex of Sunken Ruins` · `Duel Goliath Tigerfish` |
| **Deep Open Sea** | `Ujian Samudra Lepas` · `Penguasa Bluefin Tuna` |
{% endtab %}

{% tab title="Profile & 8 Badges" %}
Buka **`/fish profile`** untuk melihat kartu statistik lengkap, **peringkat Leaderboard live**, dan memasang salah satu dari **8 Badges** untuk ditampilkan via `%ggfish_badge%` di TAB / Nametag:

`frontier_rookie` · `river_veteran` · `coastal_angler` · `mirefen_master` · `jungle_predator` · `deep_sea_legend` · `apex_slayer` · `frontier_sovereign`
{% endtab %}
{% endtabs %}
