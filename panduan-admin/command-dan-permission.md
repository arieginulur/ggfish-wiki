---
description: Daftar lengkap command pemain (/fish), command admin (/ggfish), cara menghubungkan ke NPC Citizens/FancyNpcs, dan daftar permission.
icon: terminal
---

# Command & Permission

Seluruh command menggunakan prefix ringkas `/fish` dan `/ggfish`.

---

## Daftar Command

{% tabs %}
{% tab title="Pemain (/fish)" %}
**Alias:** `/fishing`, `/pancing` · **Permission:** `ggfish.use` *(default: `true`)*

| Command | Fungsi |
| :--- | :--- |
| `/fish` atau `/fish menu` | Membuka Hub Utama |
| `/fish workbench` | Membuka Rig Workbench & Rod Locker |
| `/fish net` | Membuka Fish Net (Withdraw/Deposit & Release) |
| `/fish bait` | Membuka Bait Bag virtual |
| `/fish forecast` | Membuka grafik Peak Hour & Daily Harbour Demand |
| `/fish bestiary` | Membuka Bestiary & Global Records |
| `/fish missions` | Membuka 12 Zone Missions |
| `/fish profile` | Membuka Profile, Rank Leaderboard, & Badges |
| `/fish settings` | Membuka pengaturan Kontrol, Catch Mode, & HUD |
| `/fish equip` / `/fish unequip` | Memasang / menyimpan kembali Alat Pancing Soulbound |
| `/fish top [level\|caught\|weight\|bestiary\|heaviest]` | Menampilkan Top 10 Leaderboard di chat |
| `/fish help` | Panduan singkat memancing |
{% endtab %}

{% tab title="Admin: Sistem & NPC" %}
**Alias:** `/ggf` · **Permission:** `ggfish.admin` *(default: `op`)*

| Command | Fungsi |
| :--- | :--- |
| `/ggfish info` | Versi plugin & ringkasan seluruh konten termuat |
| `/ggfish reload` | Hot-reload seluruh file YAML config & konten |
| `/ggfish debug zone` | Cek zona, WorldGuard region, biome, & Open Water di lokasi admin |
| `/ggfish debug <player>` | Inspeksi profil, Rig aktif, & statistik pemain |
| `/ggfish simcatch <player> [count]` | Simulasi tangkapan untuk uji drop rate |
| `/ggfish refreshlb` | Paksa refresh cache Leaderboard dari MySQL |
| `/ggfish open tackle <player>` | Membuka GUI **NPC Tackle & Repair** |
| `/ggfish open merchant <player> [P1\|P2\|P5\|P8]` | Membuka GUI **NPC Fish Merchant** sesuai pelabuhan |
| `/ggfish open trophy <player>` | Membuka GUI **NPC Trophy & Taxidermy** |

{% hint style="success" %}
**Hubungkan ke Citizens / FancyNpcs / ZNPCsPlus:** Pasang command console saat klik kanan NPC:
* `ggfish open tackle %player_name%`
* `ggfish open merchant %player_name% P2`
* `ggfish open trophy %player_name%`
{% endhint %}
{% endtab %}

{% tab title="Admin: Gear, Event, & Data" %}
**Permission:** `ggfish.admin` *(default: `op`)*

| Command | Fungsi |
| :--- | :--- |
| `/ggfish giverod <player> <rod_id>` | Berikan Rod permanen ke Rod Locker |
| `/ggfish givereel <player> <reel_id>` | Berikan Reel permanen ke Rod Locker |
| `/ggfish giveline <player> <line_id> <meters>` | Tambah stok senar (meter) ke Line Locker |
| `/ggfish givehook <player> <hook_lure_id> <amount>` | Tambah stok Hook/Lure |
| `/ggfish givebait <player> <bait_id> <amount>` | Tambah umpan ke Bait Bag |
| `/ggfish event list` | Lihat semua event & status aktifnya |
| `/ggfish event start <event_id> [here]` | Mulai event dunia (`here` = cari air terdekat posisi admin) |
| `/ggfish event stop <event_id\|all>` | Hentikan 1 event atau semua event aktif |
| `/ggfish antimacro test\|status\|clear <player>` | Uji `LineTangledGui`, cek skor, atau reset status anti-macro |
| `/ggfish addxp <player> <amount>` | Tambah Fishing XP pemain |
| `/ggfish setlevel <player> <level>` | Atur Fishing Level pemain |
| `/ggfish admin reset <player>` | Reset penuh data memancing pemain di MySQL & cache |
| `/ggfish admin migrate <old> <new>` | Migrasi data antar-UUID / nama akun |
{% endtab %}
{% endtabs %}

---

## Daftar Permission

| Permission | Default | Keterangan |
| :--- | :---: | :--- |
| `ggfish.use` | `true` | Menggunakan seluruh fitur & command pemain (`/fish`) |
| `ggfish.admin` | `op` | Akses penuh command admin (`/ggfish`) |
| `ggfish.admin.alerts` | `op` | Menerima alert chat real-time dari sistem Anti-Macro |
| `ggfish.antimacro.bypass` | `false` | Bypass pengecekan Anti-Macro otomatis *(explicitly `false` bahkan untuk OP)* |
