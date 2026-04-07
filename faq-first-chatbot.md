# FAQ-First Chatbot

Ein Chatbot-Pattern, das Halluzinationen eliminiert, indem es die Wissensquelle umdreht: Nicht das LLM beantwortet Fragen, sondern eine verifizierte FAQ-Datenbank. Das LLM wird zur Übersetzungsschicht degradiert — es formuliert nur noch, erfindet aber nichts.

---

## Das Problem

Die meisten RAG-Chatbots (Retrieval Augmented Generation) funktionieren so: Dokumente werden in Chunks zerlegt, in eine Vektordatenbank geschoben, und bei jeder Frage sucht das System die "relevantesten" Chunks heraus. Ein LLM formuliert daraus eine Antwort.

Das klingt solide. In der Praxis passiert Folgendes:

- Das LLM kombiniert Informationen aus verschiedenen Chunks auf eine Weise, die nie so gemeint war
- Bei mehrdeutigen Fragen "interpoliert" das Modell zwischen Dokumenten und erfindet plausibel klingende Antworten
- Der Retrieval-Schritt findet manchmal die falschen Chunks — und das LLM macht trotzdem eine überzeugende Antwort daraus
- Niemand kann nachvollziehen, woher eine konkrete Aussage stammt

Das Grundproblem: Das LLM ist gleichzeitig Wissensquelle UND Formulierungsmaschine. Diese beiden Rollen müssen getrennt werden.

## Die Kernidee

**FAQ-First** dreht die Architektur um:

1. Jede mögliche Antwort existiert vorher als verifizierter Text in einer FAQ-Datenbank
2. Das System sucht die passende FAQ zur Kundenfrage
3. Das LLM formuliert ausschließlich diese verifizierte Antwort um — in der richtigen Sprache, im richtigen Ton

Das LLM generiert kein Wissen. Es übersetzt und reformuliert vorhandenes Wissen. Wenn keine passende FAQ gefunden wird, sagt der Bot das ehrlich — statt eine Antwort zu erfinden.

## Die Architektur

### Drei Schichten

```
Schicht 1: FAQ-Datenbank
    Verifizierte Frage-Antwort-Paare, redaktionell geprüft.
    Jede Antwort ist eine bewusste Entscheidung, keine LLM-Ausgabe.

Schicht 2: Matching
    Semantische Suche, die eine Kundenfrage der richtigen FAQ zuordnet.
    Kann Embeddings nutzen, kann Keyword-Matching nutzen, kann beides kombinieren.
    Entscheidend: Ein Confidence-Score bestimmt, ob der Treffer gut genug ist.

Schicht 3: Formulierung
    Das LLM nimmt die gefundene FAQ-Antwort und formuliert sie natürlich.
    Optional: Übersetzung in die Sprache des Kunden.
    Der Prompt beschränkt das LLM explizit auf den Inhalt der FAQ.
```

### Der Ablauf

```
Kunde stellt Frage (beliebige Sprache)
    |
    v
Matching: Finde die beste FAQ
    |
    +-- Treffer mit hoher Konfidenz
    |       |
    |       v
    |   LLM formuliert FAQ-Antwort in Kundensprache
    |       |
    |       v
    |   Antwort an Kunden
    |
    +-- Kein ausreichender Treffer
            |
            v
        Frage wird geloggt als "unbeantwortet"
            |
            v
        Fallback-Antwort ("Dazu kann ich leider nichts sagen, 
        aber ich leite das weiter.")
```

### Die vierte, unsichtbare Schicht: Feedback

Unbeantwortete Fragen fließen zurück ins System. Ein Mensch sichtet sie regelmäßig:

- Wurde die gleiche Frage mehrfach gestellt? Dann fehlt eine FAQ.
- Wurde eine FAQ falsch zugeordnet? Dann muss das Matching verbessert werden.
- Wurde eine FAQ korrekt gefunden, aber schlecht formuliert? Dann muss der Formulierungs-Prompt angepasst werden.

Dieses Feedback-Log ist der wertvollste Teil des Systems. Es zeigt, was Kunden wirklich fragen — nicht was man vermutet.

## Der Aufbau: Von Null zur FAQ-Datenbank

### Schritt 1: Bestehendes Wissen sammeln

FAQs entstehen nicht im Vakuum. Sie kommen aus:

- Support-Tickets und E-Mails (die gleichen 50 Fragen kommen immer wieder)
- Verkaufsgesprächen und Beratungsprotokollen
- Bestehende Dokumentation, Produktbeschreibungen, Handbücher
- Erfahrungswissen der Mitarbeiter, die täglich mit Kunden sprechen

Ein LLM kann beim Extrahieren helfen: Gib ihm 100 Support-Tickets und lass es Frage-Antwort-Paare vorschlagen. Aber — und das ist entscheidend — ein Mensch muss jedes einzelne Paar prüfen und freigeben.

### Schritt 2: Strukturieren und Verifizieren

Jede FAQ braucht:

- Die Frage (so wie ein Kunde sie stellen würde, nicht wie ein Techniker sie formuliert)
- Die verifizierte Antwort (geprüft von jemandem, der es tatsächlich weiß)
- Eine Kategorie (für Übersicht und gezieltes Matching)
- Optional: Varianten der Frage (verschiedene Formulierungen für das gleiche Anliegen)

### Schritt 3: Matching aufbauen

Das Matching muss nicht perfekt sein am Anfang. Starte einfach:

- Keyword-basiertes Matching funktioniert für die ersten 100 FAQs überraschend gut
- Embedding-basierte semantische Suche verbessert die Trefferquote deutlich
- Hybrid-Ansätze (Keywords + Embeddings) sind am robustesten

Wichtiger als die Matching-Methode ist der Confidence-Schwellenwert. Lieber eine ehrliche "Weiß ich nicht"-Antwort als eine falsche Zuordnung.

### Schritt 4: Iterieren über das Feedback-Log

Nach dem Launch zeigt das Log der unbeantworteten Fragen, wo die Lücken sind. Die erste Version wird vielleicht 60% der Fragen abdecken. Nach zwei Wochen Feedback sind es 80%. Nach zwei Monaten 95%.

## Warum es funktioniert

**Null Halluzinationen.** Das LLM kann keine falschen Fakten erfinden, weil es keine Fakten generiert. Es reformuliert nur, was bereits als korrekt verifiziert wurde.

**Volle Kontrolle.** Jede Antwort, die der Bot geben kann, wurde vorher von einem Menschen abgesegnet. Wenn eine Antwort falsch ist, weiß man genau welche FAQ das Problem ist und kann sie korrigieren.

**Nachvollziehbarkeit.** Für jede Bot-Antwort kann man exakt sagen: "Diese Antwort basiert auf FAQ #347." Kein Raten, kein "das Modell hat irgendwas aus den Dokumenten interpretiert."

**Kosteneffizienz.** Das LLM muss nur einen kurzen Text umformulieren, nicht aus einem riesigen Kontext eine Antwort generieren. Das spart Tokens und damit Geld — und ist schneller.

**Mehrsprachigkeit geschenkt.** Die FAQs werden in einer Sprache gepflegt. Das LLM übersetzt die verifizierte Antwort in die Sprache des Kunden. Die Übersetzungsqualität moderner LLMs ist gut genug für diesen Zweck.

## Die Abwägungen

**Begrenzt auf bekannte Fragen.** Der Bot kann nur beantworten, was in der FAQ-Datenbank steht. Das ist gleichzeitig sein größter Vorteil (keine Halluzinationen) und seine größte Einschränkung. Für offene, explorative Gespräche ist dieses Pattern nicht gedacht.

**Aufwand bei der Erstellung.** 500-1000 gute FAQs zu schreiben und zu verifizieren ist echte Arbeit. Es geht schneller als erwartet, wenn man echte Kundendaten hat — aber es ist nicht kostenlos.

**Kein "intelligentes" Gespräch.** Der Bot kombiniert keine Informationen aus verschiedenen FAQs zu einer neuen Erkenntnis. Er gibt eine verifizierte Antwort oder sagt ehrlich, dass er es nicht weiß. Manche Kunden erwarten mehr — aber die Alternative ist ein Bot, der überzeugend falsche Antworten gibt.

**Wartung nötig.** Produkte ändern sich, Preise ändern sich, Prozesse ändern sich. Die FAQ-Datenbank muss gepflegt werden. Aber das ist einfacher als Prompts zu debuggen, die manchmal halluzinieren.

## Die Philosophie

RAG-Chatbots versuchen, das LLM schlauer zu machen, indem sie ihm mehr Kontext geben. FAQ-First geht den umgekehrten Weg: Es macht das LLM dümmer — absichtlich. Es reduziert die Rolle des LLMs auf das, was LLMs tatsächlich gut können: Sprache verstehen und Sprache erzeugen. Das Wissen kommt von Menschen, die es verifiziert haben.

Das ist kein Rückschritt. Es ist die Erkenntnis, dass "das Modell weiß die Antwort meistens" nicht gut genug ist, wenn ein Kunde eine verbindliche Auskunft erwartet. Lieber ein Bot, der 95% der Fragen korrekt beantwortet und bei den restlichen 5% ehrlich sagt "das weiß ich nicht" — als ein Bot, der 100% der Fragen beantwortet, davon aber 10% falsch.

Die beste KI-Architektur ist nicht die, die am meisten kann. Sondern die, die am wenigsten falsch macht.
