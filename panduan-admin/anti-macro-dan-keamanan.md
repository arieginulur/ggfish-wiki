---
description: Cara kerja Anti-Macro (LineTangledGui), proteksi anti-exploit 31 event guard, dan jawaban atas pertanyaan umum (FAQ).
icon: shield-halved
---

# Anti-Macro, Keamanan, & FAQ

---

## Sistem Anti-Macro (`AntiMacroService`)

Dirancang untuk menghentikan skrip auto-fisher tanpa menghasilkan *false positive* pada pemain asli:

* **Analisis Reaksi Wall-Clock (`ms`):** Mengukur deviasi standar waktu *Hook-Set* dalam milidetik (`>= 7` sampel, `stdDev < 20ms`).
* **Deteksi Stationary Cast:** Memantau lemparan beruntun tanpa pergerakan badan/pandangan (batas toleran: `14` untuk Java, `18` untuk Bedrock).
* **GUI Tantangan `LineTangledGui` (21 Slot):** Pemain wajib mengklik titik simpul yang benar (disertai 4 umpan pengecoh, acak ulang jika salah klik, & penolakan klik paket instan `< 180ms`).
* **Anti-Relog Bypass:** Status `tangled` bertahan **30 menit** meski pemain relog; staff berizin `ggfish.admin.alerts` & Discord `staff-alerts-url` otomatis mendapat laporan (cooldown 60 detik).

---

## Arsitektur Keamanan ("Fort Knox")

* **31 Event Guard (`SoulboundGuardListener`):** Memproteksi `EQUIPPED_ROD`, `HOLD_FISH`, `PHYSICAL_FISH`, dan `TROPHY_DECOR` dari drop, container, Hopper/Minecart pickup, Dispenser/Dropper, Crafter 1.21+, Campfire, Anvil/Grindstone/Enchant/Smithing/Craft, ArmorStand, ItemFrame, ItemMerge, Villager Fisherman, serta mesin Slimefun4.
* **Atomic Locking & Disconnect Rollback:** Seluruh transaksi jual, withdraw, deposit, trophy trade, dan API memakai kunci `catch_id` atomic + verifikasi `uniqueUid` + `restoreFishAsync` jika pemain terputus tepat di tengah commit DB.
* **100% Async MySQL:** Tidak ada query SQL di Main Thread saat runtime; cache `PlayerProfile` menggunakan `ConcurrentHashMap` & `AtomicLong` versioning dengan antrean *fast-relog*.

---

## Pertanyaan Umum (FAQ)

<details>
<summary>Kenapa ActionBar / bar minigame kadang kedap-kedip?</summary>

Biasanya karena plugin lain (AuraSkills, MMO, RPG HUD) ikut mengirim ActionBar di tick yang sama. Pastikan `auraskills.pause-actionbar-during-fight: true` aktif di `config.yml`, atau ubah `hud.minigame-mode` menjadi **`BOSSBAR_ONLY`** agar seluruh bar duel berpindah ke BossBar atas (0% konflik ActionBar).

</details>

<details>
<summary>Kenapa pemain tidak bisa melempar pancing di kolam dekat rumah?</summary>

Perairan harus memenuhi syarat **Open Water** (bukan kolam kecil `1×1`), memenuhi kedalaman minimal zona (`min-depth`), dan terpapar langit terbuka jika `require-sky-light: true`. Jalankan **`/ggfish debug zone`** untuk melihat detail syarat yang belum terpenuhi.

</details>

<details>
<summary>Apakah aman upgrade dari nama lama GGFish ke GukGukCraft-CustomFishing?</summary>

100% aman! Seluruh command (`/fish`, `/ggfish`), tabel MySQL (`gf_*`), namespace ItemsAdder (`ggfish:*`), PlaceholderAPI (`%ggfish_*%`), dan PDC item (`ggfish:*`) dipatok tetap. Kamu hanya perlu menghapus JAR `GGFish-*.jar` lama dan memindahkan `config.yml` ke folder baru `plugins/GukGukCraft-CustomFishing/`.

</details>

<details>
<summary>Apa yang terjadi jika pemain mati saat memegang Alat Pancing?</summary>

`EQUIPPED_ROD` dicabut dari daftar drop pada prioritas **`LOWEST`** (aman dari Grave/DeathChest/Slimefun) lalu dikembalikan otomatis ke inventory pemain 1 tick setelah respawn.

</details>
