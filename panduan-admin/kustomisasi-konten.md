---
description: Cara menambahkan spesies ikan legend baru lewat YAML, mengatur zona pada Custom Map (WorldGuard / Cuboid / Radius), dan hot-reload.
icon: sliders
---

# Kustomisasi Konten & Zona

Seluruh konten (ikan, zona, tackle, pelabuhan, misi, badge, & event) menggunakan **auto-scan YAML** di dalam `plugins/GukGukCraft-CustomFishing/`. Cukup edit atau tambah file `.yml` baru lalu jalankan **`/ggfish reload`**.

---

## Panduan Kustomisasi

{% tabs %}
{% tab title="Tambah Ikan Legend Baru" %}
Ingin menambah spesies legend baru selain *Megalodon* (misalnya *Ancient Coelacanth* atau *Giant Squid*)?

{% stepper %}
{% step %}
### Buat Definisi Ikan di `fish/`

Tambahkan di `fish/events/event_species.yml` atau buat file baru seperti `fish/legends.yml`:

{% code title="plugins/GukGukCraft-CustomFishing/fish/legends.yml" %}
```yaml
fish:
  ancient_coelacanth:
    display-name: "<#38bdf8><bold>Ancient Coelacanth</bold></#38bdf8>"
    item:
      id: "itemsadder:ggfish:fish_coelacanth"
      fallback: "minecraft:nautilus_shell"
    zones: ["deep_open_sea"]
    event-only: true
    min-weight-kg: 35.0
    max-weight-kg: 95.0
    min-length-cm: 120.0
    max-length-cm: 210.0
    base-price-per-kg: 82.0
    base-xp: 410
    spawn:
      weight: 4.0
      depths: ["BOTTOM"]
      bait-tags: ["DEEP_SEA", "EVENT_RARE"]
      min-hook-tier: 5
    fight:
      strength: 1.55
      stamina: 145.0
      aggressiveness: 0.72
      base-distance-m: 28.0
    trophy-trade:
      min-tier: TROPHY
      trade-fee: 2500.0
      reward:
        id: "itemsadder:ggfish:trophy_plaque"
        fallback: "minecraft:oak_sign"
```
{% endcode %}
{% endstep %}

{% step %}
### Hubungkan ke Rare Hunt *(Opsional)*

Tambahkan event tipe `RARE_HUNT` di `events.yml` dengan `target-species: ["ancient_coelacanth"]` dan `vortex-fish-id: "ancient_coelacanth"`.
{% endstep %}

{% step %}
### Daftarkan Tekstur ItemsAdder & Reload

Daftarkan `fish_coelacanth` di `items_fish.yml` dengan `material: NAUTILUS_SHELL`, jalankan `/iazip`, lalu ketik **`/ggfish reload`**.
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Zona di Custom Map" %}
Untuk **Custom Map** (WorldPainter / WorldMachine) tanpa custom biome, gunakan **WorldGuard Region**, **Cuboid**, atau **Radius POI** di `zones.yml`:

{% code title="plugins/GukGukCraft-CustomFishing/zones.yml" %}
```yaml
zones:
  coastal_bay:
    display-name: "<aqua>Coastal Bay — Coral Shores</aqua>"
    water-type: SALTWATER
    priority: 20
    gate-mode: SOFT
    recommended-level: 10
    min-depth: 3
    open-water-radius: 2
    require-sky-light: true
    require-boat: false
    matcher:
      world: "frontier"
      worldguard-regions: ["p2_coastal_bay", "reef_north"]
      cuboids:
        - "120,40,-350:480,90,-50"
      radius-points:
        - "300,-200,180"
      biomes: []
```
{% endcode %}

{% hint style="success" %}
Berdiri di atas air target lalu jalankan **`/ggfish debug zone`** untuk langsung memverifikasi region WorldGuard, biome, kedalaman, dan zona mana yang aktif!
{% endhint %}
{% endtab %}
{% endtabs %}

---

## Best Practices Admin

{% hint style="warning" %}
* **Selalu gunakan `material: NAUTILUS_SHELL` & `fallback: "minecraft:nautilus_shell"`** untuk setiap spesies ikan baru agar 100% aman dari mesin makanan/kertas Slimefun4 dan Villager Fisherman.
* Berikan **`priority` lebih tinggi** untuk zona spesifik (seperti rawa/danau di dalam pulau) dibandingkan zona laut luas agar tidak tertimpa.
{% endhint %}
