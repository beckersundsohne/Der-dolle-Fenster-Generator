# Der-dolle-Fenster-Generator

Er macht aus Fenster-Lieferantenangeboten (PDF) unsere firmeneigenen Preisangebote:

- **Eigenes Firmenlogo** über das Lieferantenlogo legen
- **Alle Preise um X % erhöhen**: Einzelpreise, Gesamtpreise, Netto, MwSt. und Brutto.
  Menge × Einzelpreis, Summen und MwSt. werden dabei **centgenau nachgerechnet**.
- **Kunde eintragen**: Kundenadresse über die Adresse im Lieferantenangebot legen
- **Text ersetzen** (z. B. „Kommission …“) und **Bereiche abdecken** (Adresse und Bankdaten des Lieferanten)
- **Vorlagen je Lieferant**: Positionen von Logo, Kunde und Abdeckungen einmal einrichten, danach nur noch laden

Bilder, Zeichnungen und Beschreibungstexte aus dem Lieferantenangebot bleiben unverändert erhalten.

## Starten

`index.html` mit Doppelklick im Browser öffnen (Chrome, Edge oder Firefox). Es muss nichts installiert werden,
und es wird nichts ins Internet hochgeladen: Alles läuft lokal im Browser.
Der Ordner `vendor/` muss neben `index.html` liegen bleiben.

## So geht's

1. **PDF laden**: Lieferantenangebot ins Fenster ziehen.
2. **Aufschlag** in % eintragen. Grün markierte Beträge werden erhöht, grau gestrichelte bleiben
   (Mengen wie „2,00 Stk“ oder „21,00 %“ werden automatisch ausgelassen). Mit einem Klick auf einen
   Betrag im Vorschaubild schaltet man ihn an oder aus.
3. **Kundenadresse** eintragen.
4. **Logo wählen** (PNG oder JPG), dann auf **+ Logo** klicken und im Angebot ein Rechteck über das
   Lieferantenlogo ziehen. Genauso **+ Kunde** über der Adresse, **+ Abdecken** über Lieferantendaten.
   Mit „Auf alle Seiten kopieren“ kommt ein Feld auf jede Seite.
5. **Vorlage speichern** (z. B. unter dem Namen des Lieferanten). Beim nächsten Angebot desselben Lieferanten
   zuerst die Vorlage laden, dann das PDF.
6. **PDF erstellen & herunterladen**.

Das fertige PDF wird pro Seite als hochauflösendes Bild (ca. 216 dpi) gespeichert. So kann der Kunde die
ursprünglichen Einkaufspreise nicht durch Markieren oder Kopieren des Textes auslesen.

Logo, Vorlagen und Aufschlag merkt sich der Browser. Mit **Export** und **Import** lassen sie sich sichern
oder auf einen anderen PC übertragen.

## Hinweise

- Das Tool braucht PDFs mit echtem Text (das ist bei Angeboten aus Lieferantensoftware praktisch immer so).
  Eingescannte Angebote werden nicht erkannt.
- Bitte vor dem Versenden kurz die Vorschau prüfen, ob alle Beträge grün markiert sind.
- `beispiel/Beispiel-Lieferantenangebot.pdf` ist ein erfundenes Angebot zum Ausprobieren.

Verwendete Bibliotheken (in `vendor/`, offline): [PDF.js](https://mozilla.github.io/pdf.js/) (Apache 2.0),
[pdf-lib](https://pdf-lib.js.org/) (MIT).
