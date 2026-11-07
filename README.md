# 💬 Amazon Product Review Sentiment Analysis

**NLP-System, das Kundenrezensionen nicht nur in positiv und negativ einteilt, sondern
auch den Grund für eine negative Bewertung benennt und die entscheidende Textstelle
markiert.**

🔗 **[Live-Demo öffnen](https://amazon-appuct-review-sentiment-analysis-jdrlrfa4eesoktbk2gwwgu.streamlit.app/)**
· [Hugging Face Space](https://huggingface.co/spaces/mesut-karagoz/Amazon-Product-Review-Sentiment-Analysis)

> Die Demo läuft auf einem kostenlosen Dienst und geht nach längerer Inaktivität in den
> Ruhezustand. Der erste Aufruf kann deshalb einen Moment dauern.

---

## Worum es geht

Eine Sterne-Bewertung sagt, *dass* etwas nicht gestimmt hat. Für eine Entscheidung
braucht es aber die Antwort auf die nächste Frage: **woran lag es?** Lag es am Versand,
am Preis, an der Qualität?

Dieses Projekt beantwortet beides in einem Durchlauf:

1. **Stimmung** — positiv oder negativ, mit Konfidenzwert
2. **Grund** — bei negativen Rezensionen die Kategorie: Versand und Lieferung,
   Qualität und Leistung, Preis und Gegenwert oder Sonstiges
3. **Beleg** — die Schlüsselphrasen aus dem Text, auf die sich die Einschätzung stützt

Damit wird aus „114 negative Rezensionen“ die handlungsfähige Aussage „29 davon
betreffen den Versand“.

---

## Verwendete Modelle

| Aufgabe | Modell |
| --- | --- |
| Stimmungsklassifikation | `fabriceyhc/bert-base-uncased-amazon_polarity` |
| Grundklassifikation | `dnzblgn/Customer-Reviews-Classification` |
| Belegphrasen | KeyBERT mit `all-MiniLM-L6-v2` |

Alle drei laufen lokal über die Transformers-Bibliothek; es wird kein externer
KI-Dienst aufgerufen.

---

## Die Anwendung

Fünf Ansichten in einer Streamlit-Oberfläche:

| Ansicht | Inhalt |
| --- | --- |
| **Overview** | Verteilung der Stimmungen, Kennzahlen, Plotly-Diagramme |
| **Positive Analysis** | Was Kundinnen und Kunden loben, mit Belegphrasen |
| **Negative Analysis** | Beschwerdegründe nach Kategorie — der Kern des Projekts |
| **Review Search** | Volltextsuche und Filter über den gesamten Bestand |
| **Project Summary** | Methodik und Grenzen der Analyse |

Zusätzlich lässt sich im Eingabefeld ein beliebiger eigener Text prüfen.

---

## Datengrundlage

`reviews_with_sentiment_reason_aspect.csv` — **574 ausgewertete Rezensionen**:

| Merkmal | Verteilung |
| --- | --- |
| positiv | 458 |
| negativ | 116 |
| davon Sonstiges | 59 |
| davon Versand und Lieferung | 29 |
| davon Preis und Gegenwert | 18 |
| davon Qualität und Leistung | 10 |

Spalten: `review_text`, `sentiment`, `sentiment_score`, `reason_category`,
`reason_score`, `evidence_aspects`, `evidence_phrases`.

> Die Daten sind für Portfoliozwecke maskiert und teilweise synthetisch. Die
> analytische Struktur bleibt dabei erhalten.

---

## Lokal starten

```bash
git clone https://github.com/Mst-KrgZ/amazon-product-review-sentiment-analysis.git
cd amazon-product-review-sentiment-analysis

pip install -r requirements.txt
streamlit run app.py
```

Beim ersten Start werden die drei Modelle geladen (einmalig, einige hundert Megabyte).

---

## Projektstruktur

```text
amazon-product-review-sentiment-analysis/
├── app.py                                    Streamlit-Anwendung, fünf Ansichten
├── requirements.txt
├── reviews.xlsx                              Ausgangsdaten
├── reviews_with_sentiment_reason_aspect.csv  ausgewertete Rezensionen
└── README.md
```

---

## Grenzen der Analyse

- Die Modelle sind auf englischsprachige Rezensionen trainiert; deutsche Texte liefern
  unzuverlässige Ergebnisse.
- Die Grundkategorien stammen aus einem vortrainierten Modell und sind nicht auf diesen
  Datenbestand feinabgestimmt. Die Kategorie **Sonstiges** ist mit 59 von 116 negativen
  Rezensionen die grösste — ein feinabgestimmtes Modell oder eine eigene Taxonomie
  würde hier deutlich schärfer trennen.
- Belegphrasen zeigen, worauf sich eine Einschätzung stützt. Sie sind eine Hilfe beim
  Nachvollziehen, kein formaler Nachweis.
- Der Bestand ist eine Stichprobe, keine repräsentative Erhebung. Die Zahlen
  beschreiben diesen Datensatz, nicht den Markt.
- Ironie und Sarkasmus werden regelmässig falsch eingeordnet. Das ist eine bekannte
  Schwäche sentimentbasierter Verfahren und kein Fehler dieser Umsetzung.

---

## Autor

**Mesut Karagöz** — Data Analyst (IHK) | Business Intelligence | Data Scientist
Neuwied, Rheinland-Pfalz

[Portfolio](https://mesutkaragoez.de) · [GitHub](https://github.com/Mst-KrgZ) ·
[LinkedIn](https://www.linkedin.com/in/mesut-karagoz/)
