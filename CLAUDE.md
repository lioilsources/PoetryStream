# PoetryStream

## Účel
Flutter appka, která předvádí českou poezii jako meditativní proud animovaných veršů. Platformy: iOS, Android, macOS, Windows, Linux. Projekt Flutteru je v `poetry_stream/`. Báseň je obsah (česky), UI je cs, en, sk.

## Build a test
Vše ze složky `poetry_stream/`:
```
flutter pub get
flutter analyze --no-fatal-infos   # gate (CI)
flutter test                       # gate (CI)
flutter run -d <device>
flutter build apk | flutter build ios
```
CI: `.github/workflows/ci.yml`. Release: `release-{android,ios,macos,linux,windows}.yml`.

## Mapa
- `poetry_stream/lib/engine/` `VerseEngine` (časovač veršů), `BrowsingController` (nekonečný scroll).
- `lib/providers/` Riverpod: `verse_provider`, `settings_provider` (Hive), `poem_providers`, `purchase_provider`.
- `lib/screens/` `StreamScreen` (stream a čtení), `browsing_screen`. `lib/widgets/`, `lib/models/`.
- `lib/core/constants/` `timing.dart`, `visual.dart` (fonty, palety, velikosti).
- `lib/data/purchase/`, `lib/data/repositories/` nákupy a sbírky.
- `assets/poems/*.yaml` básně: `default.yaml` zdarma, ostatní placené sbírky (YAML se registruje sám).
- `lib/telemetry/` anonymní statistiky, `lib/l10n/` ARB (cs, en, sk).
- `docs/` GitHub Pages (index, privacy-policy, support) a `docs/telemetry.md`.

## Invarianty
- Telemetrie přes `ol1n_telemetry`: slovník v `lib/telemetry/` musí odpovídat `docs/telemetry.md` (hlídá test). Bez dart-define `TELEMETRY_KEY`/`TELEMETRY_HOST` je ticho. Nová událost = změna privacy policy.
- Text básně se dělí na sloky po prázdném řádku (`StanzaParser`); režimy `stream` a `reading` sdílejí `StreamScreen`.
- UI texty přes ARB, žádné natvrdo.

## Kam dál
`docs/architecture.md` (stav, režimy, engine, vizuální systém, vzory), `docs/telemetry.md`, `README.md`, `Prompts/` (plány IAP, UX, ad-hoc distribuce), `CHANGELOG.md`.
