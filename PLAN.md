# Plán: propagace německého webu injektoren-ausbau-mobile.eu do 100 km na německé straně

Stav: **připraveno jen lokálně** v `/workspace/eu-local-seo/` (větev `local-seo`). Nic nebylo nahráno na GitHub ani na Plesk, nic nebylo odesláno ani zveřejněno, nikde jsem se nepřihlašoval a nic jsem nekoupil.
Datum: 7. 12. 2026 (Europe/Prague).

---

## Shrnutí pro pana Bermanna (česky)

1. **Okruh 100 km od Rumburku** na německé straně pokrývá celý **Landkreis Görlitz**, **Landkreis Bautzen**, **Landkreis Sächsische Schweiz-Osterzgebirge**, **Drážďany** a část **Landkreis Meißen**. Vzdušnou čarou je v okruhu i kousek Braniborska (Spremberg, Senftenberg, Cottbus). Po silnici jsou Meißen, Großenhain, Riesa a Freiberg už přes 100 km. Chemnitz je mimo (115 km vzdušnou čarou).
2. **Nové stránky na webu (jen lokálně):** stránka **Einsatzgebiet** (`einsatzgebiet.html`) a **7 městských stránek**: Zittau, Löbau, Bautzen, Görlitz, Sebnitz, Pirna, Dresden. Mají stejný design jako zbytek webu, německé texty, údaje o cestě, tlačítka Anrufen/WhatsApp a odkazy mezi sebou. Do `sitemap.xml` jsem přidal 8 nových adres. Do horního menu jsem přidal položku „Einsatzgebiet“. Na úvodní stránce je to jediná změna, hlavní fotky (hero) jsem se nedotkl.
3. **Bezplatné katalogy:** nejdůležitější je **Google Unternehmensprofil**. U mobilní služby jde nastavit jako „Einzugsgebiet“ (až 20 oblastí) a adresu v Rumburku lze skrýt. Dále Bing Places a Apple Business. **Gelbe Seiten / Das Örtliche / Das Telefonbuch** mají jeden společný bezplatný formulář, ale **PSČ je omezené na 5 číslic a pole pro zemi tam není**. České PSČ „408 01“ má mezeru, takže **pravděpodobně vyžadují německou adresu** (neověřeno odesláním). 11880 a werkenntdenBESTEN mají také společný formulář bez pole pro zemi. **ITSBETTER** má v seznamu zemí přímo „Tschechien“.
4. **Texty k vlastnímu zveřejnění:** německý příspěvek do facebookových skupin a německý dopis pro autoservisy (B2B) jsou ve složce `texte/`. **Neposílat hromadně**: nevyžádaná reklamní e-mailová reklama je v Německu zakázaná (UWG § 7). Servisy oslovovat jednotlivě, nejdřív telefonicky nebo s jejich souhlasem.

---

## 1) Německá města a okresy do ~100 km od Rumburku

Výchozí bod: Rumburk **50,951° N, 14,557° O** (Wikipedia uvádí 50,9522 / 14,5542, rozdíl je zanedbatelný).
- **Luftlinie** = vzdušná čára (haversine) ze souřadnic obcí podle Wikipedie/Wikidat.
- **Fahrstrecke / Fahrzeit** = nejrychlejší trasa autem podle OSRM (OpenStreetMap), bez provozu, zaokrouhleno.
- **Einwohner** = Wikidata, stav 31. 12. 2025.

**Okresy v okruhu (vzdušnou čarou):**
- Landkreis Görlitz (Sasko): celý v okruhu, přímo za hranicí
- Landkreis Bautzen (Sasko): celý v okruhu
- Landkreis Sächsische Schweiz-Osterzgebirge (Sasko): celý v okruhu
- Kreisfreie Stadt Dresden: 58 km vzdušnou čarou / 73 km po silnici
- Landkreis Meißen (Sasko): Radebeul 65/96 km, Coswig 71/102 km, Meißen 79/110 km, Großenhain 81/120 km, Riesa 97/138 km
- Braniborsko: Spremberg 70/92 km, Senftenberg 74/99 km, Cottbus 91/113 km, Elsterwerda 91/137 km
- Landkreis Mittelsachsen: Freiberg 85/139 km
- Mimo okruh: Chemnitz 115 km vzdušnou čarou

| Ort | Landkreis | Einwohner (31.12.2025) | Luftlinie | Fahrstrecke | Fahrzeit (OSRM) |
|---|---|---:|---:|---:|---:|
| Seifhennersdorf | Landkreis Görlitz | 3 516 | 4,6 km | 5 km | 8 min |
| Ebersbach-Neugersdorf | Landkreis Görlitz | 10 749 | 4,6 km | 7 km | 11 min |
| Großschönau | Landkreis Görlitz | 5 081 | 9,6 km | 13 km | 18 min |
| Neusalza-Spremberg | Landkreis Görlitz | 3 031 | 10,0 km | 13 km | 20 min |
| Oppach | Landkreis Görlitz | 2 174 | 12,5 km | 16 km | 23 min |
| Sohland an der Spree | Landkreis Bautzen | 6 187 | 14,0 km | 16 km | 19 min |
| Herrnhut | Landkreis Görlitz | 5 654 | 14,8 km | 22 km | 24 min |
| Löbau | Landkreis Görlitz | 14 469 | 17,7 km | 25 km | 28 min |
| Oybin | Landkreis Görlitz | 1 271 | 17,8 km | 24 km | 33 min |
| Schirgiswalde-Kirschau | Landkreis Bautzen | 5 754 | 18,1 km | 22 km | 27 min |
| Zittau | Landkreis Görlitz | 24 958 | 18,6 km | 21 km | 30 min |
| Sebnitz | Landkreis Sächsische Schweiz-Osterzgebirge | 9 356 | 19,2 km | 26 km | 31 min |
| Wilthen | Landkreis Bautzen | 4 596 | 19,9 km | 24 km | 31 min |
| Bernstadt a. d. Eigen | Landkreis Görlitz | 3 083 | 21,6 km | 30 km | 32 min |
| Neustadt in Sachsen | Landkreis Sächsische Schweiz-Osterzgebirge | 11 740 | 25,2 km | 35 km | 39 min |
| Ostritz | Landkreis Görlitz | 2 204 | 27,2 km | 39 km | 43 min |
| Reichenbach/O.L. | Landkreis Görlitz | 4 520 | 27,2 km | 37 km | 38 min |
| Bautzen | Landkreis Bautzen | 37 306 | 27,3 km | 33 km | 43 min |
| Bad Schandau | Landkreis Sächsische Schweiz-Osterzgebirge | 3 259 | 28,8 km | 39 km | 48 min |
| Hohnstein | Landkreis Sächsische Schweiz-Osterzgebirge | 3 076 | 31,0 km | 41 km | 50 min |
| Bischofswerda | Landkreis Bautzen | 10 519 | 32,9 km | 48 km | 51 min |
| Königstein (Sächs. Schweiz) | Landkreis Sächsische Schweiz-Osterzgebirge | 2 082 | 34,2 km | 45 km | 56 min |
| Stolpen | Landkreis Sächsische Schweiz-Osterzgebirge | 5 405 | 34,9 km | 46 km | 52 min |
| Görlitz | Landkreis Görlitz | 55 065 | 37,5 km | 50 km | 52 min |
| Niesky | Landkreis Görlitz | 9 172 | 42,2 km | 60 km | 57 min |
| Pirna | Landkreis Sächsische Schweiz-Osterzgebirge | 40 039 | 43,2 km | 58 km | 69 min |
| Großröhrsdorf | Landkreis Bautzen | 9 480 | 43,5 km | 61 km | 64 min |
| Pulsnitz | Landkreis Bautzen | 7 250 | 45,9 km | 66 km | 64 min |
| Kamenz | Landkreis Bautzen | 16 878 | 47,9 km | 65 km | 69 min |
| Heidenau | Landkreis Sächsische Schweiz-Osterzgebirge | 16 597 | 48,1 km | 63 km | 75 min |
| Radeberg | Landkreis Bautzen | 18 667 | 48,4 km | 60 km | 69 min |
| Dohna | Landkreis Sächsische Schweiz-Osterzgebirge | 6 029 | 49,0 km | 65 km | 77 min |
| Rothenburg/O.L. | Landkreis Görlitz | 3 953 | 51,2 km | 80 km | 69 min |
| Glashütte | Landkreis Sächsische Schweiz-Osterzgebirge | 6 304 | 55,4 km | 81 km | 96 min |
| Hoyerswerda | Landkreis Bautzen | 30 458 | 57,7 km | 72 km | 81 min |
| Dresden | Kreisfreie Stadt Dresden | 562 764 | 58,3 km | 73 km | 87 min |
| Weißwasser/O.L. | Landkreis Görlitz | 14 887 | 61,3 km | 87 km | 86 min |
| Dippoldiswalde | Landkreis Sächsische Schweiz-Osterzgebirge | 13 880 | 62,7 km | 91 km | 99 min |
| Freital | Landkreis Sächsische Schweiz-Osterzgebirge | 39 174 | 63,8 km | 83 km | 93 min |
| Radebeul | Landkreis Meißen | 33 081 | 65,1 km | 96 km | 84 min |
| Bad Muskau | Landkreis Görlitz | 3 508 | 67,1 km | 90 km | 88 min |
| Spremberg | Landkreis Spree-Neiße (Brandenburg) | 20 900 | 70,1 km | 92 km | 97 min |
| Coswig | Landkreis Meißen | 20 479 | 71,0 km | 102 km | 89 min |
| Senftenberg | Landkreis Oberspreewald-Lausitz (Brandenburg) | 23 147 | 73,9 km | 99 km | 104 min |
| Meißen | Landkreis Meißen | 28 863 | 79,1 km | 110 km | 99 min |
| Großenhain | Landkreis Meißen | 17 974 | 80,8 km | 120 km | 101 min |
| Freiberg | Landkreis Mittelsachsen | 41 205 | 85,2 km | 139 km | 113 min |
| Cottbus | Kreisfreie Stadt Cottbus (Brandenburg) | 95 140 | 91,3 km | 113 km | 120 min |
| Elsterwerda | Landkreis Elbe-Elster (Brandenburg) | 7 592 | 91,4 km | 137 km | 116 min |
| Riesa | Landkreis Meißen | 29 238 | 96,7 km | 138 km | 117 min |
| Chemnitz ⚠ >100 km | Kreisfreie Stadt Chemnitz | 247 252 | 115,3 km | 164 km | 124 min |

**Hlavní města pro propagaci (doporučené pořadí podle blízkosti a velikosti):**
1. Zittau – 19 km vzdušnou čarou / 21 km po silnici – 24 958 obyv.
2. Löbau – 18 / 25 km – 14 469 obyv.
3. Sebnitz – 19 / 26 km – 9 356 obyv.
4. Bautzen – 27 / 33 km – 37 306 obyv.
5. Görlitz – 38 / 50 km – 55 065 obyv.
6. Pirna – 43 / 58 km – 40 039 obyv.
7. Dresden – 58 / 73 km – 562 764 obyv.
Další vhodné: Ebersbach-Neugersdorf (5/7 km), Seifhennersdorf (5/5 km), Neustadt i. Sa. (25/35 km), Bischofswerda (33/48 km), Kamenz (48/65 km), Hoyerswerda (58/72 km), Freital (64/83 km), Radebeul (65/96 km).

---

## 2) Co web už měl a co jsem přidal (lokálně)

**Stav před úpravou:** žádné stránky pro města ani stránka „Einsatzgebiet“ (einsatzgebiet.html vrací 404). V sitemap.xml bylo 7 adres. JSON-LD (AutoRepair) měl `areaServed`: Tschechien + Sachsen. V textech je zmínka „grenznahes Sachsen“ a „Grenze zum Landkreis Görlitz und zur Sächsischen Schweiz“.

**Přidáno / změněno ve větvi `local-seo`:**

| Soubor | Změna |
|---|---|
| `einsatzgebiet.html` (nový) | Německá stránka „Einsatzgebiet in Sachsen“: 7 karet městských stránek, 4 regiony se seznamy obcí (km po silnici, počet obyvatel), postup práce, tabulka vzdáleností 51 obcí, CTA. JSON-LD: AutoRepair s rozšířeným `areaServed` (Tschechien, Sachsen, LK Görlitz, LK Bautzen, LK Sächsische Schweiz-Osterzgebirge, LK Meißen, Dresden + 6 měst) a ItemList městských stránek. |
| `injektoren-ausbau-zittau.html` (nový) | Městská stránka: úvod, Anfahrt (vzdálenost, směr trasy přes hranici), údaje, 4 služby, místní část pro servisy, postup ve 4 krocích, FAQ (3 otázky), odkazy na okolní města, CTA. JSON-LD: Service + areaServed City, BreadcrumbList, FAQPage. |
| `injektoren-ausbau-loebau.html` (nový) | totéž, vlastní text (zaměřeno na utržené žhavicí svíčky) |
| `injektoren-ausbau-bautzen.html` (nový) | totéž, vlastní text (dodávky a diesely) |
| `injektoren-ausbau-goerlitz.html` (nový) | totéž, vlastní text (čištění šachet vstřikovačů) |
| `injektoren-ausbau-sebnitz.html` (nový) | totéž, vlastní text (utržené šrouby, závity) |
| `injektoren-ausbau-pirna.html` (nový) | totéž, vlastní text (proč se vstřikovač zapeče) |
| `injektoren-ausbau-dresden.html` (nový) | totéž, vlastní text (partner pro autoservisy v Drážďanech) |
| `assets/css/einsatzgebiet-20261207.css` (nový) | Styly jen pro nové stránky (karty, tabulka, kroky, FAQ). Na mobilu tabulka skrývá sloupce Landkreis a Einwohner, aby nic nepřetékalo. Stávající CSS soubory jsou beze změny. |
| `sitemap.xml` | +8 URL (einsatzgebiet + 7 měst), lastmod 2026-12-07 |
| `index.html` | **jen 1 řádek**: položka „Einsatzgebiet“ v horním menu. Hero a zbytek beze změny. |
| `galerie.html`, `vytahovani-vstrikovacu.html`, `vytahovani-zalomenych-zhavicich-svicek.html`, `cisteni-sachet-vstrikovacu.html`, `impressum.html`, `datenschutz.html` | jen položka „Einsatzgebiet“ v horním menu |

Poznámky:
- Obsah každé městské stránky je jiný (cca 500–600 slov), nejde o kopii se změněným názvem města.
- WhatsApp tlačítka na nových stránkách mají předvyplněnou německou zprávu: „Guten Tag, ich brauche Hilfe beim Ausbau eines Injektors bzw. einer Glühkerze. Fahrzeug/Motor: – Standort:“
- Na nových stránkách není věta „Ich spreche Tschechisch“ (podle pokynu, že německý web má mluvit se zákazníky německy). Na úvodní stránce jsem ji nechal, protože tam pracuje jiný pracovník.
- Mobil: na nových stránkách nic nepřetéká do strany (ověřeno při šířce 390 px). Kdyby se odkaz „Einsatzgebiet“ přidal i do patičky, na mobilu by patička přetekla, proto je jen v horním menu.

**Náhledy:**
- `preview/zittau-desktop-1366-oben.png`, `preview/zittau-desktop-1366-fullpage.png`
- `preview/zittau-mobile-390-oben.png`, `preview/zittau-mobile-390-fullpage.png`
- `preview/einsatzgebiet-desktop-1366-oben.png`, `preview/einsatzgebiet-desktop-1366-fullpage.png`
- `preview/einsatzgebiet-mobile-390-oben.png`, `preview/einsatzgebiet-mobile-390-fullpage.png`

**Git:** lokální commit na větvi `local-seo`, bez push.

---

## 3) Bezplatné německé katalogy a platformy

Ověřeno = stránku jsem otevřel a údaj je na ní přímo uveden. Neověřeno = stránka byla blokovaná (403) nebo údaj na ní nebyl.

| Platforma | Bezplatný zápis? | Německá adresa / telefon potřeba? | Registrace (URL) | Ověření |
|---|---|---|---|---|
| **Google Unternehmensprofil** | Ano, zdarma. Pro mobilní služby režim „Einzugsgebiet“: až 20 oblastí (města, okresy), celek max. cca 2 hodiny jízdy od sídla. Adresu lze skrýt. | Skutečná adresa je potřeba kvůli ověření, ale nemusí být německá (Rumburk). Veřejně se u mobilní služby zobrazí jen Einzugsgebiet. Pozor: pravidlo „Do not attempt to sign in to any Google account“, profil musí založit pan Bermann sám. | https://business.google.com/ | Ověřeno (stránka + nápověda Google k Einzugsgebiet) |
| **Bing Places for Business** | Ano, zdarma. Lze importovat z Google profilu. Lze nastavit obsluhované území a skrýt adresu. | Potřebuje skutečnou adresu. Zda Bing podporuje české adresy, jsem neověřil (nápověda se nenačetla). | https://www.bing.com/forbusiness/ | Částečně ověřeno |
| **Apple Business** (dříve Apple Business Connect, od 4/2026) | Ano, zdarma. | Apple vyžaduje ověření firmy (název, adresa, telefon). Na seznamu nepodporovaných zemí **není** Česko ani Německo. | https://business.apple.com/ | Ověřeno (seznam nepodporovaných regionů) |
| **Gelbe Seiten** | Ano, „kostenfreies Firmenprofil“. Pozor: „Starteintrag“ je zdarma jen 3 měsíce a pak přejde na předplatné 29,90 €/měsíc. Volit jen Grundeintrag. | Formulář **nemá pole pro zemi**, **PSČ max. 5 znaků** (české „408 01“ s mezerou = 6 znaků). **Pravděpodobně jen německá adresa.** Nezkoušeno. | https://www.gelbeseiten.de/eintragsservice/ | Ověřeno (formulář) |
| **Das Örtliche** | Ano, stejný formulář jako Gelbe Seiten („Ein Eintrag, drei Verzeichnisse“). | Stejně jako Gelbe Seiten. | https://www.dasoertliche.de/eintragsservice/ | Ověřeno |
| **Das Telefonbuch** | Ano, stejný formulář. | Stejně jako Gelbe Seiten. | https://www.dastelefonbuch.de/eintragsservice | Ověřeno |
| **11880.com** | Ano, „Kostenloser Firmeneintrag“, zároveň i na werkenntdenBESTEN. | Formulář bez pole pro zemi, telefon se zadává jako „Vorwahl“ (německý formát). Zahraniční adresa neověřena. | https://firma-eintragen-kostenlos.11880.com/ | Ověřeno (formulář) |
| **werkenntdenBESTEN** | Ano, zdarma (společný formulář s 11880). | Stejně jako 11880. | https://business.werkenntdenbesten.de/firma-eintragen | Ověřeno |
| **golocal** | „Kostenlos eintragen“ / „Geschäftseintrag übernehmen“. Stránka je zaměřená na Německo („Ihr Unternehmen eintragen – Deutschland“). | Neověřeno. | https://www.golocal.de/unternehmen/ | Částečně |
| **KennstDuEinen** | Ano, „Firma kostenlos eintragen“. | Neověřeno. | https://www.kennstdueinen.de/serviceProvider/registerForm | Ověřeno, že je zdarma |
| **ITSBETTER** (B2B katalog) | Ano, „dauerhaft 0 €, ohne Laufzeit“. | **Ne.** V poli „Land“ je **Tschechien**. | https://itsbetter.com/firma-eintragen/ | Ověřeno |
| **europages** (B2B, Evropa) | Ano, bezplatná registrace dodavatele. | Ne, evropská B2B platforma. | https://www.europages.com/ | Ověřeno přes nápovědu europages |
| **Yelp** | Bezplatný zápis existuje, ale Yelp uvádí, že reklamu nabízí jen v USA a Kanadě a podpora pro firmy mimo ně je omezená. yelp.de vrátil 403. | Neověřeno. | https://biz.yelp.de/ | Neověřeno |
| **meinestadt.de** | Podle zdroje třetí strany stojí firemní zápis od 39 €/měsíc. Stránka vrátila 403. | Neověřeno. | https://branchenbuch.meinestadt.de/ | Neověřeno, **spíš placené** |
| **Cylex** | Bezplatný zápis existuje, ale formulář hlásil: „Online-Formulare sind nur für Unternehmen verfügbar, die sich aus ihrem Heimatland anmelden.“ | Pravděpodobně omezení podle země. | https://www.cylex.de/ | Neověřeno (403) |
| **Werkstatt-Finder.de** (oborový katalog dílen) | Cena neuvedena. | Neověřeno. | https://werkstatt-finder.de/werkstatt-eintragen/neu/ | Neověřeno |
| GoYellow | Přesměruje na gelbeseiten.de. | Jako Gelbe Seiten. | – | Ověřeno (přesměrování) |

**Doporučené pořadí (zdarma, největší efekt):**
1. Google Unternehmensprofil jako „Einzugsgebiet“: LK Görlitz, LK Bautzen, LK Sächsische Schweiz-Osterzgebirge, Dresden, LK Meißen (založí pan Bermann sám).
2. Bing Places (import z Google) a Apple Business.
3. Gelbe Seiten / Das Örtliche / Das Telefonbuch: nejdřív ověřit, zda přijmou českou adresu. **Nevymýšlet německou adresu.**
4. 11880 + werkenntdenBESTEN, KennstDuEinen.
5. B2B: ITSBETTER (podporuje Tschechien), europages.

**Texty pro katalogy:** `texte/firmenbeschreibung-de.txt` (krátký 155 znaků, dlouhý 730 znaků, kategorie, jednotné kontaktní údaje).

---

## 4) Návrhy textů (německy) k vlastnímu zveřejnění panem Bermannem

- Facebook příspěvek: `texte/facebook-post-de.txt`
- B2B dopis / e-mail pro autoservisy: `texte/b2b-werkstaetten-de.txt`

**Facebookové skupiny, které se podařilo najít (veřejné podle výsledků vyhledávání):**
- Kleinanzeigen Görlitz, Löbau, Bautzen, Zittau (veřejná): https://www.facebook.com/groups/kleinanzeigenmarkt.landkreis.goerlitz/
- Die schöne Oberlausitz mit dem Zittauer Gebirge und Umgebung :-) (veřejná): https://www.facebook.com/groups/1201841936576767/
- Freunde von Zittau (veřejná): https://www.facebook.com/groups/FreundevonZittau/
- Freunde von Bautzen (veřejná): https://www.facebook.com/groups/Freunde.von.Bautzen/
- Menschen für die Oberlausitz (veřejná): https://www.facebook.com/groups/901130990240904/
- Kfz-Schrauber (veřejná, celoněmecká, ne regionální): https://www.facebook.com/groups/623848508374037/

Místní facebookovou skupinu přímo pro autoservisy nebo auta v Oberlausitz nebo Drážďanech jsem nenašel. „Kleinanzeigen Dresden“ je soukromá. Před zveřejněním je potřeba zkontrolovat pravidla skupiny (některé zakazují reklamu). Vhodná je i vlastní facebooková stránka Renovo Servis.

**Upozornění k B2B oslovení:** nevyžádané reklamní e-maily jsou v Německu i mezi firmami bez předchozího souhlasu nepřípustné (UWG § 7 odst. 2). Servisy oslovovat **jednotlivě**, nejlépe **nejdřív telefonicky**, nebo dopisem poštou, případně e-mailem až po souhlasu. Žádné hromadné rozesílání.

---

## Další bezplatné kroky (návrh)
- Do nových stránek a do Google profilu dávat stejné údaje (název, adresa, telefon) znak po znaku stejně.
- Po schválení a zveřejnění nových stránek poslat sitemap.xml do Google Search Console (až bude ověřená).
- Fotky z práce s německým popiskem přidávat do Google profilu.
