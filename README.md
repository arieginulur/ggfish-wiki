---
description: >-
  Dokumentasi resmi GukGukCraft-CustomFishing v1.0.0 — plugin memancing taktis &
  realistis untuk Java Edition dan Bedrock Edition (Purpur/Paper 1.21.3–1.21.11+).
icon: house
cover: .gitbook/assets/cover-banner.svg
coverY: 0
---

# GukGukCraft-CustomFishing

Selamat datang di wiki resmi **GukGukCraft-CustomFishing (`v1.0.0`)** — sistem memancing taktis bergaya *Fishing Planet* yang dibangun khusus untuk **GukGukCraft Frontier Map** dengan dukungan penuh lintas-platform **Java & Bedrock**.

{% hint style="info" %}
**Versi Rilis:** `v1.0.0` · **Author:** `Ardgin` · **Server:** Purpur / Paper `1.21.3 – 1.21.11+` · **Runtime:** Java 21 + MySQL 8.x · **Command:** `/fish` & `/ggfish`
{% endhint %}

---

## Jelajahi Dokumentasi

<table data-view="cards">
<thead>
  <tr>
    <th>Bagian</th>
    <th>Ringkasan</th>
    <th data-hidden data-card-target data-type="content-ref">Target</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><strong>🚀 Memulai Memancing</strong></td>
    <td>Panduan cepat 3 menit dari pasang Starter Rig hingga menangkap ikan pertamamu.</td>
    <td><a href="panduan-pemain/memulai.md">memulai.md</a></td>
  </tr>
  <tr>
    <td><strong>🎮 Minigame &amp; Kontrol</strong></td>
    <td>Cara membaca Tension Bar, rem Drag I–III, kontrol Java vs Bedrock, dan Boat Lock.</td>
    <td><a href="panduan-pemain/minigame-dan-kontrol.md">minigame-dan-kontrol.md</a></td>
  </tr>
  <tr>
    <td><strong>🐟 Katalog 48 Ikan</strong></td>
    <td>Daftar lengkap 45 spesies reguler di 5 zona + 3 spesies event legendaris.</td>
    <td><a href="ensiklopedia/katalog-ikan.md">katalog-ikan.md</a></td>
  </tr>
  <tr>
    <td><strong>🧰 Katalog Tackle</strong></td>
    <td>Statistik 10 Rods, 7 Reels, 8 Lines, 6 Hooks, 7 Predator Lures, dan 10 Baits.</td>
    <td><a href="ensiklopedia/katalog-tackle.md">katalog-tackle.md</a></td>
  </tr>
  <tr>
    <td><strong>⚙️ Instalasi &amp; Config</strong></td>
    <td>Panduan pasang untuk Admin: MySQL, ItemsAdder, migrasi nama plugin, dan config.yml.</td>
    <td><a href="panduan-admin/instalasi-dan-konfigurasi.md">instalasi-dan-konfigurasi.md</a></td>
  </tr>
  <tr>
    <td><strong>🧩 Integrasi Ekosistem</strong></td>
    <td>Kompatibilitas AuraSkills 2.x, Slimefun4, Geyser/Bedrock, Vault, &amp; WorldGuard.</td>
    <td><a href="panduan-admin/integrasi-ekosistem.md">integrasi-ekosistem.md</a></td>
  </tr>
</tbody>
</table>

---

## Ringkasan Fitur Utama

{% tabs %}
{% tab title="Gameplay Taktis" %}
- **Rig 5 Komponen:** Rakit **Rod, Reel, Line, Hook/Lure, & Bait** dengan sistem keseimbangan (`BALANCED`, `MISMATCHED`, `RISKY`) dan **Depth Selector** (`SURFACE` / `MID` / `BOTTOM`).
- **Minigame Realistis:** Kontrol ketegangan senar, rem **DRAG I–III**, fase perlawanan ikan (`TIRED`, `REST`, `RUN`, `THRASH`, `SURGE`), dan proteksi *Anti-Shift-Spam*.
- **Perairan Natural:** 48 spesies dengan 4 kelas berat alami (`YOUNG`, `COMMON`, `TROPHY`, `UNIQUE`) — tanpa mutasi, tanpa Lava/Void fishing.
{% endtab %}

{% tab title="Cross-Platform Java & Bedrock" %}
- **Deteksi Otomatis (Floodgate):** Pemain Java memakai **Hold/Release `Shift`**, sedangkan pemain Bedrock otomatis memakai **Tap/Click (`LEFT_CLICK`)** yang ramah layar sentuh.
- **Visual Bebas Glitch:** Pemain Bedrock otomatis menerima HUD *Clean Unicode* tanpa karakter *negative-space* ItemsAdder.
- **Boat & Nautilus Lock:** Menahan `Shift` di atas `Boat`, `ChestBoat`, `BambooRaft`, maupun `Nautilus` (`1.21.11+`) tidak akan membuat pemain jatuh ke air saat duel.
{% endtab %}

{% tab title="Ekonomi & Keamanan" %}
- **Fish Net + Ikan Fisik:** Penyimpanan berbasis berat `kg` yang otomatis overflow ke inventory sebagai item unik non-stackable (bisa di-Trade / Auction House / Chest).
- **3 NPC Pelabuhan (`P1, P2, P5, P8`):** Tackle & Repair Shop, Fish Merchant (Daily Demand `+15%`), dan Trophy Taxidermy Trade.
- **Anti-Exploit Total:** 31 event guard *Soulbound*, material dasar ikan `NAUTILUS_SHELL` kebal mesin Slimefun4, serta 100% operasi MySQL asynchronous.
{% endtab %}
{% endtabs %}

---

## Mulai Sekarang

{% content-ref url="panduan-pemain/memulai.md" %}
[memulai.md](panduan-pemain/memulai.md)
{% endcontent-ref %}

{% content-ref url="panduan-admin/instalasi-dan-konfigurasi.md" %}
[instalasi-dan-konfigurasi.md](panduan-admin/instalasi-dan-konfigurasi.md)
{% endcontent-ref %}
