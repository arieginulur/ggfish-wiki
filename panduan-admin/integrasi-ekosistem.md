---
description: Panduan integrasi modular dengan AuraSkills 2.x, Slimefun4, ItemsAdder, Geyser/Floodgate, Vault, WorldGuard, Grave/DeathChest, & Discord.
icon: puzzle-piece
---

# Integrasi Ekosistem

Seluruh integrasi pihak ketiga bersifat **soft-depend modular** — aktif otomatis saat plugin terpasang tanpa perlu instalasi addon tambahan.

---

## Pilih Plugin Ekosistem

{% tabs %}
{% tab title="AuraSkills 2.x" %}
Integrasi otomatis dan seimbang melalui `config.yml`:

{% code title="config.yml (auraskills)" %}
```yaml
auraskills:
  enabled: true
  xp-multiplier: 0.35
  apply-auraskills-multipliers: true
  luck-synergy:
    enabled: true
    luck-per-stat-point: 0.15
    max-luck-bonus: 8.0
  pause-actionbar-during-fight: true
```
{% endcode %}

* **XP Sync (`0.35×`):** Memberikan tambahan XP Fishing AuraSkills yang proporsional (tidak membuat level AuraSkills cepat mentok).
* **Luck Synergy Berbatas:** Stat `LUCK` AuraSkills menambah Luck GGFish secara halus (`+0.15`/poin, maks **`+8.0`**) agar Rod/Hook/Lure tetap faktor penentu utama.
* **Auto-Pause ActionBar:** Menjeda ActionBar idle AuraSkills selama duel minigame berlangsung agar bar tidak kedap-kedip.
{% endtab %}

{% tab title="Slimefun4 & Grave" %}
Sudah diaudit dan diperkeras untuk ekosistem **Slimefun4** (termasuk fork modern `1.21.11`) serta plugin **Grave / DeathChest**:

* **Material Dasar Ikan = `NAUTILUS_SHELL`:** Ikan Fisik kebal 100% dari *Cooler*, *Food Composter*, *Electric Furnace*, *Auto-Enchanter/Disenchanter*, *ExoticGarden*, resep kertas, & Villager Fisherman — sambil **tetap bebas** masuk Chest/Shulker, Trade, & Auction House!
* **Blokir Multiblock & Mesin:** `DISPENSER`, `DROPPER` (Enhanced Crafting Table, Grind Stone, Juicer, Magic Workbench, Armor Forge, Smeltery, dll.) serta GUI bermuatan holder Slimefun otomatis diblokir untuk Ikan Fisik & item Soulbound.
* **Grave & VIP KeepInventory Safe:** `onDeath` berjalan pada prioritas **`EventPriority.LOWEST`** untuk mencabut `EQUIPPED_ROD` & `HOLD_FISH` sebelum plugin Grave/DeathChest/Slimefun menyalin drops, dan `onRespawn` membersihkan Hold Fish + mencegah duplikasi Rod.
{% endtab %}

{% tab title="ItemsAdder & Geyser" %}
* **ItemsAdder 4.x:** Menyediakan 126 aset (`ggfish:*`) termasuk 10 model rod normal/cast, 46 ikon ikan 2D, model 3D Megalodon, serta UI overlay. Mendukung adapter modular **Nexo** & **Oraxen**.
* **Geyser + Floodgate:** Mendeteksi pemain Bedrock secara otomatis → mengaktifkan kontrol tap `LEFT_CLICK` dan HUD Clean Unicode bebas glitch karakter *negative-space*.
{% endtab %}

{% tab title="Vault, WG, & Discord" %}
* **Vault:** Menggerakkan seluruh transaksi ekonomi di NPC Tackle & Repair, Fish Merchant, Trophy Trade, serta hadiah uang Zone Missions.
* **WorldGuard:** Mendukung deteksi zona berbasis region spasial di Custom Map (`zones.yml -> worldguard-regions`).
* **Discord Webhooks:** Kirim embed otomatis untuk tangkapan `UNIQUE`, pemecahan Global Record, World Events (`events-url`), dan Staff Alert Anti-Macro (`staff-alerts-url`).
{% endtab %}
{% endtabs %}

---

## Lihat Referensi PlaceholderAPI

{% content-ref url="placeholderapi.md" %}
[placeholderapi.md](placeholderapi.md)
{% endcontent-ref %}
