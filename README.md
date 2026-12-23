# Ersatzteilmanager

**Microsoft Power Apps · Canvas-App · Desktop**

Ein Deckel fehlt, die Box ist noch brauchbar. Gibt es einen passenden Ersatz und wo liegt er? Der Ersatzteilmanager zeigt Fotos, Lagerplätze und Stückzahlen auf einer Seite. So lässt sich vor einer Ersatzbeschaffung prüfen, ob das benötigte Teil bereits im Lager liegt.

![Ersatzteilkatalog mit Fotokarten und der Detailansicht eines Deckels](bilder/katalog.jpg)

## 1. Ersatzteil finden

Das Suchfeld akzeptiert **Artikelnummer, Ersatzteilname, Produktname oder Lagerplatz**. Bei einer ungenauen Anfrage hilft ein Begriff wie „Deckel“. Ist die Artikelnummer bekannt, lässt sich die Suche gezielter eingrenzen. Das × im Suchfeld hebt den Filter wieder auf.

![Dasselbe Suchfeld vor und nach Eingabe von Deckel](bilder/suche.jpg)

Die Karten zeigen Foto, Bezeichnung, Artikelnummer und Palette. Ein Klick auf eine Karte öffnet rechts die Details zum gewählten Teil. Dort lässt sich das grössere Foto mit dem gesuchten Teil vergleichen.

## 2. Lagerort und Bestand prüfen

<img src="bilder/bestand.jpg" width="340" alt="Lagerort mit Stiftsymbol, Stückzahl, Minus, Plus und Abbuchung mit EP">

| Bedienelement | Funktion |
| --- | --- |
| **Lagerort** | Zeigt die Palette an. Der Stift öffnet das Bearbeitungsformular. |
| **− / +** | Verringert oder erhöht die Stückzahl. |
| **1 Stk. mit EP abbuchen** | Für eine Entnahme von einem Stück unter Berücksichtigung des Einkaufspreises (EP). |
| **Erstellt am** | Zeigt Datum und Uhrzeit der Erfassung. |

Die Übersicht unterscheidet zwischen der Anzahl erfasster Ersatzteile, der Gesamtmenge an Einzelteilen und der Anzahl Paletten. Der **eingesparte Warenwert EP** wird separat in CHF ausgewiesen.

## 3. Neues Teil erfassen

Über **+ Teil erfassen** öffnet sich das Formular für einen neuen Eintrag.

![Erfassungsformular mit Teilinformationen, Menge, Einkaufspreis, Lagerplatz und Foto](bilder/erfassen.jpg)

1. Ersatzteilname, Artikelnummer und Artikeltext eintragen.
2. Die vorgeschlagene Menge von einem Stück direkt oder mit **− / +** anpassen und den Einkaufspreis ergänzen.
3. Unter **Lagerplatz** die Palette auswählen und ein Foto hinzufügen.
4. Mit **Teil speichern** abschliessen oder mit **Abbrechen** zur Übersicht zurückkehren.

## 4. Vorhandenes Teil bearbeiten

Wird ein Teil umgelagert, die Karte auswählen und auf den **Stift neben dem Lagerort** klicken. Im Formular die neue Palette wählen und mit **Teil speichern** bestätigen. Auch Name, Artikelnummer, Artikeltext und Foto lassen sich hier pflegen. Die Stückzahl wird direkt in der Detailansicht angepasst.

![Bearbeitungsformular mit vorhandenem Foto und Palettenauswahl](bilder/bearbeiten.jpg)

---

**Zur Dokumentation** · Die Bilder zeigen zugeschnittene, teils aus mehreren Scrollpositionen zusammengesetzte Originalaufnahmen. Beträge und interne Kennzahlen sind verpixelt. Für die Dokumentation wurden keine Buchungen oder Speicheraktionen ausgeführt. Das Repository enthält die Bedienungsanleitung ohne App-Export oder Datenzugang.
