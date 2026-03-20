# 🏯 Anime Analytics - Big Data Pipeline

## Projektübersicht
Dieses Big Data Projekt demonstriert den Aufbau einer End-to-End Datenpipeline zur Analyse von Anime-Datensätzen. Mithilfe von **PySpark** und **Pandas** werden große Datenmengen (CSVs und Text-Exports) eingelesen, transformiert und nach verschiedenen Analyse-Fokuspunkten ausgewertet. Die Ergebnisse fließen zum Teil in eine **SQLite-Datenbank** und werden visualisiert.

Das Projekt beleuchtet mehrere Kernthemen aus dem Big Data Spektrum, darunter ETL-Verarbeitung, Text Mining (Sentiment / Wordclouds) und Graph Analytics (Beziehungen zwischen Datenpunkten).

## Tech Stack & Skills
- **Big Data Processing:** Apache Spark (PySpark)
- **Data Engineering & Analysis:** Python, Pandas, Numpy
- **Datenbanken:** SQLite
- **Visualization:** Matplotlib, Seaborn, Plotly (Interaktive Charts)
- **Advanced Analytics:** Text Mining (Wordcloud), Graph Analytics (NetworkX)

## Repository Struktur
Das Repository ist wie folgt gegliedert:

- `notebooks/` - Beinhaltet das zentrale Jupyter Notebook `Anime_Analytics_Pipeline.ipynb` mit dem gesamten ETL- und Analyse-Code.
- `data/` - (Lokal ignoriert) Enthält die Rohdaten (`.csv`), die SQLite-Datenbank (`.db`) und Log-Daten (`.txt`).
- `visualizations/` - Exportierte Graphen und visuelle Analysen des Notebooks.
- `diagrams/` - Architektur-Diagramme und Flowcharts (Drawio / PNG).

## Features & Analysemethoden

### 1. Datenbereinigung & ETL
Einlesen der Roh-Datensätze (z.B. `clean_anime.csv` und `popular_anime.csv`), Behandlung von Missing Values und Konsolidierung in ein einheitliches Schema mittels PySpark Dataframes und RDDs.

### 2. Text Mining & Wordclouds
Analysieren von Anime-Synopsis-Texten zur Extraktion der relevantesten Begriffe und Aufbau von Wordclouds, um thematische Raster der Serien zu erkennen.

### 3. Graph Analytics (NetworkX)
Berechnung und Visualisierung von Beziehungen (z.B. Co-Vorkommen von Genres, Studios oder Typen) mit Graph-basierten Ansätzen.

## Setup & Ausführung
Um die Pipeline lokal laufen zu lassen:

1. Stelle sicher, dass **Java JDK 8 oder 11** installiert und die `JAVA_HOME` Umgebungsvariable (für PySpark) gesetzt ist.
2. Installiere die Python-Abhängigkeiten:
   ```bash
   pip install -r requirements.txt
   ```
3. Führe das `Anime_Analytics_Pipeline.ipynb` Notebook in Jupyter oder VS Code aus.

## Business Value (Warum dieses Projekt?)
- **Scalability:** Demonstration der Fähigkeit, Daten mit PySpark zu verarbeiten, was direkt auf große Hadoop-Cluster übertragbar ist.
- **Vielseitigkeit:** Verknüpfung von relationaler Datenspeicherung (SQLite), klassischen DataFrames (Pandas) und verteilten RDDs (PySpark) in einem Flow.
- **Deep Insights:** Von der rohen Tabelle zur komplexen Graph-Analyse und NLP-basierten Auswertung zeigt dies fortgeschrittene analytische Stärken.
