# Architektura PoetryStream

Přesunuto z CLAUDE.md beze změny obsahu (jen překlad do češtiny a opravené cesty). Projekt Flutteru je v `poetry_stream/`, příkazy se pouštějí z této složky.

## Příkazy
```
flutter pub get
flutter run                         # nebo flutter run -d <device_id>
flutter analyze                     # statická analýza
flutter test                        # nebo flutter test test/widget_test.dart
flutter build ios
flutter build apk
```

## Správa stavu: Riverpod

Appku táhnou tři hlavní providery:

- **`verseProvider`** (`lib/providers/verse_provider.dart`): `StateNotifier` kolem `VerseEngine`. Řídí přehrávání veršů (play/pause/toggle) a drží stav aktuálního veršu.
- **`settingsProvider`** (`lib/providers/settings_provider.dart`): `StateNotifier<UserSettings>` nad lokálním úložištěm Hive. Drží režim zobrazení, časování a téma pozadí; změny ukládá sám.
- **`poemListProvider`** (`lib/providers/poem_providers.dart`): `StateNotifier<List<Poem>>` s celým korpusem básní.

## Tři režimy zobrazení (`DisplayMode`)

1. **stream**: náhodně zamíchané sloky ze všech básní, automatické přehrávání s prolínáním.
2. **reading**: sloky básní popořadě.
3. **browsing**: souvislý scroll básněmi s nekonečným zacyklením.

`stream` a `reading` sdílejí `StreamScreen`, `browsing` má `BrowsingScreen`. Přepíná je `_ModeRouter` v `lib/app.dart` podle `settingsProvider.displayMode`.

## Engine (`lib/engine/`)

- **`VerseEngine`**: cyklování veršů na časovači. Cyklus: fadeIn → display → fadeOut → další verš (délky v `lib/core/constants/timing.dart`). Každé sloce náhodně přidělí styl (font, paleta, velikost) z `VisualConstants`, bez opakování po sobě.
- **`BrowsingController`** (`browsing_controller.dart`): nekonečný scroll přes 3× opakovaný korpus; poblíž okraje skočí zpět do prostřední kopie.

## Vizuální systém (`lib/core/constants/visual.dart`)

12 Google Fonts, 10 barevných palet (text + záře), 6 velikostí písma, 30 % šance na kurzívu. Pozadí: tmavě uhlová základna s animovanými radiálními přechody a zrnitou texturou (smyčka 40 s, `AnimatedBackground` jako `CustomPainter`).

## Perzistence

Hive (`hive_flutter`) ukládá nastavení jako JSON do boxu „settings“. Inicializace v `main.dart` před startem appky.

## Klíčové vzory

- `ConsumerWidget` / `ConsumerStatefulWidget` pro přístup k providerům.
- `WidgetsBinding.instance.addPostFrameCallback` pro inicializaci po vykreslení na obrazovkách.
- Modely mají `toJson`/`fromJson` pro serializaci do Hive.
- Text básně se dělí na sloky na dvojitém novém řádku (`StanzaParser`, `lib/core/utils/stanza_parser.dart`).
- Básně jsou YAML soubory v `assets/poems/` (`default.yaml` zdarma, ostatní placené sbírky), načítá je `poem_providers.dart`; sbírky z YAML se registrují automaticky (`Prompts/07-PLAN-in-app-purchase-flow.md`).

## Telemetrie

Anonymní statistiky přes `ol1n_telemetry`: slovník v `lib/telemetry/`, dokumentace `docs/telemetry.md` (test hlídá shodu). Bez dart-define `TELEMETRY_KEY`/`TELEMETRY_HOST` je ticho. Nová událost je změna privacy policy.

## Jazyk

Obsah básní je česky; UI je lokalizované (cs, en, sk) přes `lib/l10n/`.
