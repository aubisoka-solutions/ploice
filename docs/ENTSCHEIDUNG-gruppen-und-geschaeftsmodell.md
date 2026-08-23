# Ploice — Gruppen, Legitimation und Geschäftsmodell

> Entscheidungsvorlage, Stand 23.08.2026. Grundlage: Stephans Vorgaben vom 23.08.
> („zweiteilen“ · „Name + Nummer als Legitimation“ · „zero-admin“ · „Open Source“
> · „Home ist eine reine EGO-App zum selbst rummachen“ · „ansonsten musst du halt
> Home als Office laufen lassen und die Mitarbeiter sind die Family Member“).

---

## 1 · Eine Mechanik, zwei Vokabulare

Stephans eigener Nachsatz ist der Schlüssel: Home **ist** Office, nur mit anderen Worten.
Deshalb gibt es genau **ein** Datenmodell — die **Gruppe** — und zwei Anzeigenamen:

| | Ploice (Home) | Ploice Office |
|---|---|---|
| Gruppe heißt | Haushalt | Büro |
| Mitglieder heißen | Familie / Mitbewohner | Kollegen |
| Typische Größe | 1 (der Normalfall) | 3–20 |
| Legitimation nötig | **nein** — ein Mensch, kein Zettel | **ja** — Name + Nummer |
| QR erzeugen | **nein** | **ja** |
| Pflanzen erfassen & reden | ja | ja |
| Preis | Freemium | Bezahlt |

**Technisch:** eine Codebasis, zwei Flutter-*Flavors* (`--flavor home` / `--flavor office`).
Kein zweites Projekt, kein doppelter Code. Die Home-Variante blendet Gruppe, QR und
Mitgliederliste einfach aus — sie sind da, aber unsichtbar.

**Im Store:** trotzdem zwei Einträge, wenn gewünscht. Das ist eine Positionierungsfrage
(Firmen suchen anders als Privatleute), keine technische. Sie lässt sich später
entscheiden, ohne eine Zeile Code zu ändern.

**Warum nicht zwei getrennte Apps:** wer privat anfängt und später mit Partnerin oder
Büro teilt, müsste sonst umziehen — und dabei seine Plantographie verlieren. Der Wechsel
von Home zu Office ist stattdessen **ein Schalter**: „Willst du jemanden dazuholen?“
Und genau dieser Schalter ist der Verkaufsmoment.

---

## 2 · Legitimation: der Zettel

Stephans Modell: initial Kollegen anlegen mit **Name + Nummer**, ausdruckbar, beides frei
erfunden — Datenschutz bleibt beim Nutzer.

### Die Lücke, die noch fehlt

Name + Nummer allein sagen der App nicht, **welches Büro** gemeint ist. Es braucht eine
dritte Angabe: die Gruppenkennung.

**Lösung, die nichts Neues erfindet:** der bereits geplante QR-Code *ist* die
Gruppenkennung. Der Zettel trägt damit drei Dinge:

```
┌─────────────────────────────┐
│   ▓▓▒░▓▒░▓   ← QR: welches  │
│   ░▓▒▓░▒▓▓      Büro        │
│   ▓░▒▓▓░▒░                  │
│                             │
│   Name:    Blumenfee        │
│   Nummer:  7K4-92B          │
└─────────────────────────────┘
```

QR scannen → App weiß, welches Büro. Name + Nummer eingeben → App weiß, wer du bist.
Ohne Kamera geht es auch: unter dem QR steht der Gruppencode zum Abtippen.

### Zwei Feinheiten, die viel Ärger sparen

**Die Nummer wird vorgeschlagen, nicht erfunden.** Frei gewählte Nummern sind „1234“.
Die App schlägt einen Zufallscode vor (Zeichen ohne Verwechslungsgefahr — kein O/0,
kein I/1) und man *darf* ihn überschreiben. Der bequeme Weg ist damit auch der sichere.

**Der Name darf ein Fantasiename sein — und das ist ausdrücklich gut so.** Wir erheben
keine echten Namen, keine E-Mail, kein Konto. Das reduziert die Datenschutzlast massiv.

⚠️ Aber ehrlich bleiben: ein Pseudonym plus Nutzungsverhalten ist **pseudonym, nicht
anonym**. Im Büro weiß jeder, wer „Blumenfee“ ist. Es bleibt personenbezogen im Sinne
der DSGVO — nur eben mit dem kleinstmöglichen Datensatz. Das ist ein starkes Argument,
aber kein Freifahrtschein: Auskunft und Löschung müssen trotzdem funktionieren.

---

## 3 · Zero-Admin — und seine Falle

Stephans Vorgabe: **gleiches Recht für alle, kein Admin.** Jeder darf alles ändern,
auch Kollegen und deren Daten.

Die Falle: wer alles ändern darf, darf auch alle **rauswerfen**. Bei fünf Leuten im
Büro egal. Bei zwanzig reicht ein Genervter oder ein Fehltipper, und die Gruppe ist leer.

**Lösung ohne Admin — zwei Regeln statt einer Hierarchie:**

1. **Nichts wird hart gelöscht.** Entfernen heißt stilllegen; 30 Tage lang kann jeder
   es zurückholen. Die Plantographie bleibt in jedem Fall erhalten.
2. **Jede Änderung steht namentlich in der Akte.** „Blumenfee hat Tobias entfernt,
   Dienstag 14:02.“

Damit braucht es keinen Chef, weil Unfug **sichtbar und umkehrbar** ist. Das ist keine
Einschränkung von Zero-Admin, sondern das, was es überhaupt tragfähig macht — dieselbe
Logik wie beim Gieß-Widerspruch: nichts verhindern, alles nachvollziehbar machen.

---

## 4 · Das Geschäftsmodell — Antwort auf „ODER?????“

Stephans Frage: App ist Open Source, kostenlos herunterladbar, und was Geld kostet, sind
die API-Schlüssel für KI und Pflanzendatenbank — richtig?

### Technisch ja. Wirtschaftlich ist es ein anderes Produkt.

„Bring deinen eigenen Schlüssel mit“ (BYOK) spart nicht Kosten, sondern **filtert das
Publikum**. Drei Gründe, der dritte ist der harte:

1. **Wer legt sich für eine Pflanzen-App ein Anthropic-Konto mit Kreditkarte an?**
   Entwickler. Nicht Mandy aus dem Büro, nicht deine Mutter. Wir verlören ~98 % der
   Nutzer an einem Einrichtungsschritt, den sie nicht verstehen wollen.
2. **Eine App, die ohne Schlüssel nichts tut, sammelt Ein-Stern-Bewertungen.** „Geht
   nicht“ ist die häufigste Rezension solcher Apps — und Bewertungen sind im Store die
   halbe Miete.
3. **Es sind nicht ein Schlüssel, sondern drei — bei drei Anbietern, mit drei
   Zahlungswegen.** Anthropic (Gespräch), Kindwise (Erkennung), Cartesia (Stimme).
   Alle drei haben zwar Selbstbedienungs-Anmeldung (Kindwise gibt 100 Gutschriften
   gratis, Cartesia 20.000), aber danach will jeder eine Karte sehen. Drei Konten
   anlegen, bevor die erste Pflanze spricht — das überlebt kein Onboarding.

### Was stattdessen geht — und beides bedient

| Weg | Für wen | Kostet uns | Bringt uns |
|---|---|---|---|
| **Selbst bauen** aus dem offenen Repo, eigene Schlüssel eintragen | Technik-Fraktion, Bastler, Datenschutz-Puristen | **nichts** | Glaubwürdigkeit, Fehlerberichte, Beiträge |
| **Aus dem Store**, unsere Schlüssel, alles eingerichtet | alle anderen | ~0,16–0,20 € je Gespräch | das Geschäft |

Genau dieses Muster fahren Bitwarden, Immich, Home Assistant: offener Code plus
gehosteter Bequemlichkeit. Es schließt sich nicht aus — es ist dasselbe Produkt in zwei
Aggregatzuständen.

### Der entscheidende Zug: was NICHT offen ist

Wenn der Code offen ist, kann jeder die App klonen. Dagegen hilft nicht Geheimhaltung
des Codes, sondern:

| Bestandteil | Lizenz | Warum |
|---|---|---|
| App- und Server-Code | **Apache-2.0**, öffentlich | schafft Vertrauen, kostet nichts |
| **Die 60 kuratierten Steckbriefe** mit Belegen | **nicht offen** | die eigentliche Arbeit — ein Klon hat sie nicht |
| **Persönlichkeiten, Fragen-Motor, Ton-Regel** | **nicht offen** | das kreative Kapital; der Grund, warum es sich lebendig anfühlt |
| Marke „Ploice“ | Aubisoka | der Name im Store |

Die Datenbank ist das Kapital, nicht der Quelltext. Ein Nachbauer bekommt eine leere
Hülle — und muss die Kuratierung selbst leisten, was Monate kostet.

*(Anschluss an bestehende Praxis: bei okidok und beim DJ-Co-Host wurde Apache-2.0
gewählt, das Repo aber privat gehalten. Hier wäre es zum ersten Mal wirklich offen —
das ist eine bewusste Abweichung und gehört ausdrücklich entschieden.)*

### Und die Umkehrung, die ich vorschlage

Bisher geplant war: Home = Freemium-Abo, Office = später.
**Besser herum:**

> **Home ist die Reichweite. Office ist das Geschäft.**

Rechnung für ein Büro mit 15 Pflanzen und 3 Gesprächen am Tag:
`3 × 0,18 € × 30 Tage ≈ 16 € im Monat` an reinen Betriebskosten.

Das kann man einem Privatnutzer nicht abnehmen — der springt bei 3,99 € schon. Eine
Firma zahlt **9,99 € im Monat fürs Büro**, ohne zu blinzeln, und rechnet es als
Betriebsausgabe ab. Dieselbe Technik, dreifacher Preis, weniger Widerstand.

Damit wird Home fast geschenkt (3 Pflanzen frei, danach 3,99 €) — es dient dazu, dass
Leute Ploice überhaupt kennenlernen. Verdient wird im Büro.

---

## 5 · Was daraus zu bauen ist

| # | Was | Neu? |
|---|---|---|
| 16 | Gruppe anlegen (Büro benennen) | neu |
| 17 | Mitglieder anlegen — Name + vorgeschlagene Nummer | neu |
| 18 | Zettel-Vorschau + Drucken (QR + Name + Nummer) | neu |
| 19 | Beitreten (QR scannen oder Code tippen → Name + Nummer) | neu |
| 20 | Gruppen-Akte: wer hat was geändert | erweitert Screen 15 |
| — | Screen 15 (Teilen) geht darin auf | ändern |

**Offen für Stephan:** ob das Repo wirklich öffentlich wird (Abweichung von der bisherigen
Praxis) und ob die Preisumkehr Home/Office so passt.
