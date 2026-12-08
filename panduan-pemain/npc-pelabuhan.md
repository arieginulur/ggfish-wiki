---
description: Mengenal 3 layanan NPC di setiap pelabuhan (Tackle & Repair, Fish Merchant dengan Daily Demand +15%, dan Trophy Taxidermy Trade).
icon: store
---

# NPC Pelabuhan & Ekonomi

Empat pelabuhan utama Frontier (**`P1`**, **`P2`**, **`P5`**, **`P8`**) menjadi pusat ekonomi memancing. Semua GUI NPC dirancang **1-tap friendly** agar sama nyamannya di Java maupun Bedrock.

---

## Tiga Layanan NPC Pelabuhan

{% tabs %}
{% tab title="NPC Tackle & Repair" %}
Pusat pembelian, upgrade, dan perawatan seluruh perlengkapan memancing:

* **8 Tab Katalog (Ala Fishing Planet):** `Rods`, `Reels`, `Lines`, `Hooks`, `Lures`, `Baits`, `Equipment`, dan `Services`.
* **Sortir & Filter:** Urutkan berdasarkan Level atau Harga, serta aktifkan filter **Terbuka Saja** untuk menyembunyikan item yang masih terkunci level.
* **Tab Equipment:** Upgrade **Fish Net (Lv 1–6)**, **Bait Bag (Lv 1–5)**, dan buka **Preset Rig Slot (#2–#4)**.
* **Tab Services:** Perbaiki durability Rod & Reel satuan maupun **Repair All** sekaligus.
* **Sell-Back:** Jual kembali Rod/Reel lama yang dimiliki (`35% – 50%` harga beli sesuai sisa durability).
{% endtab %}

{% tab title="NPC Fish Merchant" %}
Tempat menjual seluruh hasil tangkapanmu (mendukung **Fish Net sekaligus Ikan Fisik di Inventory**!):

* **Sell One & Sell All:** Jual satuan 1-tap atau jual massal dengan tombol konfirmasi ganda.
* **Daily Harbour Demand (`+15%`):** Setiap pelabuhan (`P1`, `P2`, `P5`, `P8`) mencari daftar spesies berbeda setiap hari (reset pukul **00:00 WIB**) dengan bonus harga **`+15%`** hingga kuota **`15 ekor / pelabuhan / hari`** per pemain!
* **Trophy Safeguard (Slot 48):** Saat aktif, tombol **Sell All** hanya menjual ikan `YOUNG` & `COMMON` — ikan `TROPHY` & `UNIQUE` tetap aman!

{% hint style="success" %}
**Tips Profit Maksimal:** Cek daftar spesies buruan tiap pelabuhan terlebih dahulu lewat **`/fish forecast`** (klik slot 17 untuk berganti pelabuhan `P1–P8`) sebelum berlayar menjual ikan!
{% endhint %}
{% endtab %}

{% tab title="NPC Trophy & Taxidermy" %}
Ubah tangkapan legendarismu menjadi koleksi pajangan permanen:

* Menerima ikan kelas **`TROPHY`** dan **`UNIQUE`** baik dari **Fish Net** maupun **Inventory (Ikan Fisik)**.
* Menghasilkan item **Trophy Wall Plaque** permanen bertuliskan nama spesies, kelas tier, berat (`kg`), panjang (`cm`), dan nama pemancingnya!
* Trophy Plaque dilindungi dari bahan bakar Furnace & crafting tidak sengaja, namun tetap bisa dipasang atau dipajang bebas.
{% endtab %}
{% endtabs %}

---

## Keamanan Transaksi

Seluruh transaksi di Fish Merchant dan Trophy Trade menggunakan **penguncian atomic `catch_id`** dan verifikasi **`uniqueUid`**. Jika pemain mengalami disconnect mendadak tepat saat transaksi diproses MySQL, biaya Vault otomatis di-refund dan ikan dikembalikan ke Fish Net agar **tidak pernah ada ikan langka yang hilang**.

---

## Baca Juga

{% content-ref url="../ensiklopedia/zona-dan-pelabuhan.md" %}
[zona-dan-pelabuhan.md](../ensiklopedia/zona-dan-pelabuhan.md)
{% endcontent-ref %}
