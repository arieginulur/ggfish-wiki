---
description: Tiga tipe World Events (Activity Boost, Rare Hunt Vortex Megalodon, dan Seasonal Event) beserta jadwal dan mekanik keamanannya.
icon: bolt
---

# World Events & Rare Hunt

Event dunia berjalan otomatis berdasarkan jadwal, aktivitas memancing pemain, kalender tanggal musiman, atau dipicu langsung oleh admin (`/ggfish event start`).

---

## Tiga Tipe Event

<table data-view="cards">
<thead>
  <tr>
    <th>Tipe</th>
    <th>Mekanik</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><strong>🌊 ACTIVITY_BOOST</strong></td>
    <td>Meningkatkan laju gigitan (<em>bite speed</em>) &amp; peluang kelas <code>TROPHY</code>/<code>UNIQUE</code> di zona target.</td>
  </tr>
  <tr>
    <td><strong>🦈 RARE_HUNT</strong></td>
    <td>Memunculkan <strong>Hunt Vortex</strong> (partikel pusaran spiral + <code>ItemDisplay</code> siluet raksasa yang berenang di permukaan laut tanpa lag AI mob).</td>
  </tr>
  <tr>
    <td><strong>🎉 SEASONAL</strong></td>
    <td>Aktif otomatis berdasarkan rentang tanggal kalender dunia nyata (<code>MM-DD</code> WIB) seperti Hari Kemerdekaan.</td>
  </tr>
</tbody>
</table>

---

## Daftar Event Bawaan (`events.yml`)

| ID Event | Nama Event | Tipe | Durasi | Keterangan |
| :--- | :--- | :---: | :---: | :--- |
| `feeding_frenzy` | **Feeding Frenzy** | `ACTIVITY_BOOST` | `15 mnt` | Lonjakan aktivitas & kecepatan gigitan di seluruh perairan. |
| `mirefen_migration` | **Mirefen Jungle Migration** | `ACTIVITY_BOOST` | `20 mnt` | Migrasi predator Mirefen dengan peluang Trophy meningkat. |
| `megalodon_hunt` | **MEGALODON HUNT** | `RARE_HUNT` | `15 mnt` | Pusaran laut raksasa + siluet 3D *Ancient Megalodon*! |
| `deep_sea_apex_hunt` | **Deep Sea Apex Hunt** | `RARE_HUNT` | `20 mnt` | Perburuan predator puncak laut dalam termasuk *Crimson Marlin*. |
| `kemerdekaan_hunt` | **Dirgahayu Merdeka Hunt** | `SEASONAL` | `60 mnt` | Event musiman eksklusif *Super Red Arowana* & *Crimson Marlin*. |

---

## Perlindungan Vortex & Notifikasi

{% hint style="info" %}
* **Water-Only Spiral Search:** Vortex `RARE_HUNT` otomatis mencari permukaan air terbuka (`kedalaman >= 2 blok`) terdekat sehingga pusaran tidak pernah muncul di daratan.
* **Auto-Cleanup Entitas:** Setiap `ItemDisplay` diberi PDC tag `ggfish:vortex_event_id` agar bersih sempurna saat event selesai, ikan tertangkap, atau server restart.
* **Discord Webhook:** Mulai & berakhirnya event otomatis dikirim ke `discord-webhooks.events-url` (atau `broadcast-url`).
{% endhint %}
