# Projektdokumentation des Ping-Pong-Einführungsprojekts
## 1. Einleitung
Das Ping-Pong-Spiel ist ein 2D-Computerspiel, das in der Programmiersprache Python entwickelt wurde. Ziel des Projekts war es, ein einfaches, aber unterhaltsames Videospiel zu erstellen, das die grundlegenden Mechanismen des Ping-Pong-Sports simuliert. Das Spiel ermöglicht es zwei Spielern, gegeneinander anzutreten, indem sie ihre Schläger steuern, um einen Ball hin und her zu schlagen und Punkte zu erzielen. Als Kerntechnologie wurde die Pygame-Bibliothek verwendet, die speziell für die Entwicklung von 2D-Spielen in Python ausgelegt ist.
## 2. Vorbereitung
### Technologie
Für die Entwicklung des Ping-Pong-Spiels kamen verschiedene Technologien und Werkzeuge zum Einsatz: Python 3
Die Programmiersprache, in der das gesamte Spiel entwickelt wurde, bekannt für ihre Einfachheit und Lesbarkeit.
**Pygame**
Eine leistungsstarke Bibliothek, die Funktionen für Grafikdarstellung, Soundeffekte und Benutzereingaben bereitstellt, und so die Entwicklung von 2D-Spielen erleichtert.
### Code-Editor 
Der Quellcode wurde in einem gängigen Code-Editor wie Visual Studio Code geschrieben, der durch seine Benutzerfreundlichkeit und Erweiterbarkeit überzeugt.
### Betriebssysteme
Das Spiel wurde so konzipiert, dass es plattformunabhängig auf verschiedenen Betriebssystemen wie Windows, macOS und Linux ausgeführt werden kann.
###  3. Spielkonzept
### Ziel
Das primäre Ziel des Spiels ist es, mehr Punkte als der Gegner zu erzielen, indem der Ball am gegnerischen Schläger vorbei gespielt wird. Ein Spieler gewinnt das Spiel, indem er als Erster eine vorher festgelegte Punktzahl erreicht.
Aufschlag: Das Spiel beginnt mit einem Aufschlag, bei dem der Ball von einem der Spieler ins Spiel gebracht wird. Der Ball wird in geraden Linien über das Spielfeld bewegt und ändert seine Richtung, wenn er mit den Spielfeldgrenzen oder den Schlägern kollidiert.
#### Steuerung
Jeder Spieler steuert seinen Schläger mit den Tasten der Tastatur. Der Schläger kann nach oben und unten bewegt werden, um den Ball zu treffen und zurückzuschlagen.
#### Punktesystem
Punkte werden erzielt, wenn der Ball die Spielfeldseite des Gegners berührt. Nach jedem Punktgewinn wechselt der Aufschlag zum anderen Spieler. Das Spiel endet, wenn ein Spieler die festgelegte Punktzahl erreicht und einen Vorsprung von mindestens zwei Punkten hat.
####  Spielende
Der Spieler, der die Punktzahl erreicht, wird als Sieger erklärt, und das Spiel kann entweder neu gestartet oder beendet werden.

## 4. Architektur
Die Architektur des Spiels umfasst mehrere Hauptkomponenten, die zusammenarbeiten, um das Spiel zu realisieren:
Spiel-EngineDie zentrale Komponente, die den Spielablauf steuert, die Spiellogik aktualisiert, die Ballbewegung verfolgt, Kollisionen überprüft und die Punkte aktualisiert.
#### Spielfeld
Die visuelle Darstellung des Spielfelds, das die Schläger, den Ball und den Punktestand anzeigt. Das Spielfeld dient auch als Begrenzung für die Ballbewegung.
#### Spieler 1 und Spieler 2
Diese Komponenten repräsentieren die beiden Schläger, die von den Spielern gesteuert werden. Die Spieler bewegen ihre Schläger mit der Tastatur, um den Ball zu treffen und Punkte zu erzielen.
#### Ping-Pong-Ball
Der zentrale Spielgegenstand, der sich über das Spielfeld bewegt und mit den Schlägern und den Spielfeldgrenzen kollidiert. Der Ball ist für das Erzielen von Punkten verantwortlich.
#### Punkte-System
Verfolgt den Punktestand der Spieler und überprüft, ob ein Spieler einen Punkt erzielt hat, indem der Ball die Spielfeldgrenze des Gegners erreicht.
### Steuerung
Ermöglicht es den Spielern, ihre Schläger mit der Tastatur nach oben und unten zu bewegen.
#### Soundeffekte 
Unterstützen das Spielerlebnis durch akustisches Feedback, z.B. beim Aufprall des Balls oder beim Punktgewinn.
Spielregeln und Logik: Diese Komponente definiert die Regeln des Spiels, z.B. wie Punkte erzielt werden, wann das Spiel endet und wann der Aufschlag wechselt.
#### Grafische Benutzeroberfläche (GUI)
Zeigt den Punktestand, die Schläger, den Ball und das Spielfeld an. Die GUI sorgt für eine ansprechende visuelle Darstellung des Spiels.

### 5. Reflexion und Schlussfolgerungen
Das Projekt zeigte deutlich, wie wichtig eine durchdachte Architektur und eine saubere Programmierung für die erfolgreiche Umsetzung eines Spiels sind.

Durch den Einsatz von Pygame konnte die Spielentwicklung effizient gestaltet werden, wobei die Bibliothek ihre Stärken insbesondere bei der Verarbeitung von Grafiken und Benutzereingaben unter Beweis stellte.
## 6. Ergebnisse:
Das Spiel wurde erfolgreich implementiert und bietet eine einfache, aber unterhaltsame Spielerfahrung.
Durch die Arbeit am Projekt wurden die Kenntnisse in Python und der Einsatz von Pygame vertieft.
Für zukünftige Projekte wurde klar, dass eine frühe und jede Phase sowie eine iterative Entwicklung notwendig sind, um ein stabiles und unterhaltsames Endprodukt zu gewährleisten.
## 7. Kritische Bewertung
#### Positive Aspekte 
Die Modularität und Wiederverwendbarkeit des Codes durch die objektorientierte Struktur erleichterten die Entwicklung und Fehlerbehebung.

## 8. Klassendiagramm

 
![ER-Diagramm](https://github.com/user-attachments/assets/b9577586-621f-4b2d-b605-f021373d6231)

#### Quellcode
In einer GitLab : https://github.com/mbouro/game-pingpong.git

Farbe in dem Spiel.

Änderung der Steuerung des Schlägers von Maus- auf Tastatursteuerung.

Screenshot des laufenden Spiels

![screenshot](https://github.com/user-attachments/assets/c8c42e89-75ea-4f1a-9f91-1a7a3fe2c283)


