# Siatka Gym

Aplikacja (PWA) do treningu siłowego pod siatkówkę: plan A/B, zapis serii, podpowiedzi powtórzeń i ciężaru na następny trening oraz reguła bólu kolana.

## Jak wystawić na GitHub Pages (z iPhone'a)

1. Rozpakuj `siatka-trening.zip` w aplikacji Pliki (dotknij pliku).
2. W Safari wejdź na github.com → **New repository** → nazwa np. `siatka-trening`, **Public** → Create.
3. W repozytorium: **Add file → Upload files** → zaznacz wszystkie pliki z rozpakowanego folderu (index.html, manifest.json, sw.js, 3 ikony, README.md) → **Commit changes**.
4. **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)` → Save.
5. Po 1–2 minutach strona działa pod `https://TWOJ-LOGIN.github.io/siatka-trening/`.
6. Otwórz ten adres w **Safari** → Udostępnij → **Do ekranu początkowego**.

## Dane

Treningi zapisują się tylko w telefonie (pamięć aplikacji z ekranu początkowego). Regularnie rób kopię: Ustawienia → Eksportuj dane. Usunięcie ikonki z ekranu kasuje dane.

## Logika podpowiedzi

- Ćwiczenia siłowe: podwójna progresja w zakresie powtórzeń (np. 8–12). Wszystkie serie na górnej granicy → +ciężar i dolna granica. Inaczej → cel = najsłabsza seria + 1. Dwa razy poniżej dolnej granicy → −5%.
- Wskoki, rzuty, zamachy: stałe powtórzenia; po 2 treningach z bólem 0–1 → wyżej/ciężej.
- Ból kolana (wpisywany po treningu) wpływa tylko na ćwiczenia na nogi: 3–4 = bez progresji, 5+ = −10% i pominięcie skoków.
