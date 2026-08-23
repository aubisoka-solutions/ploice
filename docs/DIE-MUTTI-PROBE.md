# Die Mutti-Probe

> **„Kann das die 55-jährige Mutti starten?"**
> — Stephan, 23.08.2026

Die Frage kam, als das Repo gerade öffentlich geworden war. Die Antwort war Nein, und
zwar so eindeutig, dass daraus eine Regel wurde.

---

## Die Regel

**Jeder Bildschirm, jeder Ablauf, jede Fehlermeldung muss diese Probe bestehen, bevor
sie als fertig gilt.** Nicht „ist technisch korrekt", nicht „steht in der Anleitung",
nicht „macht man doch so" — sondern: *schafft das jemand, der das Handy zum Telefonieren
und Fotografieren benutzt und sonst für nichts?*

Die Mutti ist dabei keine Karikatur. Sie ist klug, sie liest, sie hat einfach keine Lust
auf Technik — und sie hat null Toleranz für Erklärungen, die sie nicht angefordert hat.

## Wer sie ist

- Sie hat **kein** Interesse an Einstellungen. Sie will das Ergebnis.
- Sie liest **keine** Anleitung. Bei einer Anleitung legt sie das Handy weg.
- Sie hat **kein** Konto bei irgendetwas, was nicht Amazon oder ihre Bank ist.
- Sie weiß nicht, was ein API-Schlüssel ist, und sie muss es auch nie erfahren.
- Wenn etwas zweimal nicht klappt, ist die App schuld — und sie erzählt es weiter.
- Sie hat aber **Zeit und Zuneigung** für etwas, das sie zum Lächeln bringt.
  Genau darin liegt unsere Chance.

## Die sechs Prüffragen

Für jeden Screen, ehrlich zu beantworten — „eigentlich schon" gilt als Nein:

1. **Versteht sie in drei Sekunden, was sie hier tun soll?**
   Ohne den Text zu lesen. Allein an Bild, Knopf und Anordnung.
2. **Gibt es genau einen offensichtlichen nächsten Schritt?**
   Zwei gleich große Knöpfe sind eine Entscheidung. Entscheidungen sind Reibung.
3. **Kommt irgendwo ein Wort vor, das sie nicht kennt?**
   API, Token, Sync, Cache, Instanz, Konfiguration → raus. Auch „Plantographie" muss
   sich beim ersten Mal selbst erklären, sonst heißt es „Gustavs Tagebuch".
4. **Muss sie etwas eintippen, das sie sich nicht ausdenken kann?**
   Codes, Nummern, Adressen → vorschlagen, scannen oder ganz weglassen.
5. **Was passiert, wenn sie den falschen Knopf drückt?**
   Wenn die Antwort „dann ist es weg" lautet, ist der Screen nicht fertig.
6. **Wenn es schiefgeht — weiß sie danach, was sie tun soll?**
   „Fehler 500" ist keine Antwort. „Das Foto war zu dunkel, probier's am Fenster" ist eine.

## Was daraus schon folgt

| Entscheidung | Grund |
|---|---|
| **Gastmodus zuerst**, Anmeldung später | Ein Konto vor dem ersten Erfolgserlebnis verliert die Hälfte |
| **Keine API-Schlüssel beim Nutzer** | Deshalb stellen wir sie — und deshalb kostet es Abo |
| **Home braucht keine Nummer, keinen Zettel, kein QR** | Eine Person, keine Legitimation nötig |
| **Nummern werden vorgeschlagen, nicht erfunden** | Sie denkt sich keinen Code aus, sie tippt „1234" |
| **Beitreten per QR scannen**, Code-Tippen nur als Notweg | Abtippen ist die häufigste Abbruchstelle |
| **Text immer parallel zur Stimme** | Sie sitzt vielleicht im Wartezimmer |
| **Nichts wird hart gelöscht** | Prüffrage 5 |
| **Play Store statt Repo** | Das Repo besteht die Probe nicht und soll es auch nicht |

## Die Grenze der Regel

Die Probe gilt für **Ploice** und **Ploice Office** — alles, was ein Mensch benutzt.

Sie gilt **nicht** für das Repo, die Wissensbasis oder den Server. Das sind
Werkzeuge für Entwickler, und die dürfen anspruchsvoll sein. Der Fehler wäre, beides zu
verwechseln — entweder indem man die App verkompliziert oder indem man den Quelltext
verwässert, damit er „auch für Anfänger" ist.

## Der ehrliche Beleg

Um das Repo zum Laufen zu bringen, brauchte es am 23.08.2026 vier Stunden Arbeit von
jemandem, der keine Angst vor der Kommandozeile hat — inklusive einer Sackgasse (Flutter
läuft nicht auf exFAT) und 61 GB Aufräumarbeit, weil die Systemplatte zu 98 % voll war.

Das ist die Messlatte, gegen die jede „das ist doch einfach"-Behauptung antreten muss.
