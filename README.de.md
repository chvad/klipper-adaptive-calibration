# Kalibrierungsverfahren vor einem 3D-Druck

> 🇬🇧 [English Version (README.md)](README.md)

Dieses Verfahren wurde für die Klipper-Umgebung entwickelt, ist aber prinzipiell auf viele andere 3D-Druck-Systeme erweiterbar.

## Vorteile auf einen Blick
- **Praktisch 100 % Bauteil-Druckbetthaftung** (sofern sich der 3D-Drucker in einem normalen technischen Zustand befindet)
- **Deutliche Zeit- und Filamentersparnis** durch weniger Druckabbrüche
- **Kein gewaltsames Abkratzen von Filament** – da die erste Schicht exakt justiert ist, lässt sich das Druckteil bzw. die Probelinie sauber entfernen, ohne das Druckbett (z. B. PEI oder Glas) zu beschädigen
- **Schutz des Druckbetts vor Düsenkratzern** durch einen zu tief eingestellten Nullpunkt
- **Keine mechanischen Umbauten nötig** – reine Klipper-Konfiguration und Makros

## Technische Voraussetzungen & Sicherheitshinweise
- **Klipper-Basis:** Eingerichtete `PAUSE`- und `RESUME`-Makros in der `printer.cfg`
- **Bedienoberfläche:** Zugängliche Z-Adjust-Makros in der jeweiligen Weboberfläche (z. B. Mainsail oder Fluidd)
- **Temperaturen:** Vorkonfigurierte und erreichte Bett- und Düsentemperaturen für das jeweilige Materialprofil vor der finalen Kalibrierung
- **Sicherheitshinweis:** Da die Probelinie bei aufgeheiztem Druckbett und heißer Düse erzeugt wird, sollte die Haftung vorsichtig geprüft werden. Zum Entfernen von Filamentresten möglichst eine Pinzette oder geeignete Schutzausrüstung nutzen und Bauteile bei Bedarf kurz abkühlen lassen.

## Konventionelle Vorbereitung vs. optimierter Ablauf
Die klassische Vorbereitung eines 3D-Drucks läuft meist starr und nicht adaptiv ab:
1. Das gesamte Druckbett wird unabhängig von der Bauteilgröße gescannt.
2. Eine standardmäßige Purge-Linie wird gezogen.
3. Der Druck startet direkt ohne Zwischenprüfung.

| Problemfeld | Auswirkung (konventionelle Methode) | Verbesserung (optimierter Ablauf) |
| :--- | :--- | :--- |
| **Messaufwand** | Unnötige Zeit für Messpunkte außerhalb der eigentlichen Bauteilfläche. | Adaptives Bed Mesh misst nur den Bauteilbereich zuzüglich eines kleinen Sicherheitsrandes (+5 mm). |
| **Fehlererkennung** | Haftungs- und Flussprobleme der ersten Schicht fallen oft zu spät auf (erst nach mehreren Schichten). | Frühe Prüfung anhand der Probelinie ermöglicht eine sofortige Korrektur. |
| **Ausschuss & Beschädigung** | Druckabbrüche, abgelöste Teile oder Düsenkratzer auf dem Druckbett führen zu Verschleiß, Zeit- und Filamentverlusten. | Live-Feinjustierung schützt die Druckoberfläche und sorgt für zuverlässige Haftung. |

## Schritt-für-Schritt-Ablauf
1. **Adaptives Bed Mesh erzeugen**  
   Der Druckbereich wird mit einem Raster (beispielsweise 1 × 1 cm, oder angepasst an die jeweiligen Druckbedingungen) gescannt – erweitert um ein +5 mm großes Rechteck rund um den Bauteilschatten. Die ermittelten Kalibrierungswerte werden genau für diesen Druck gespeichert.  
   ![Abbildung 1 – Adaptiver Kalibrierungs-Scan](assets/de/abb1-adaptive-scan.png)

2. **Test- bzw. Purge-Linie extrudieren**  
   Nach der Kalibrierung wird die Düse aufgeheizt und eine Purge-Linie außerhalb des Druckbereichs erzeugt, um den Filamentfluss zu prüfen.  
   ![Abbildung 2 – Aufheizen und Extrudieren der Purge-Linie](assets/de/abb2-purge-heat.png)

3. **Druckkopf parken & Druckpause einleiten**  
   Der Druckkopf wird geparkt (in meinem Fall auf der Position `X2 Y2 Z20`, um ihn per Hand leichter reinigen zu können) und eine Druckpause eingeleitet. Während dieser Pause wird die Purge-Linie entfernt.

4. **Z-Adjust-Test starten**  
   Über das Makro **„Z-Adjust Test“** wird der Drucker angewiesen, eine Probelinie genau im Druckbereich (+5 mm auf jeder Seite) zu erzeugen.  
   ![Abbildung 3 – Z Adjust Card mit Z ADJUST TEST](assets/de/abb3-z-adjust-test.png)

5. **Haftung & Höhe der ersten Schicht prüfen**  
   Der Bediener kontrolliert die Haftung zwischen Filament und Druckbett durch vorsichtiges Antasten. Vor dem Start des eigentlichen Drucks muss die Probelinie vom Druckbett entfernt werden.

6. **Wert übernehmen (falls passend)**  
   Entspricht das Ergebnis den Anforderungen, wird das Makro **„Z adjust accept“** aktiviert. Der aktuelle Wert wird für den laufenden Druck gespeichert.  
   ![Abbildung 4 – Z Adjust Card mit Z ADJUST ACCEPT](assets/de/abb4-z-adjust-accept.png)

7. **Z-Offset feinjustieren (falls Korrektur nötig)**  
   - **„Z adjust down“** (Düse näher ans Druckbett): Wenn die Probelinie kaum haftet, sich leicht löst oder zu rund aufliegt.  
     ![Abbildung 5 – Z Adjust Card mit Z ADJUST DOWN](assets/de/abb5-z-adjust-down.png)
   - **„Z adjust up“** (Düse weiter weg vom Druckbett): Wenn die Probelinie zu flach gequetscht ist, transparent wirkt oder sich schwer lösen lässt.  
     ![Abbildung 6 – Z Adjust Card mit Z ADJUST UP](assets/de/abb6-z-adjust-up.png)
   - Über das Dropdown-Menü lassen sich Schritte von **0,05 bis 0,20 mm** wählen.  
   **Hinweis zu „Z ADJUST SKIP“:** Wenn du dir sicher bist, dass dein Drucker bereits gut kalibriert ist und du das Kalibrierungsverfahren für diesen Druck überspringen möchtest, drücke einfach die Taste **„Z ADJUST SKIP“**.

8. **Druck fortsetzen**  
   Nach dem Bestätigen der Eingabe (z. B. mit der „Enter“-Taste auf der Tastatur oder dem entsprechenden Bestätigen-Button in der Weboberfläche) startet die Probelinie automatisch erneut. Passt das Ergebnis, geht es zurück zu Punkt 6, andernfalls zu Punkt 7. Erfahrungswerte aus der Praxis zeigen, dass meist zwei bis drei Durchgänge ausreichen.

## Danksagung
Ein herzliches Dankeschön gilt **Alphabet** und **Microsoft** für die Unterstützung bei der Entwicklung, Strukturierung und Ausarbeitung dieses Artikels mithilfe ihrer KI-Assistenten **Gemini** und **Copilot**.

## Hinweis zu Rechten & Nutzung
Das Urheberrecht verbleibt beim Autor. Weitergabe, Anpassung und Nutzung sind unter Namensnennung des Urhebers ausdrücklich erlaubt:
- Die Dokumentation steht unter der Lizenz **Creative Commons Attribution 4.0 International (CC BY 4.0)** (`LICENSE-DOCS.md`).
- Beigefügte Klipper-Makros und Konfigurationsskripte stehen unter der **MIT-Lizenz** (`LICENSE`).
