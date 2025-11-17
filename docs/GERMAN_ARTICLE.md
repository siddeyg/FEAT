# FEAT: Ein umfassendes Werkzeug zur Analyse von Faktenprüfungen im Kampf gegen Desinformation

## Einleitung

In einer Zeit, in der Desinformation und Falschinformationen eine immer größere Bedrohung für demokratische Gesellschaften darstellen, sind wirksame Werkzeuge zur Analyse und Visualisierung von Faktenprüfungen wichtiger denn je. FEAT (Factcheck Explorer Analysis Tool) ist eine innovative Webanwendung, die entwickelt wurde, um Forschern, Journalisten und Faktenprüfern umfassende Einblicke in die globale Landschaft der Faktenprüfung zu ermöglichen. Durch die Nutzung der Google Fact Check Explorer API bietet FEAT eine leistungsstarke Plattform zur Untersuchung von Desinformationsnarrativen über verschiedene Sprachen, Quellen und Themen hinweg.

## Was ist FEAT?

FEAT ist eine interaktive Datenvisualisierungsplattform, die auf dem Dash-Framework von Python aufgebaut ist. Das Tool ermöglicht es Nutzern, die Grenzen der Frontend-Beschränkungen des Google Fact Check Explorers zu überwinden und auf umfangreiche Datensätze zuzugreifen. Mit FEAT können Anwender komplexe Suchabfragen durchführen, Ergebnisse in verschiedenen Formaten visualisieren und Daten für weitere Offline-Analysen exportieren.

Der Name FEAT steht für "Factcheck Explorer Analysis Tool" und bringt die Kernfunktion des Werkzeugs auf den Punkt: die Exploration und Analyse von Faktenprüfungsdaten. Die Anwendung wurde von GONZOsint entwickelt und steht als Open-Source-Projekt auf GitHub zur Verfügung. Eine öffentlich zugängliche Demo-Version ist unter https://feat.onrender.com erreichbar, sodass Interessierte das Tool ohne Installation sofort testen können.

## Die technische Architektur

FEAT basiert auf einem modernen und robusten Technology Stack, der die Stärken verschiedener Python-Bibliotheken kombiniert. Das Herzstück der Anwendung bildet das Dash-Framework (Version 2.16.1), das auf Flask aufbaut und es ermöglicht, interaktive Webanwendungen vollständig in Python zu entwickeln. Für die Datenvisualisierung kommt Plotly (Version 5.20.0) zum Einsatz, eine der leistungsfähigsten Bibliotheken für interaktive Diagramme im Python-Ökosystem.

Die Datenverarbeitung erfolgt mit Pandas (Version 1.5.3), der de-facto Standard-Bibliothek für Datenanalyse in Python. Für die Benutzeroberfläche nutzt FEAT Dash Bootstrap Components (Version 1.5.0), was eine moderne und responsive Gestaltung ermöglicht. Ein besonderes Highlight ist die Netzwerkvisualisierung, die mit Dash Cytoscape (Version 1.0.0) realisiert wird und komplexe Beziehungen zwischen Faktenprüfungsquellen und Themen grafisch darstellt.

Die Architektur folgt einem reaktiven Programmierparadigma, bei dem Benutzerinteraktionen automatisch Callback-Funktionen auslösen, die Daten verarbeiten und die Benutzeroberfläche aktualisieren. Dieses Modell ermöglicht eine flüssige und responsive Benutzererfahrung ohne die Notwendigkeit, JavaScript-Code zu schreiben.

## Kernfunktionen und Möglichkeiten

### Erweiterte Datenabfrage

Eine der Hauptstärken von FEAT ist die Fähigkeit, umfassende Suchabfragen durchzuführen, die weit über die Möglichkeiten der Standard-Web-Oberfläche des Google Fact Check Explorers hinausgehen. Nutzer können Suchanfragen in natürlicher Sprache eingeben und dabei bis zu 10.000 Ergebnisse abrufen – eine deutliche Erweiterung gegenüber den üblichen Frontend-Limitierungen.

Die Anwendung unterstützt Sprachfilterung mittels ISO 639-1-Sprachcodes, was gezielte Analysen in spezifischen Sprachräumen ermöglicht. Dies ist besonders wertvoll für Forscher, die Desinformationskampagnen in bestimmten Regionen oder Sprachgemeinschaften untersuchen möchten. Die Standardeinstellung "all" (alle Sprachen) erlaubt hingegen eine globale Perspektive auf Faktenprüfungsaktivitäten.

### Mehrsprachige Urteilsnormalisierung

Ein technisch besonders anspruchsvolles Feature von FEAT ist die mehrsprachige Normalisierung von Faktenprüfungsurteilen. Das System verarbeitet über 70 verschiedene Urteilsformulierungen aus mehr als 20 Sprachen und konsolidiert sie in standardisierte englische Kategorien wie "false", "true", "half true", "mostly false" und "misleading".

Diese Normalisierung ist entscheidend für die Vergleichbarkeit von Faktenprüfungen verschiedener Organisationen und Sprachräume. Beispielsweise werden das spanische "falso", das französische "faux", das deutsche "falsch", das türkische "yanlış", das russische "неверно" und viele weitere Varianten alle auf das standardisierte "false" abgebildet. Das System berücksichtigt auch spezielle Bewertungssysteme wie PolitiFacts "Pants on Fire" oder die "Pinocchio"-Bewertungen der Washington Post.

### Interaktive Visualisierungen

FEAT bietet fünf verschiedene Arten von Visualisierungen, die jeweils unterschiedliche Perspektiven auf die Faktenprüfungsdaten eröffnen:

**Urteilsverteilung (Pie Chart):** Ein Kreisdiagramm zeigt die prozentuale Verteilung der verschiedenen Urteile (wahr, falsch, teilweise wahr, etc.). Kleinere Kategorien, die weniger als 2% der Gesamtergebnisse ausmachen, werden automatisch in einer "Sonstige"-Kategorie zusammengefasst, um die Übersichtlichkeit zu wahren.

**Tag-Volumen (Bar Chart):** Ein Balkendiagramm visualisiert die Häufigkeit verschiedener Themen-Tags. Dies ermöglicht es Nutzern, auf einen Blick zu erkennen, welche Themen im Zusammenhang mit ihrer Suchanfrage am häufigsten faktengeprüft werden.

**Zeitliche Entwicklung (Scatter Plot):** Ein Streudiagramm zeigt die zeitliche Verteilung der Faktenprüfungen, wobei jeder Punkt eine einzelne Faktenprüfung repräsentiert und nach Urteil farbcodiert ist. Diese Visualisierung ist besonders nützlich, um zeitliche Muster und Trends in der Verbreitung von Desinformation zu erkennen.

**Quellenvolumen (Horizontal Bar Chart):** Ein horizontales Balkendiagramm listet die Faktenprüfungsorganisationen nach der Anzahl ihrer Prüfungen zur Suchanfrage auf. Dies gibt Aufschluss darüber, welche Organisationen besonders aktiv zu einem bestimmten Thema arbeiten.

**Netzwerkgraph (Cytoscape):** Die anspruchsvollste Visualisierung ist ein interaktiver Netzwerkgraph, der die Beziehungen zwischen Faktenprüfungsquellen (blaue Knoten) und Themen-Tags (rote Knoten) darstellt. Dieser Graph verwendet den COSE-Algorithmus (Compound Spring Embedder), ein Kraft-basiertes Layout, das Knoten basierend auf ihren Verbindungen anordnet. Aufgrund der Rechenintensität ist diese Visualisierung optional und kann über eine Checkbox aktiviert werden.

### Datenexport und weitere Analyse

FEAT ermöglicht den Export aller Suchergebnisse im CSV-Format, was weitere Analysen mit Tools wie Excel, R oder spezialisierter Statistiksoftware ermöglicht. Die exportierten Daten enthalten alle relevanten Metadaten: den Claim-Text, die Review-URL, die Quellenorganisation, das Urteil, das Veröffentlichungsdatum und die zugeordneten Tags.

Zusätzlich zur CSV-Export-Funktion bietet FEAT eine interaktive Datentabelle direkt in der Weboberfläche. Diese Tabelle unterstützt natives Filtern, Sortieren und Paginierung, was eine schnelle Exploration der Daten ohne externe Tools ermöglicht. Die Tabelle zeigt alle Spalten des Datensatzes an und ermöglicht es Nutzern, spezifische Faktenprüfungen schnell zu finden und zu untersuchen.

## Anwendungsfälle und Zielgruppen

### Journalistische Recherche

Für Journalisten bietet FEAT ein mächtiges Recherchewerkzeug. Bei der Berichterstattung über umstrittene Themen können Journalisten schnell einen Überblick über existierende Faktenprüfungen gewinnen. Wenn beispielsweise eine neue Behauptung zu einem politischen Ereignis auftaucht, kann FEAT zeigen, ob und wie verschiedene Faktenprüfungsorganisationen ähnliche Behauptungen bewertet haben.

Die zeitliche Visualisierung hilft Journalisten, Muster zu erkennen: Wann tauchten bestimmte Falschbehauptungen erstmals auf? Gab es koordinierte Desinformationskampagnen zu bestimmten Zeitpunkten? Die Quellenanalyse zeigt, welche Faktenprüfungsorganisationen zu einem Thema besonders aktiv sind, was bei der Recherche nach vertrauenswürdigen Quellen hilfreich sein kann.

### Wissenschaftliche Forschung

Forscher im Bereich Kommunikationswissenschaft, Politikwissenschaft und Desinformationsforschung können FEAT für quantitative Analysen nutzen. Die Möglichkeit, große Datensätze (bis zu 10.000 Einträge) abzurufen und zu exportieren, ermöglicht statistische Untersuchungen über Desinformationstrends, die Effektivität von Faktenprüfungen oder die geografische und sprachliche Verteilung von Falschinformationen.

Die mehrsprachige Normalisierung macht FEAT besonders wertvoll für vergleichende internationale Studien. Forscher können Desinformationsmuster in verschiedenen Ländern und Sprachräumen untersuchen, ohne sich mit inkonsistenten Urteilskategorien auseinandersetzen zu müssen.

### Faktenchecker und NGOs

Faktenprüfungsorganisationen selbst können FEAT nutzen, um ihre Arbeit zu kontextualisieren. Die Netzwerkvisualisierung zeigt, wie verschiedene Organisationen zu ähnlichen Themen arbeiten und wo mögliche Überschneidungen oder Lücken in der Faktenprüfungslandschaft existieren. Dies kann bei der strategischen Planung helfen: Auf welche Themen sollte sich eine Organisation konzentrieren, um Doppelarbeit zu vermeiden und unterversorgte Bereiche abzudecken?

Die Analyse von Zeittrends kann Faktenprüfern helfen, sich auf wiederkehrende Desinformationskampagnen vorzubereiten. Wenn beispielsweise zu bestimmten Jahreszeiten oder vor Wahlen bestimmte Arten von Falschinformationen zunehmen, können Ressourcen entsprechend geplant werden.

### Bildung und Medienkompetenz

FEAT kann auch im Bildungskontext eingesetzt werden, um Medienkompetenz zu fördern. Lehrkräfte können das Tool nutzen, um Schülern und Studierenden zu zeigen, wie verbreitet Desinformation ist und wie verschiedene Organisationen weltweit daran arbeiten, Falschinformationen zu identifizieren und zu korrigieren.

Die visualisierten Daten machen abstrakte Konzepte greifbar: Anstatt nur über "Fake News" zu sprechen, können Lernende konkrete Beispiele sehen, analysieren und verstehen, wie Faktenprüfung funktioniert.

## Installation und Nutzung

Die Installation von FEAT ist für Entwickler und technisch versierte Nutzer unkompliziert. Das Projekt nutzt Python 3.6 oder höher (empfohlen wird Python 3.8+) und kann in wenigen Schritten eingerichtet werden.

Zunächst wird das Repository von GitHub geklont:
```
git clone https://github.com/GONZOsint/FEAT.git
cd FEAT
```

Es wird empfohlen, eine virtuelle Python-Umgebung zu erstellen, um Abhängigkeiten isoliert zu halten. Unter Windows erfolgt dies mit:
```
python -m venv feat
.\feat\Scripts\activate
```

Unter macOS und Linux lautet der Befehl:
```
python3 -m venv feat
source feat/bin/activate
```

Nach der Aktivierung der virtuellen Umgebung werden die Abhängigkeiten installiert:
```
pip install -r requirements.txt
pip install git+https://github.com/GONZOsint/factcheckexplorer.git
```

Die zweite Zeile installiert die FactCheckExplorer-Bibliothek, die den Zugriff auf die Google Fact Check Explorer API ermöglicht. Dies ist eine separate Bibliothek, die ebenfalls von GONZOsint entwickelt wurde und speziell für die Arbeit mit der Fact Check API konzipiert ist.

Nach erfolgreicher Installation kann FEAT mit einem einfachen Befehl gestartet werden:
```
python app.py
```

Die Anwendung ist dann unter http://127.0.0.1:8050/ im Webbrowser erreichbar. Für Nutzer, die keine lokale Installation vornehmen möchten, steht die Online-Demo unter https://feat.onrender.com zur Verfügung.

## Technische Herausforderungen und Lösungen

Die Entwicklung von FEAT brachte verschiedene technische Herausforderungen mit sich, die kreative Lösungen erforderten.

### Datenverarbeitung und Performance

Eine der Hauptherausforderungen ist die Verarbeitung großer Datenmengen in Echtzeit. Wenn ein Nutzer eine Suche mit 10.000 Ergebnissen durchführt, müssen diese Daten abgerufen, verarbeitet, normalisiert und visualisiert werden – alles innerhalb eines akzeptablen Zeitrahmens.

Die Lösung besteht in einer effizienten Datenverarbeitungspipeline: Die API-Daten werden zunächst in eine CSV-Datei geschrieben, die dann mit Pandas gelesen wird. Pandas ist hochoptimiert für tabellarische Datenoperationen und kann selbst große Datensätze schnell verarbeiten. Die Verdictsnormalisierung, die über 70 String-Ersetzungen umfasst, wird durch vektorisierte Pandas-Operationen effizient durchgeführt.

### Speicherverwaltung

Die Netzwerkgraph-Generierung kann bei großen Datensätzen speicherintensiv sein, da jede Quelle-Tag-Beziehung als Knoten und Kante im Graph repräsentiert werden muss. Um die Anwendung auch bei begrenzten Ressourcen lauffähig zu halten, ist die Graph-Generierung optional.

Temporäre CSV-Dateien werden nach der Verarbeitung gelöscht, um Speicherplatz freizugeben. Allerdings gibt es hier laut dem Bug-Report (BUG-004) Verbesserungspotenzial in der Fehlerbehandlung, um sicherzustellen, dass keine verwaisten Dateien zurückbleiben.

### Mehrsprachigkeit und Datenkonsistenz

Die Normalisierung von Urteilen aus über 20 Sprachen erforderte umfangreiche Recherche, um alle gängigen Urteilsformulierungen zu identifizieren. Das System muss flexibel genug sein, um mit Variationen umzugehen (z.B. "falso" vs. "es falso" im Spanischen), aber streng genug, um konsistente Kategorisierung zu gewährleisten.

Die Lösung ist eine sorgfältig konstruierte Kette von String-Ersetzungen, die in einer bestimmten Reihenfolge angewendet werden. Zuerst wird der Text normalisiert (Kleinschreibung, Entfernung von Satzzeichen), dann werden sprachspezifische Terme ersetzt, und schließlich werden ähnliche Kategorien konsolidiert (z.B. "mostly true" → "half true").

## Identifizierte Probleme und Verbesserungspotenzial

Eine gründliche Code-Analyse hat mehrere Verbesserungsmöglichkeiten aufgezeigt, die in einem detaillierten Bug-Report dokumentiert sind.

### Kritische Probleme

Zwei kritische Bugs wurden identifiziert: Erstens werden globale Variablen deklariert, aber nicht initialisiert, was zu Laufzeitfehlern führen kann. Zweitens enthält eine Return-Anweisung ein nachgestelltes Komma, das eine verschachtelte Tupel-Struktur erzeugt. Beide Probleme haben Patches, die in der Datei PATCHES.patch zur Verfügung stehen.

### Optimierungsmöglichkeiten

Die Tag-Verarbeitung erfolgt derzeit mehrfach an verschiedenen Stellen im Code, was ineffizient ist. Eine Konsolidierung würde die Performance verbessern und den Code wartbarer machen. Zudem fehlt eine umfassende Eingabevalidierung, was potenzielle Sicherheitsrisiken birgt.

Die Fehlerbehandlung beim Löschen temporärer Dateien könnte robuster sein, um Speicherlecks zu vermeiden. Die Implementierung eines Context Managers würde automatisches Cleanup garantieren.

## Zukunftsperspektiven und Weiterentwicklung

FEAT hat erhebliches Potenzial für zukünftige Erweiterungen:

**Caching und Performance:** Die Implementierung eines Cache-Systems könnte wiederholte Anfragen beschleunigen und die Last auf die API reduzieren. Mit Redis oder einer ähnlichen Lösung könnten häufige Suchanfragen für einige Minuten zwischengespeichert werden.

**Datenbank-Integration:** Aktuell werden keine Daten persistent gespeichert. Eine Datenbank-Integration würde es ermöglichen, historische Trends zu verfolgen und zu analysieren, wie sich Desinformationsnarrative über längere Zeiträume entwickeln.

**Erweiterte Analysefunktionen:** Sentiment-Analyse der Claim-Texte, automatische Kategorisierung von Themen mit Machine Learning oder die Identifikation von Desinformationsclustern könnten wertvolle zusätzliche Einblicke bieten.

**Mehrsprachige Benutzeroberfläche:** Während das System mehrsprachige Daten verarbeitet, ist die Benutzeroberfläche selbst nur auf Englisch verfügbar. Eine Lokalisierung würde die Zugänglichkeit für nicht-englischsprachige Nutzer erheblich verbessern.

**Benutzer-Authentifizierung:** Für Organisationen, die FEAT intern nutzen möchten, wäre ein Authentifizierungssystem mit Benutzerkonten und gespeicherten Suchen nützlich.

**API-Endpunkt:** Ein RESTful API-Endpunkt würde es anderen Anwendungen ermöglichen, FEAT programmatisch zu nutzen und in größere Analyse-Workflows zu integrieren.

## Fazit

FEAT repräsentiert einen wichtigen Beitrag im Kampf gegen Desinformation. Durch die Kombination von leistungsfähiger Datenverarbeitung, intuitiver Visualisierung und Open-Source-Zugänglichkeit demokratisiert das Tool den Zugang zu Faktenprüfungsdaten. Für Journalisten, Forscher und Faktenprüfer bietet es eine unverzichtbare Ressource, um Desinformationsmuster zu erkennen, zu analysieren und zu verstehen.

Die technische Umsetzung mit modernen Python-Bibliotheken und dem reaktiven Dash-Framework zeigt, wie anspruchsvolle Datenanalyse-Tools auch ohne komplexe Frontend-Entwicklung realisiert werden können. Die umfassende Dokumentation, einschließlich Architektur-Guides, API-Referenzen und Deployment-Anleitungen, macht FEAT zu einem ausgezeichneten Beispiel für gut dokumentierte Open-Source-Software.

Mit kontinuierlicher Weiterentwicklung und der aktiven Behebung identifizierter Probleme hat FEAT das Potenzial, sich als Standard-Werkzeug in der Desinformationsforschung zu etablieren. In einer Welt, in der die Unterscheidung zwischen Fakt und Fiktion immer wichtiger wird, sind Tools wie FEAT nicht nur nützlich, sondern notwendig.

---

**Wortanzahl:** ~2.100 Wörter
**Version:** 1.0
**Datum:** 17. November 2025
**Autor:** KI-gestützte Analyse des FEAT-Projekts
