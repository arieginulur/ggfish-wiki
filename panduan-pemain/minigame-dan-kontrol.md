---
description: Panduan lengkap Tension Bar, fase ikan, rem DRAG I–III, kontrol Java vs Bedrock, Boat Lock, dan pengaturan HUD anti-flicker.
icon: gamepad
---

# Minigame & Kontrol

Duel memancing menguji ritme tarikan, manajemen rem reel (**DRAG I–III**), dan pembacaan perilaku ikan secara real-time.

---

## Kontrol Java vs Bedrock

Mode kontrol default adalah **`AUTO`** (otomatis mendeteksi Bedrock melalui Floodgate) dan dapat diubah manual di **`/fish settings`**.

{% tabs %}
{% tab title="Java Edition (SNEAK)" %}
| Aksi | Kontrol |
| :--- | :--- |
| **Lempar Pancing (Cast)** | `Klik Kanan` |
| **Hook-Set saat `STRIKE!`** | `Klik Kanan` |
| **Menarik Ikan (Reel In)** | **Tahan `Shift` (Sneak)** |
| **Mengendurkan Senar** | **Lepas `Shift`** |
| **Ganti Rem `DRAG I / II / III`** | Tekan **`[F]`** (*Swap Off-Hand*) |
| **Active Retrieve (Lure)** | Ketuk `Shift` saat menunggu gigitan |

{% hint style="warning" %}
**Anti-Shift-Spam (*Line Jerk*):** Menekan-lepas `Shift` terlalu cepat (`< 0.50 detik`) — terlebih di **`DRAG III`** — memicu gaya kejut kuadratik pada senar! Rem `DRAG III` yang ketat juga memperlambat pelepasan tension saat ikan lari. **Tariklah secara halus dan ritmis, jangan spam `Shift`!**
{% endhint %}
{% endtab %}

{% tab title="Bedrock Edition (LEFT_CLICK)" %}
| Aksi | Kontrol |
| :--- | :--- |
| **Lempar Pancing (Cast)** | `Tap / Use` |
| **Hook-Set saat `STRIKE!`** | `Tap / Use` |
| **Menarik Ikan (Reel In)** | **Ketuk / Tap `Klik Kiri` (Attack)** secara ritmis |
| **Mengendurkan Senar** | **Berhenti Tap** |
| **Active Retrieve (Lure)** | Tap `Klik Kiri` saat menunggu gigitan |

{% hint style="success" %}
**Ramah Layar Sentuh:** Mode tap Bedrock **bebas dari penalti Shift-Spam** dan otomatis menggunakan HUD **Clean Unicode** (tanpa karakter *negative-space* custom font agar tidak pernah pecah di HP/Console).
{% endhint %}
{% endtab %}
{% endtabs %}

---

## Kunci Tunggangan Air (*Boat & Nautilus Lock*)

{% hint style="info" %}
Selama fase `STRIKE!`, `NIBBLE` (Lure), dan duel `FIGHTING` di atas **`Boat`**, **`ChestBoat`**, **`BambooRaft`**, atau **`Nautilus`** (`1.21.11+`), tombol `Shift` otomatis dikunci sehingga kamu **tidak akan turun/jatuh ke air** saat menahan `Shift`.
{% endhint %}

---

## Fase Perlawanan Ikan

| Fase | Perilaku Ikan | Aksi Terbaik |
| :--- | :--- | :--- |
| **🟢 `TIRED`** | Ikan lelah & pasif | **Tarik penuh (`REEL!`)** — ideal menaikkan ke `DRAG III` untuk memangkas jarak cepat. |
| **🔵 `REST`** | Berenang stabil dengan perlawanan sedang | Tarik ritmis, jaga tension di zona hijau (`45% – 75%`). |
| **🟠 `RUN`** | Kabur menjauh dengan tarikan kuat | **Kendurkan (`EASE!`)** atau turunkan rem ke `DRAG I–II`. |
| **🔴 `THRASH`** | Mengamuk hebat, lonjakan tension tajam | **Lepas tarikan (`STOP!`)** sampai fase mereda. |
| **⚡ `SURGE`** | Sentakan mendadak saat stamina kritis (*Last Stand*) | Segera lepas tarikan! Lonjakan dibatasi aman `<= 92%` agar tidak langsung putus seketika. |

---

## Manajemen Rem Drag (`[F]`)

| Level | Karakteristik | Kapan Dipakai? |
| :---: | :--- | :--- |
| **`DRAG I`** | Tarikan lembut, tension naik sangat lambat | Ikan raksasa, fase `RUN`/`THRASH`, atau senar tipis. |
| **`DRAG II`** | Seimbang *(Default)* | Mayoritas duel harian. |
| **`DRAG III`** | Sangat kuat & ketat | Khusus saat ikan **`TIRED`** untuk menarik cepat — berbahaya bila dipakai saat ikan `RUN`/`THRASH`. |

---

## Kondisi Menang, `LINE SNAP`, & Mode HUD

* **Menang Duel:** Jarak mencapai **`0.0m`** → animasi ikan melompat (*Catch Reveal*) + XP + masuk Fish Net / Inventory.
* **`LINE SNAP!`:** Terjadi jika Tension Bar mentok penuh (**`>= 96%`**) melewati masa tenggang **`0.95 detik`**. **Line & Hook/Lure putus**, sedangkan **Rod & Reel tetap aman**.
* **`FISH ESCAPED`:** Senar terlalu kendur (`0%`) terlalu lama atau pemain mengganti slot hotbar saat duel.

{% hint style="info" %}
**HUD Kedap-Kedip?** Jika server memakai banyak plugin ActionBar lain, buka **`/fish settings`** (atau ubah `config.yml -> hud.minigame-mode`) ke **`BOSSBAR_ONLY`** agar seluruh indikator duel tampil 100% di BossBar atas tanpa konflik ActionBar!
{% endhint %}
