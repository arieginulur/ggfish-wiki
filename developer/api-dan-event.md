---
description: Dokumentasi Developer API (GGFishAPI), FishFilter, dan 7 Custom Bukkit Events untuk integrasi Quest, Job Fisherman, atau HUD eksternal.
icon: code
---

# Developer API & Events

Paket publik **`id.gukgukcraft.ggfish.api`** memudahkan integrasi dengan plugin Quest, Job Fisherman, BetonQuest, maupun HUD kustom.

---

## Setup Dependensi

{% tabs %}
{% tab title="Gradle (Kotlin DSL)" %}
{% code title="build.gradle.kts" %}
```kotlin
dependencies {
    compileOnly(files("libs/GukGukCraft-CustomFishing-1.0.0.jar"))
}
```
{% endcode %}
{% endtab %}

{% tab title="paper-plugin.yml" %}
{% code title="paper-plugin.yml" %}
```yaml
dependencies:
  server:
    GukGukCraft-CustomFishing:
      load: BEFORE
      required: false
```
{% endcode %}
{% endtab %}
{% endtabs %}

---

## Contoh Penggunaan `GGFishAPI`

{% code title="QuestFishingIntegration.java" %}
```java
import id.gukgukcraft.ggfish.api.FishCatchRecord;
import id.gukgukcraft.ggfish.api.FishFilter;
import id.gukgukcraft.ggfish.api.GGFishAPI;

if (GGFishAPI.isAvailable()) {
    // 1. Cek status duel aktif (mis. untuk menjeda ActionBar plugin lain)
    boolean inFight = GGFishAPI.isInMinigameFight(player.getUniqueId());

    // 2. Hitung ikan cocok di Fish Net + Inventory (Ikan Fisik)
    FishFilter filter = FishFilter.builder()
        .fishId("blue_marlin")
        .minWeightKg(40.0)
        .build();
    int owned = GGFishAPI.countMatchingFish(player.getUniqueId(), filter);

    // 3. Konsumsi ikan secara atomic anti-dupe dengan auto-rollback
    if (owned >= 2) {
        GGFishAPI.consumeMatchingFish(player.getUniqueId(), filter, 2)
            .thenAccept(consumed -> {
                if (consumed.size() == 2) {
                    // Berikan hadiah quest!
                }
            });
    }
}
```
{% endcode %}

---

## Referensi API & Custom Events

{% tabs %}
{% tab title="Method GGFishAPI" %}
| Method | Return | Kegunaan |
| :--- | :--- | :--- |
| `isAvailable()` | `boolean` | Cek apakah plugin aktif & siap |
| `isFishing(UUID)` | `boolean` | `true` jika pemain punya sesi memancing aktif |
| `isInMinigameFight(UUID)` | `boolean` | `true` jika pemain sedang berduel minigame |
| `getPlayerProfile(UUID)` | `Optional<PlayerProfile>` | Baca profil in-memory pemain online |
| `getActiveZone(Location)` | `Optional<ZoneDefinition>` | Resolve zona pada koordinat |
| `getForecast(String, int)` | `SlotForecast[]` | Ambil 12 slot prediksi Peak Hour |
| `getGlobalRecord(String)` | `Optional<GlobalRecord>` | Pemegang rekor server untuk 1 spesies |
| `getActiveEvents()` | `List<ActiveEvent>` | Daftar World Event yang sedang aktif |
| `readPhysicalFish(ItemStack)` | `Optional<PhysicalFishData>` | Baca metadata PDC item `PHYSICAL_FISH` |
| `countMatchingFish(UUID, FishFilter)` | `int` | Hitung ikan cocok di Fish Net + Inventory |
| `countMatchingFishInNet(UUID, FishFilter)` | `int` | Hitung ikan cocok di Virtual Fish Net saja |
| `consumeFishFromNet(UUID, FishFilter, int)` | `CompletableFuture<List<FishCatchRecord>>` | Konsumsi atomic dari Fish Net (auto-clear Hold Fish) |
| `consumeMatchingFish(UUID, FishFilter, int)` | `CompletableFuture<List<FishCatchRecord>>` | Konsumsi atomic terpadu Fish Net + Inventory dengan rollback |
{% endtab %}

{% tab title="7 Custom Bukkit Events" %}
Paket: `id.gukgukcraft.ggfish.api.event`

| Event | Kapan Dipanggil | Fitur Penting |
| :--- | :--- | :--- |
| `GGFishCastEvent` | Cast lolos validasi Rig & Zona | `Cancellable`; akses pemain, rig, zona |
| `GGFishCatchEvent` | Duel minigame dimenangkan | Akses `FishCatchRecord`, `Rig`, `finalXp`, `released` |
| `GGFishLineSnapEvent` | Senar putus akibat Overload | Akses pemain, ikan yang lepas, penyebab snap |
| `GGFishSellEvent` | Penjualan ikan di Fish Merchant | Akses daftar ikan, `harbourId`, **`setFinalPayout(double)`** |
| `GGFishRepairEvent` | Perbaikan Rod/Reel di Tackle Shop | Akses biaya & item yang diperbaiki |
| `GGFishLevelUpEvent` | Fishing Level pemain naik | Akses level lama & baru |
| `GGFishEventStartEvent` | World Event dimulai | Akses definisi event & koordinat vortex |
{% endtab %}
{% endtabs %}
