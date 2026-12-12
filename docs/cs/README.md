# AvoCook

[English](../../README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Español](../es/README.md) · [Italiano](../it/README.md) · [Dansk](../da/README.md) · [Čeština](README.md)

AvoCook je bezplatná open-source aplikace pro iOS a Android. Vyvíjím ji při studiu, abych měl recepty pohromadě, mohl plánovat jídla a každodenní vaření bylo o něco snazší.

[App Store](https://apps.apple.com/app/avocook/id6769012665) · [Google Play](https://play.google.com/store/apps/details?id=app.avocook.mobile) · [APK](https://github.com/Logarex/AvoCook/releases/latest)

[![Stažení APK](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Logarex/AvoCook/badges/apk-downloads.json&logo=android)](https://github.com/Logarex/AvoCook/releases)

<p align="center">
  <img src="../../assets/screenshots/en/recipe_list.png" width="200" alt="Seznam receptů" />
  <img src="../../assets/screenshots/en/recipe.png" width="200" alt="Detail receptu" />
  <img src="../../assets/screenshots/en/planning.png" width="200" alt="Týdenní jídelníček" />
  <img src="../../assets/screenshots/en/stock.png" width="200" alt="Zásoby" />
  <img src="../../assets/screenshots/en/cellar.png" width="200" alt="Vinný sklep" />
</p>

## Funkce

- Recepty s fotkami, kategoriemi, nastavitelným počtem porcí, importem z webu a volitelným Markdownem. Zdarma naskenujete stránky kuchařek, tištěné recepty i PDF přímo v zařízení.
- Přehled lednice, spíže a mrazáku se zadáváním čárových kódů, daty a připomínkami expirace; uložte nákup a po vaření aktualizujte zásoby; volitelná obousměrná synchronizace se zásobami v Nextcloud Pantry pro sdílení s domácností.
- Denní a týdenní jídelníček, jednoduchá jídla, zbytky, uložená menu a historie jídel.
- Vaření krok za krokem, trvalé časovače, místní hlasové příkazy a soukromé poznámky.
- Nápady podle surovin, regionální sezónní kalendáře, převody jednotek a náhrady při pečení.
- Místní nebo sdílené nákupní seznamy, push oznámení, Nextcloud Pantry a Připomínky (Apple Reminders) na iOS.
- Ilustrované PDF kuchařky, sdílení receptů, denní automatická záloha a volitelná synchronizace Moje kuchyně přes Nextcloud.
- Na iPhonu: časovače v Živých aktivitách a v Dynamic Island, widget Dnes, zkratky pro Siri a vyhledávání ve Spotlightu.
- Recepty z komunity k objevování, překládání a sdílení, s nahlašováním a blokováním autorů; volitelný AI asistent s vlastním klíčem API.
- Vinný sklep s ročníky, obdobím zrání, hodnotou, sklepní knihou a připomínkami; přidávejte lahve z etikety, čárového kódu, faktury nebo tabulky a tiskněte QR štítky. Párování jídla a vína offline pro každé naplánované jídlo a volitelný someliér s vlastním klíčem API pro AI.
- Pět barevných palet a karty podle vašeho výběru.

Místní recepty fungují offline a bez účtu. Synchronizace s Nextcloud Cookbook je volitelná; jídelníček, zásoby a soukromé poznámky zůstávají v zařízení, dokud nezapnete synchronizaci Moje kuchyně nebo synchronizaci zásob s Nextcloud Pantry na vlastním Nextcloudu.

## Návody

- [Průvodce kuchyní (anglicky)](../GUIDE.md)
- [Přidání bezplatné AI (anglicky)](../AI_GUIDE.md) · [Data vinného sklepa (anglicky)](../CELLAR.md)
- [Vaše data a připojení](PRIVACY.md)
- [Technická dokumentace (anglicky)](../LOCAL_KITCHEN.md) · [Nextcloud Pantry](../NEXTCLOUD_PANTRY.md) · [Sezónní katalog](../SEASONAL_CATALOG.md) · [Moderování komunity](../COMMUNITY_MODERATION.md)

<details>
<summary>Vývoj a struktura projektu</summary>

## Nastavení pro vývoj

Projekt používá Expo SDK 57, React Native 0.86 a TypeScript. Vyžaduje Node.js >=22.13 a <27. Místní buildy pro iOS používají Xcode 27 a Device Hub; nejnižší podporovaná verze iOS je 16.4.

Místní buildy pro Android vyžadují JDK 17 a Android SDK 36. Pokud váš systém ve výchozím nastavení stále používá starší verzi Javy, nastavte `JAVA_HOME` na instalaci JDK 17.

```bash
npm ci
npm run ios      # iOS simulator
npm run android  # Android emulator
```

Po změně nativních závislostí spusťte `npx expo prebuild --clean` a aplikaci znovu sestavte. Místní hlasové příkazy a připomínky zásob vyžadují místní nativní moduly; Expo Go nestačí.

Při prvním spuštění se zkompiluje vývojový build s nativními moduly. Poté se aplikace otevírá přímo.

Projekty `ios/` a `android/` se generují z `app.json`, `tools/plugins/` a `src/modules/`. Po aktualizaci nativní závislosti nebo SDK spusťte před dalším sestavením `npx expo prebuild --clean`. Na iOS se React Native sestavuje ze zdrojového kódu, protože předpřipravenému frameworku 0.86.3 chybí symbol, který Gesture Handler potřebuje v buildech Debug. První sestavení proto trvá déle.

### Liquid Glass

Na iOS 26+ používají tlačítka nativní ovládací prvky SwiftUI přes [`@expo/ui`](https://docs.expo.dev/versions/v57.0.0/sdk/ui/swift-ui/). SwiftUI zajišťuje také listy (sheets), nabídky a segmentové přepínače. Nativní lišta karet UIKit zůstává při změně stránky připojená, aby se výběr mohl přesouvat mezi kartami. Vyhledávací pole používají [`expo-glass-effect`](https://docs.expo.dev/versions/v57.0.0/sdk/glass-effect/).

Starší verze iOS používají rozostření. Android a režim Omezit průhlednost používají neprůhledné pozadí. Obsah receptů a formuláře ponechte na `GlassPanel`. Po přidání nativního modulu aplikaci znovu sestavte.

Užitečné příkazy:

```bash
npm run typecheck          # TypeScript checks
npm test                   # Unit tests (Vitest)
npm run lint               # ESLint
npm run import:check -- <recipe-url>  # Test a recipe import from a URL
```

---

## Struktura projektu

```
src/
├── App.tsx                        # Vstupní bod, nastavení navigace
├── screens/                       # Obrazovky aplikace (seznam, detail, editor, nastavení…)
├── components/                    # Opakovaně použitelné komponenty UI
├── features/
│   ├── kitchen/                   # Moje kuchyně — každodenní jídla, místně
│   ├── community/                 # Firebase
│   ├── recipes/                   # Místní úložiště (SQLite), logika receptů, záloha/obnovení
│   ├── nextcloud/                 # HTTP klient pro Nextcloud Cookbook
│   ├── import/                    # Import receptů z URL, fotky, PDF a v zařízení
│   ├── shopping/                  # Nákupní seznam a synchronizace s Připomínkami na iOS
│   ├── timers/                    # Kuchyňské časovače
│   ├── preferences/               # Nastavení aplikace
│   └── auth/                      # Ověřování v Nextcloudu
├── i18n/                          # Lokalizace (i18next, 7 jazyků)
├── modules/
│   ├── avocook-native-controls/     # Nativní lišta karet pro iOS
│   └── avocook-timer-notifications/  # Nativní oznámení časovačů
└── theme/                         # Barvy, typografie, sdílené styly
tools/                             # Pluginy pro build a kontrola importu
docs/                              # Dokumentace v dalších jazycích (fr, de, es, it, da, cs)
```

---

</details>

## Nextcloud Cookbook

Vyzkoušení synchronizace:

1. Nainstalujte [aplikaci Cookbook](https://apps.nextcloud.com/apps/cookbook) na instanci Nextcloudu.
2. V nastavení zabezpečení vytvořte **heslo aplikace** (Nastavení → Zabezpečení → Zařízení a relace).
3. V AvoCooku otevřete Nastavení a zadejte URL serveru, uživatelské jméno a toto heslo.

Pokud nezadáte protokol, použije se ve výchozím nastavení HTTPS. Pro server Nextcloud ve vaší důvěryhodné místní síti zadejte výslovně adresu HTTP, například `http://192.168.1.50:8080/nextcloud` nebo `http://nextcloud.local`. HTTP odesílá heslo aplikace a recepty bez šifrování; používejte ho jen v důvěryhodné síti. Přihlašovací údaje zůstávají zašifrované v klíčence zařízení.

---

## Android

APK se zveřejňují v [GitHub releases](https://github.com/Logarex/AvoCook/releases). Stáhněte si `avocook.apk` a nainstalujte ho přímo.

---

## Přispívání

Pull requesty jsou vítány. Pravidla a šablonu PR najdete v [CONTRIBUTING.md](../../.github/CONTRIBUTING.md).

---

## Podpora projektu

Pokud je pro vás AvoCook užitečný, můžete pomoci pokrýt náklady:

**[Přispět přes Revolut](https://revolut.me/logarex)** · **[Přispět přes PayPal](https://paypal.me/logarex31)**

---

## Web

Prezentační web je ve složce `site/`, texty v 7 jazycích jsou v `site/main.js`. Příkaz níže připraví stejné soubory jako GitHub Pages, včetně snímků obrazovky. Web se publikuje do větve `gh-pages` při push do `main` nebo přes ruční workflow Deploy site; push pouze do této větve web nepublikuje.

```bash
node tools/scripts/build-site.mjs
python3 -m http.server 8765 --bind 127.0.0.1 --directory dist/site
```

[http://127.0.0.1:8765/](http://127.0.0.1:8765/)

---

## Licence

Tento projekt je licencován pod licencí [GPLv3](../../LICENSE).
