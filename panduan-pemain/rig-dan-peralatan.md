---
description: Cara merakit 5 komponen Rig, menjaga status Balanced, mengelola Durability & Repair, serta teknik Lure Active Retrieve.
icon: screwdriver-wrench
---

# Sistem Rig & Peralatan

Di **GukGukCraft-CustomFishing**, performa memancingmu ditentukan oleh keserasian **5 komponen Rig** yang dirakit di **Rig Workbench** (`/fish workbench`).

---

## Lima Komponen Rig

| Komponen | Penyimpanan | Sifat | Peran Utama |
| :--- | :--- | :---: | :--- |
| **Rod** | Rod Locker | Permanen (Soulbound) | Batas berat (`Max Weight`), rentang Line, **Zone Affinity** (`FRESHWATER`/`SALTWATER`/`ANY`), & `Base Luck`. |
| **Reel** | Rod Locker | Permanen (Soulbound) | Daya rem (`Max Drag`), kecepatan tarik (`Reel Speed`), & `Resilience`. |
| **Line** | Line Locker (`Spool 100m`, maks `500m`) | Consumable | Kapasitas beban (`Max Load`) & `Tension Tolerance`. **Putus saat `LINE SNAP`.** |
| **Hook / Lure** | Hook/Lure Locker (maks `64`/jenis) | Consumable | **Hook** wajib Bait; **Lure** tanpa Bait + *Active Retrieve*. **Hilang saat `LINE SNAP`.** |
| **Bait** | Bait Bag | Consumable | Menarik ikan sesuai *bait tags* & menambah `Lure Speed` (auto-refill otomatis). |

---

## Keseimbangan Rig (*Rig Balance*)

Sistem mengevaluasi kecocokan rasio antara **Rod**, **Reel**, dan **Line** secara otomatis:

| Status | Keausan Durability | Dampak Gameplay |
| :--- | :---: | :--- |
| **🟢 `BALANCED`** | `1.0×` *(Normal)* | Tarikan stabil, ketegangan terkendali, paling efisien untuk duel panjang. |
| **🟡 `MISMATCHED`** | `1.4×` *(Cepat Aus)* | Komponen agak timpang; risiko lonjakan tension meningkat. |
| **🔴 `RISKY`** | `2.0×` *(Sangat Boros)* | Selisih kelas terlalu ekstrem — sangat rentan **`LINE SNAP`** saat melawan ikan besar! |

{% hint style="success" %}
**Tips Merakit `BALANCED`:** Pastikan `Max Load` senar berada di dalam rentang **Rec. Line** milik Rod, dan `Max Drag` Reel mendekati kapasitas senar tersebut.
{% endhint %}

---

## Preset Rig Slots (#1 – #4)

Kamu dapat menyimpan hingga **4 rakitan berbeda** sekaligus (misalnya: Rig #1 Freshwater ringan, Rig #2 Lure predator, Rig #3 Coastal, Rig #4 Deep Sea monster):

| Slot | Syarat Level | Biaya Unlock (NPC Tackle) |
| :---: | :---: | :---: |
| **Rig #1** | Lv 1 | Gratis *(Bawaan)* |
| **Rig #2** | Lv 10 | `5,000` |
| **Rig #3** | Lv 20 | `15,000` |
| **Rig #4** | Lv 30 | `35,000` |

---

## Durability, Repair, & Sell-Back

{% tabs %}
{% tab title="Keausan & Repair" %}
* **Rod & Reel tidak pernah hancur permanen.** Pada durability `0%`, Rig hanya terkunci sampai diperbaiki di **NPC Tackle & Repair → Tab Services**.
* Peringatan otomatis muncul ketika durability turun di bawah **`20%`**.
* Faktor keausan per tangkapan:
  * Tier ikan: `YOUNG (0.8×)` · `COMMON (1.0×)` · `TROPHY (1.35×)` · `UNIQUE (1.75×)`
  * Balance: `BALANCED (1.0×)` · `MISMATCHED (1.4×)` · `RISKY (2.0×)`
* Di tab **Services**, kamu bisa klik satuan untuk memperbaiki 1 item tertentu atau klik **Repair All**.
{% endtab %}

{% tab title="Sell-Back Rod & Reel" %}
* Rod atau Reel lama yang tidak terpakai bisa dijual kembali di **NPC Tackle & Repair** (klik item berstatus *Dimiliki* → klik ulang untuk konfirmasi).
* Nilai jual kembali berkisar **`35% – 50%`** dari harga beli, menyesuaikan rasio sisa durability agar adil dan bebas eksploitasi arbitrase.
{% endtab %}
{% endtabs %}

---

## Depth Selector & Active Retrieve

* **Depth Selector (`SURFACE` / `MID` / `BOTTOM`):** Tekan **`Shift + Klik Kiri`** sebelum melempar untuk memilih kedalaman target.
* **Active Retrieve (Khusus Lure):** Saat memakai **Predator Lure** (*Spoon, Spinner, Popper, Jig, Crankbait, Deep Diver, Abyssal Squid*), ketuk **`Shift`** (Java) atau **Tap `Klik Kiri`** (Bedrock) secara berkala ketika bobber mengapung agar umpan buatan bergerak aktif dan mempercepat gigitan predator!

---

## Baca Juga

{% content-ref url="../ensiklopedia/katalog-tackle.md" %}
[katalog-tackle.md](../ensiklopedia/katalog-tackle.md)
{% endcontent-ref %}
