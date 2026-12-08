---
description: Sistem Fish Net berbasis berat kg, overflow Ikan Fisik, Hold Fish (Flex Mode), serta tabel kapasitas Fish Net & Bait Bag.
icon: box-open
---

# Penyimpanan Ikan & Bait Bag

Hasil tangkapanmu dikelola secara aman agar tidak cepat memenuhi inventory namun tetap fleksibel untuk diperdagangkan antar-pemain.

---

## Mode Penyimpanan Ikan

{% tabs %}
{% tab title="Mode PHYSICAL (Default)" %}
1. Setiap ikan yang tertangkap **diprioritaskan masuk ke Fish Net** (`/fish net`) berdasarkan kapasitas berat `kg`.
2. Jika **Fish Net penuh** atau berat ikan melebihi **`Max Single Fish`**, ikan otomatis **overflow menjadi item Ikan Fisik** di Inventory Minecraft!
3. Kamu bisa klik ikan di `/fish net` untuk **Withdraw ke Inventory** (disimpan di Chest/Shulker, dijual di Auction House, atau di-Trade dengan pemain lain), lalu klik tombol **Deposit** (slot 52) untuk memasukkannya kembali ke Fish Net.
4. Jika **Fish Net & Inventory keduanya penuh**, ikan otomatis masuk **Auto-Release (+35% Bonus XP)** sehingga tetap menghasilkan progresi.

{% hint style="info" %}
**Aman dari Kecelakaan & Slimefun4:** Setiap Ikan Fisik memiliki UUID unik (`maxStackSize = 1`) dan base material **`NAUTILUS_SHELL`** — tidak bisa tidak sengaja dimakan, dimasak, ditukar ke Villager Fisherman, atau diproses mesin makanan/kertas Slimefun4.
{% endhint %}
{% endtab %}

{% tab title="Mode VIRTUAL (Hold Fish)" %}
1. Seluruh tangkapan disimpan 100% virtual di tabel MySQL **Fish Net**.
2. Klik ikan di `/fish net` untuk memegangnya di tangan (**Hold Fish / Flex Mode**) — mendukung model 3D raksasa seperti *Ancient Megalodon*!
3. Item Hold Fish bersifat **Soulbound**: tidak bisa di-drop, masuk container, ItemFrame, ArmorStand, atau trade. Tekan **`[Q]`** atau lempar Alat Pancing untuk langsung mengembalikannya ke Fish Net.
{% endtab %}
{% endtabs %}

---

## Tabel Upgrade Kapasitas

Upgrade Fish Net dan Bait Bag tersedia di **NPC Tackle & Repair → Tab Equipment**:

{% tabs %}
{% tab title="Fish Net (Lv 1 – Lv 6)" %}
| Tier | Syarat Level | Kapasitas Total | Max 1 Ekor Ikan | Biaya Upgrade |
| :---: | :---: | :---: | :---: | :---: |
| **Lv 1** | Lv 1 | `15 kg` | `5 kg` | Gratis |
| **Lv 2** | Lv 5 | `35 kg` | `12 kg` | `1,500` |
| **Lv 3** | Lv 12 | `70 kg` | `25 kg` | `5,500` |
| **Lv 4** | Lv 20 | `120 kg` | `50 kg` | `15,000` |
| **Lv 5** | Lv 28 | `200 kg` | `90 kg` | `32,000` |
| **Lv 6** | Lv 35 | `350 kg` | `200 kg` | `65,000` |
{% endtab %}

{% tab title="Bait Bag (Lv 1 – Lv 5)" %}
| Tier | Syarat Level | Max Jenis Umpan | Max Stok / Jenis | Biaya Upgrade |
| :---: | :---: | :---: | :---: | :---: |
| **Lv 1** | Lv 1 | `4 jenis` | `64` | Gratis |
| **Lv 2** | Lv 6 | `8 jenis` | `128` | `1,200` |
| **Lv 3** | Lv 14 | `12 jenis` | `256` | `4,500` |
| **Lv 4** | Lv 22 | `18 jenis` | `512` | `12,000` |
| **Lv 5** | Lv 30 | `24 jenis` | `1,024` | `28,000` |

{% hint style="success" %}
**Tong Sampah Bait Bag:** Slot jenis umpan penuh? Klik ikon **Cauldron (Mode Buang)** di kiri menu `/fish bait` untuk membuang umpan lama (`x16` per klik atau `Shift-Klik` untuk buang semua).
{% endhint %}
{% endtab %}
{% endtabs %}

---

## Langkah Selanjutnya

{% content-ref url="npc-pelabuhan.md" %}
[npc-pelabuhan.md](npc-pelabuhan.md)
{% endcontent-ref %}
