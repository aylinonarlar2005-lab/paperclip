# Startaufgaben: Badplaner

## So benutzt du die Liste
1. Lege in Paperclip zuerst ein Projekt „Badplaner“ an.
2. Lege immer nur **eine** Aufgabe an: Titel und Beschreibung kopieren, Zuständigen wählen.
3. Trage als **Reviewer** den Reviewer/Tester ein und als **Approver** dich selbst („Me“). So prüft erst der Agent, dann du.
4. Leg die nächste Aufgabe erst an, wenn die vorige auf **done** steht.

Vor Aufgabe 1 ausfüllen: `00_firma_ziel.md`. Bei den Aufgaben 3 bis 8 steht dabei, welche Antworten aus `kontext_ablauf_onarlar.md` nötig sind.

---

## Aufgabe 1: Tech-Stack vorschlagen
- **Zuständig:** Lead-Entwickler
- **Reviewer:** keiner, nur du als Approver
- **Priorität:** high

**Beschreibung:**
Schlage einen einfachen, günstigen Tech-Stack für den Badplaner vor. Schreibe noch keinen Code. Erkläre in einfacher Sprache, was wofür da ist, was es pro Monat kostet und wo die Daten liegen (Hosting in der EU). Nenne eine Alternative und deine Empfehlung.

**Fertig, wenn:**
- Vorschlag, Alternative und Empfehlung stehen in der Aufgabe.
- Die monatlichen Kosten sind genannt, mit Quelle.
- Ich habe den Vorschlag freigegeben.

---

## Aufgabe 2: Grundgerüst der App
- **Zuständig:** Lead-Entwickler
- **Priorität:** high
- **Vorher klären:** [FRAGE: Wo soll der Code liegen? Zum Beispiel in einem neuen, privaten GitHub-Repository.]

**Beschreibung:**
Lege die App mit dem freigegebenen Tech-Stack an. Sie zeigt eine Startseite mit einer leeren Projektliste und dem Knopf „Neues Projekt“. Sie läuft nur lokal, nichts veröffentlichen. Richte Tests ein und schreibe eine kurze README.

**Fertig, wenn:**
- Die App startet mit den Schritten aus der README.
- Die Startseite ist am Handy gut lesbar.
- Mindestens ein Test läuft durch.

---

## Aufgabe 3: Neues Projekt mit Kundendaten und Raummaßen
- **Zuständig:** Lead-Entwickler
- **Priorität:** high
- **Vorher ausfüllen:** Schritt 1 und 2 im Ablauf-Dokument

**Beschreibung:**
Baue das Formular „Neues Projekt“: Kundendaten, Länge, Breite, Höhe, Fenster, Tür und Anschlüsse. Projekte werden gespeichert und lassen sich wieder öffnen und ändern. Nutze nur erfundene Beispieldaten.

**Fertig, wenn:**
- Ein Projekt lässt sich am Handy anlegen, speichern und ändern.
- Zahlen mit Komma funktionieren.
- Unmögliche oder fehlende Maße geben eine verständliche Meldung.
- Boden- und Wandfläche werden richtig berechnet und sind getestet.

---

## Aufgabe 4: Fotos hochladen
- **Zuständig:** Lead-Entwickler
- **Priorität:** medium
- **Vorher ausfüllen:** Schritt 3 im Ablauf-Dokument

**Beschreibung:**
Zu jedem Projekt kann man Fotos vom Ist-Zustand hochladen, ansehen und löschen, auch direkt mit der Handykamera. Die Fotos bleiben in unserer App und gehen an keinen KI-Dienst.

**Fertig, wenn:**
- Mehrere Fotos lassen sich am Handy hochladen, ansehen und löschen.
- Zu große oder falsche Dateien geben eine verständliche Meldung.
- Fotos sind nur im passenden Projekt sichtbar.

---

## Aufgabe 5: Layout-Vorschläge in der Draufsicht
- **Zuständig:** Lead-Entwickler
- **Priorität:** high
- **Vorher ausfüllen:** Schritt 4 im Ablauf-Dokument

**Beschreibung:**
Die App zeigt aus den Raummaßen 2–3 Layout-Vorschläge als Draufsicht. Die Aufgabe ist groß: Teile sie zuerst in kleinere Aufgaben und zeig mir die Aufteilung. Sinnvoller Anfang: den leeren Raum mit Tür, Fenster und Anschlüssen maßstabsgetreu zeichnen. Kein Vorher/Nachher-Bild in dieser Aufgabe.

**Fertig, wenn:**
- Ein rechteckiger Raum wird maßstabsgetreu gezeichnet.
- Es gibt 2–3 unterschiedliche Vorschläge, und einer lässt sich auswählen.
- Nichts überlappt, und Tür und Laufwege bleiben frei.
- Die Regeln aus dem Ablauf-Dokument sind eingehalten und getestet.

---

## Aufgabe 6: Materialliste und Positionen
- **Zuständig:** Lead-Entwickler
- **Priorität:** high
- **Vorher ausfüllen:** Schritt 5 im Ablauf-Dokument

**Beschreibung:**
Aus dem gewählten Layout entsteht automatisch eine Liste mit Material und Arbeitspositionen, jeweils mit Menge und Einheit. Man kann Zeilen ändern, löschen und ergänzen.

**Fertig, wenn:**
- Die Mengen passen zu Raummaßen und Layout, der Rechenweg ist erklärt.
- Eigene Änderungen gehen beim Speichern nicht verloren.
- Die Berechnungen sind getestet.

---

## Aufgabe 7: Preisliste und Summen
- **Zuständig:** Lead-Entwickler
- **Priorität:** high
- **Vorher ausfüllen:** Schritt 6 im Ablauf-Dokument

**Beschreibung:**
Der Betrieb pflegt eine eigene Preisliste. Die App übernimmt die Preise in die Positionen und rechnet Zwischensumme, Mehrwertsteuer und Endsumme aus. Nutze zum Testen erfundene Preise.

**Fertig, wenn:**
- Preise lassen sich anlegen und ändern.
- Fehlt ein Preis, zeigt die App das deutlich an und rechnet nicht still mit 0 €.
- Alle Summen sind getestet, auch das Runden auf Cent.

---

## Aufgabe 8: PDF-Angebot
- **Zuständig:** Lead-Entwickler
- **Priorität:** high
- **Vorher ausfüllen:** Schritt 7 im Ablauf-Dokument

**Beschreibung:**
Die App erstellt aus einem Projekt ein Angebot als PDF im Design des Betriebs: Logo, Kundendaten, Positionen, Summen und feste Texte. Die App verschickt nichts, man lädt das PDF nur herunter.

**Fertig, wenn:**
- Das PDF lässt sich am Handy öffnen und sieht gedruckt auf A4 gut aus.
- Die Summen im PDF und in der App sind gleich.
- Lange Angebote brechen sauber auf mehrere Seiten um.

---

## Aufgabe 9: Kompletter Probelauf
- **Zuständig:** Reviewer/Tester
- **Reviewer:** keiner, nur du als Approver
- **Priorität:** high

**Beschreibung:**
Spiele den ganzen Ablauf mit drei erfundenen Bädern durch: klein, normal und schwierig. Vom neuen Projekt bis zum PDF, in Handygröße. Behebe nichts selbst, sondern schreibe eine Fehlerliste nach Wichtigkeit.

**Fertig, wenn:**
- Alle drei Durchläufe sind beschrieben, mit PDF.
- Die Fehlerliste ist sortiert: muss behoben werden, wäre schön.
- Es gibt eine klare Empfehlung, ob ein echter Mitarbeiter die App ausprobieren kann.
