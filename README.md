# 🌿 Ploice

**Fotografier deine Zimmerpflanze. Sie erzählt dir selbst, was sie braucht.**

Eine App, in der Zimmerpflanzen mit eigener Stimme und eigener Persönlichkeit sprechen.
Der Bogenhanf ist wortkarg und unbeeindruckt, der Farn eine Diva, der Gummibaum erzählt
großspurig von seiner Verwandtschaft in Nepal. Nebenbei lernst du, wo die Pflanze stehen
will und wie viel Wasser sie braucht — weil sie es dir selbst sagt, statt es in eine
Tabelle zu schreiben.

> *English: A hobby app where your houseplants talk back — each species with its own
> voice and personality, grounded in curated botanical facts and the plant's own care
> history. German-language project. See the disclaimer below before you expect anything
> to work.*

---

## ⚠️ Bitte zuerst lesen

Drei Dinge, die du wissen musst, bevor du hier etwas herunterlädst:

**1. Das hier ist ein Spaßprojekt und es ist nicht getestet.**
Es gibt keine Testabdeckung, keinen Produktivbetrieb, keine Erfahrungswerte. Große Teile
sind Gerüst und noch nicht ausgeführt (siehe *Stand* weiter unten). Nichts davon ist für
den ernsthaften Einsatz gedacht.

**2. Das ist mit Claude vibegecodet.**
Der Quelltext, die Konzepte und ein Großteil der Texte sind im Dialog mit Claude
(Anthropic) entstanden — schnell, verspielt, ohne Code-Review durch Dritte. Wer das für
bare Münze nimmt, ohne selbst hinzuschauen, ist selbst schuld.

**3. Wir übernehmen keinerlei Haftung und keinerlei Garantie.**
Die Software wird „wie besehen“ bereitgestellt, ohne Gewährleistung jeder Art. Kein
Anspruch auf Funktion, Verfügbarkeit, Richtigkeit oder Eignung für irgendeinen Zweck.
Für Schäden aus der Nutzung wird nicht gehaftet. Der rechtlich maßgebliche Wortlaut steht
in Abschnitt 7 und 8 der [Apache-Lizenz 2.0](LICENSE). Zwingendes Recht — insbesondere
Haftung für Vorsatz und grobe Fahrlässigkeit, Personenschäden und Produkthaftung —
bleibt davon unberührt, das können wir gar nicht ausschließen und wollen es auch nicht.

### Und ein Hinweis, der wichtiger ist als die drei oben

**Das ist Unterhaltung und Bildung — keine Pflege-, Gesundheits- oder Tierarztberatung.**
Pflanzen haben kein Bewusstsein und keine Stimme; was du hörst, ist eine erfundene Figur.

Die App nennt bei giftigen Arten, dass sie giftig sind. Sie ersetzt **nicht** den
Giftnotruf. Bei Verdacht auf eine Vergiftung von Mensch oder Tier: sofort **112** oder
das zuständige Giftinformationszentrum anrufen — nicht die App fragen, nicht googeln.

---

## Was daran interessant ist

Die eigentliche Idee steckt nicht in der Spracherkennung, sondern in **zwei streng
getrennten Wissensschichten**:

| | |
|---|---|
| **Artwissen** (`F1..Fn`) | Was ein *Ficus elastica* **ist**. Kuratiert, jedes Feld mit Quellenbeleg (Kew, Missouri Botanical Garden, ASPCA). Für alle Nutzer gleich. |
| **Plantographie** (`P1..Pn`) | Was mit **diesem** Exemplar passiert ist. Herkunft, Topfgröße, Gießereignisse, wer sich kümmert. Wächst mit der Zeit. |

Das Sprachmodell darf **ausschließlich** aus diesen beiden Listen sprechen. Der Server
prüft jede Antwort dagegen, bevor sie ausgesprochen wird: jede genannte Zahl muss belegt
sein, jeder Link aus der Quellenliste der Art stammen. Ein Prompt ist eine Bitte — der
Zaun steht im Code.

**Der Humor kommt aus der Akte, nicht aus dem Modell.** Fakten nachschlagen kann jedes
Sprachmodell. Keines weiß, dass Mandy am Samstag gegossen hat, während du behauptest, du
wärst Freitag dran gewesen. Genau dieser Widerspruch ist die Pointe — und er ist eine
reine Rechnung, kein Modellzauber.

Und die beste Einzelidee des ganzen Projekts ist banal: *„Steck mal den Finger zwei
Zentimeter in meine Erde. Trocken oder feucht?"* Das ersetzt einen
Feuchtigkeitssensor durch einen Menschen, bringt dich dazu, die Pflanze anzufassen — und
liefert nach fünf Proben bessere Daten als jede Gießtabelle im Netz.

---

## Aufbau

```
app/        Flutter-App (Dart) — Android und iOS aus einer Quelle
backend/    FastAPI (Python) — Guardrails, Schlüsselverwaltung, Zwischenspeicher
design/     Design-Canvas: alle Screens als bearbeitbare .dc.html-Artboards
            → design/ploice-app.html im Browser öffnen: alle Screens auf einer
              Fläche, die Kernstrecke ist anklickbar (Fingerprobe ausprobieren)
wissen/     Die Wissensbasis — das eigentliche Kapital dieses Projekts
  species/    Steckbriefe je Art, jedes Feld mit Quelle
  schema/     Datenmodelle für Artwissen und Plantographie
  personas.yaml   8 Persönlichkeits-Archetypen samt Stimmprofil
  fragen.yaml     Der Fragen-Motor: was die Pflanze wann von sich aus fragt
  ton.yaml        Die Mischungsregel für Witz, Wissen und Begebenheit
docs/       Entscheidungsvorlagen und Konzepte
```

Warum ein Server dazwischen: API-Schlüssel gehören niemals in eine App, die man
auseinandernehmen kann. Und die Guardrails müssen serverseitig erzwungen werden, sonst
sind es keine.

---

## Stand — ehrlich

| Teil | Stand |
|---|---|
| Design (alle Screens, Kernstrecke klickbar) | ✅ fertig |
| Wissensschema, Persönlichkeiten, Fragen-Motor, Ton-Regel | ✅ ausgearbeitet |
| Steckbriefe | ⚠️ **3 von 60** — Gummibaum, Bogenhanf, Schwertfarn, alle im Status `entwurf` |
| Flutter-Projekt | ⚠️ **Gerüst** — baut zu einer APK, ist aber noch die Standard-Zählapp |
| Backend | ❌ **leer** — Ordner existiert, Code nicht |
| Erkennung, Stimme, Gespräch | ❌ noch nicht angebunden |

Mit anderen Worten: **es läuft noch nichts.** Das Konzept ist weiter als der Code, und
das steht hier, damit sich niemand wundert.

---

## Selbst bauen

> **Dieses Repo ist für Entwickler, nicht für Nutzer.**
> Wer die App einfach *benutzen* will, wartet auf den Play Store. Dort gibt es sie
> fertig eingerichtet: installieren, Kamera erlauben, Pflanze fotografieren. Hier
> unten dagegen wartet eine halbe Stunde Werkzeugketten-Einrichtung, drei
> Anbieterkonten mit Kreditkarte — und am Ende eine App, die noch nichts kann.
> Das ist kein Versehen, das ist der Unterschied zwischen Quelltext und Produkt.

Du brauchst Flutter (stabil), ein JDK 17 und das Android SDK. Dazu drei
API-Schlüssel — jeder Anbieter hat Selbstbedienungs-Anmeldung, aber alle drei wollen
irgendwann eine Karte sehen:

| Wofür | Anbieter |
|---|---|
| Gespräch | Anthropic (Claude) |
| Arterkennung | Kindwise / plant.id |
| Stimme | Cartesia |

```bash
git clone https://github.com/aubisoka-solutions/ploice.git
cd ploice
cp .env.example .env      # und die drei Schlüssel eintragen
cd app && flutter pub get && flutter run
```

**Trag deine Schlüssel niemals in eine Datei ein, die im Repo landet.** `.env` steht in
`.gitignore`, und das soll auch so bleiben.

---

## Mitmachen

Gern — besonders bei den **Steckbriefen**. Jedes Feld braucht einen Beleg (Kew, POWO,
Missouri Botanical Garden, RHS, botanische Gärten, Fachliteratur). Angaben ohne Quelle
nehmen wir nicht, auch wenn sie stimmen: Was nicht belegt ist, darf die Pflanze nicht
sagen — das ist die ganze Idee.

Wikipedia dürfen wir lesen, aber nicht abschreiben: CC BY-SA würde die ganze Datenbank
anstecken. Formuliere selbst und verlinke.

---

## Lizenz und Herkunft

Code und Inhalte stehen unter der [Apache-Lizenz 2.0](LICENSE).

Die botanischen Angaben sind eigene Formulierungen auf Grundlage öffentlicher Quellen;
die jeweiligen Belege stehen in jeder Steckbrief-Datei unter `quellen`. Die
Namen der genannten Institutionen und Marken gehören ihren Inhabern.

Ein Projekt der **Aubisoka UG (haftungsbeschränkt) und Co. KG**, Oschatzer Str. 46,
01127 Dresden, vertreten durch Stephan Förster.
