# E-MTB Quick Setup

Projektbeschreibung für eine mobiloptimierte Web-App zum Speichern, Abrufen und Vergleichen von MTB- und E-MTB-Setups mit einer Einstellhilfe. Die Web-App enthält bereits den Fahrradpass und allgemeine Profilfelder. Die Tabelle beschreibt den geplanten Funktionsumfang.

## Funktionen für die erste Version

| Bereich | Anforderungen |
|---|---|
| Mein Setup | Startseite mit Bike-Auswahl und den zuletzt gespeicherten Werten für Gabel und Dämpfer. Gespeicherte Setups sind direkt abrufbar. SAG-Rechner und Einstellhilfe lassen sich bei Bedarf öffnen. |
| Setup-Verlauf | Mehrere benannte Setups pro Bike mit Datum und optionaler Notiz speichern. Ein Setup als Ausgangspunkt für einen Versuch kopieren. Änderungen an der Kopie lassen den vorherigen gespeicherten Stand unverändert. Zwei Stände nebeneinander vergleichen. |
| Fahrwerkseinstellungen | Für Gabel und Dämpfer getrennt die vorhandenen Einstellungen erfassen. Luftdruck in psi oder bar oder Stahlfederhärte mit Einheit, z. B. lb/in. Kompression (Druckstufe) als Klicks oder Hebelposition, bei getrennten Reglern als High- und Low-Speed-Druckstufe. Rebound (Zugstufe) mit Klicks und Bezugspunkt, etwa ab ganz geschlossen. SAG und optionale Volumenspacer beim selben Setup speichern. |
| Bike-Profile | Mehrere Bikes anlegen, bearbeiten und auswählen. Name frei eingeben und bei Bedarf Einsatzzweck, Hersteller, Modell und Baujahr ergänzen. Bei einem Hardtail entfällt der Dämpferbereich. |
| Fahrradpass | Pro Bike die Rahmennummer als Text und mehrere Fotos speichern, beispielsweise eine Gesamtansicht und ein lesbares Foto der Rahmennummer. Bilder am Smartphone aufnehmen oder aus der Galerie auswählen. Rahmennummer und Fotos über das Bike-Profil schnell aufrufen. |
| Fahrergewicht | Gewicht in kg mit eindeutiger Angabe, ob die Ausrüstung enthalten ist. |
| Reifen | Vorderrad und Hinterrad getrennt erfassen. Druck in bar, Reifengröße und Schlauch oder Tubeless speichern. Deutsches Dezimalkomma unterstützen. |
| Federgabel | Federweg in mm frei eingeben. Hersteller und Modell optional erfassen. Je nach Ausstattung Luftdruck, Zugstufe, Druckstufen und Volumenspacer dokumentieren. |
| Dämpfer | Hub und optionale Einbaulänge als getrennte Werte in mm erfassen. Luftdruck oder Stahlfederdaten sowie verfügbare Dämpfungseinstellungen dokumentieren. Bei Klickangaben den Bezugspunkt festhalten. |
| SAG | Zielwert in Prozent und gemessene Einfederung in mm je Bauteil erfassen. Zielwert in mm, Ist-Wert in Prozent und Abweichung anzeigen. 20–30 % als Schnellauswahl und freies Prozentfeld anbieten. |
| Cockpit | Tatsächliche Lenkerbreite in mm speichern. Links und rechts Bremshebel-Reichweite am Kontaktpunkt des Zeigefingers und Neigungswinkel gegenüber der Waagerechten erfassen. Optional den Abstand zwischen der Innenseite des Griffs und der Hebelschelle dokumentieren. Kurze Messhinweise im Formular anzeigen. |
| Testfahrten | Datum, Strecke, Untergrund, Reifen- und Fahrwerkseinstellungen, Änderung und Fahrgefühl pro Fahrt festhalten. Zwei Fahrten und ihre Einstellungen vergleichen. |
| Messhilfe | Kurz erklären, wie die eigenen Werte gemessen und eingetragen werden. Für modellbezogene Einstellwerte und Grenzwerte gilt die Betriebsanleitung der jeweiligen Komponente. |
| Sicherung und Gerätewechsel | Bike-Profile einschließlich Fahrradpass und Originalfotos, Setup-Verläufe und Testfahrten als Datei exportieren und auf einem anderen Gerät importieren. Ungültige Dateien verständlich melden und vorhandene Daten erhalten. |
| Bedienung und Speicherung | Mobil bedienbare Eingaben, sichtbare Einheiten und verständliche Validierung. Profile, Einstellungen und Testfahrten lokal im selben Browser wieder öffnen können. |

### Fahrradpass für den Diebstahlfall

Die Rahmennummer als Text kopieren und den Fahrradpass mit Rahmennummer und ausgewählten Fotos als PDF für Polizei oder Versicherung exportieren. Die App speichert die Angaben und Bilder lokal. Den PDF-Fahrradpass und die vollständige Datensicherung kann die fahrende Person außerhalb des Browsers ablegen.

### Testfahrt beobachten

Fragen für das Fahrwerk sind Nachschwingen, zunehmende Härte über mehrere Schläge und spürbare Durchschläge. Für das Cockpit sind die Erreichbarkeit beider Bremshebel, der Komfort der Handgelenke und das Lenkgefühl auf engen Passagen relevant. Die Antworten sind Angaben der fahrenden Person.

ShockWiz dient als Anregung für die Auswahl der Fahrwerkseinstellungen und Beobachtungen. Die App verwendet manuelle Angaben und statische SAG-Messungen. Sensor-Anbindung, ShockWiz-Datenimport und automatische Fahrwerksdiagnose liegen außerhalb des Funktionsumfangs.

## SAG-Rechenregeln

- Ziel-SAG in mm = Federweg beziehungsweise Dämpferhub × Ziel-SAG in % ÷ 100.
- Ist-SAG in % = gemessene Einfederung in mm ÷ Federweg beziehungsweise Dämpferhub × 100.
- Die Einbaulänge des Dämpfers und das Fahrergewicht werden im Profil geführt. Die SAG-Umrechnung verwendet nur den Federweg oder Hub und den jeweiligen SAG-Wert.
- Fehlende oder ungültige Werte verständlich behandeln. Bei Federweg beziehungsweise Hub von null keine Division ausführen. Messwerte oberhalb des jeweiligen Federwegs oder Hubs als ungültig kennzeichnen.

## Abnahmetests

| Fall | Soll-Ergebnis |
|---|---|
| T02 – Fahrergewicht | Frei gewählte positive Werte in kg speichern und nach dem Öffnen des Profils wiederfinden. Leere oder negative Werte verständlich behandeln. |
| T03 – Reifendruck | Unterschiedliche frei gewählte Werte für Vorder- und Hinterrad einschließlich Dezimalwerten erfassen. Beim Ändern eines Werts bleibt der andere erhalten. |
| T04 – Fahrwerksdaten | Gabel-Federweg frei eingeben. Bei einem Bike mit Dämpfer dessen Hub und Einbaulänge als getrennte Werte erfassen. Das Profil funktioniert auch ohne Hersteller- und Modellangabe sowie bei Bikes ohne Dämpfer. |
| T05 – SAG-Berechnung | Mit mehreren frei gewählten Federwegen, Dämpferhüben und Zielwerten die Umrechnung von Prozent in mm und zurück prüfen. Rechenbeispiele: 20 % von 120 mm ergeben 24 mm, 30 % von 55 mm ergeben 16,5 mm. Fehlende Werte und einen Hub oder Federweg von null abfangen. |
| Zweites Bike und Hardtail | Freie Komponentendaten funktionieren ohne Herstellerangabe. Das Hardtail-Profil funktioniert ohne Dämpfer. |
| Reifen und Cockpit | Die Änderungen bleiben dem richtigen Rad beziehungsweise der richtigen Seite zugeordnet. |
| Mobile Bedienung und Persistenz | Zwei Profile lassen sich auf dem Smartphone erfassen, wechseln und nach Neuladen wieder öffnen. Eine geänderte Einstellung lässt sich mit der vorherigen Testfahrt vergleichen. |
| Abruf und Setup-Verlauf | „Tour – bewährt“ ist direkt abrufbar. Eine Kopie „Trail – Test“ mit geänderter Zugstufe lässt den gespeicherten Tour-Stand unverändert. |
| Fahrradpass | Rahmennummer samt führenden Nullen und mehrere Fotos speichern, nach dem Neuladen öffnen und als PDF mit lesbarer Rahmennummer exportieren. |
| Export und Import | Eine Sicherung auf einem anderen Gerät öffnen und alle Profile einschließlich Rahmennummer und Fotos, Setups und Testfahrten wiederfinden. Eine ungültige Datei lässt vorhandene Daten unverändert. |
