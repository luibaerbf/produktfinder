# Produktfinder: Darf eine KI Bandagen-Empfehlungen geben?

> Stand: 18.12.2026 · Original (Claude Doc): https://claude.ai/artifact/QpuaDTo8Knvg5YehdRX7Lp · Diese Datei ist ein Export, Änderungen bitte hier im Repo pflegen.

> **Hinweis:** Dieses Dokument ist eine fachliche Einordnung für die Konzeptphase, keine Rechtsberatung. Die finale Bewertung von Zweckbestimmung, Werbeaussagen und Datenschutz gehört zu Regulatory Affairs, Rechtsabteilung und Datenschutzbeauftragten von Bauerfeind.

## Kurzfazit

Eine KI darf verstehen, was Nutzende suchen, aber nicht frei entscheiden, welches Produkt sie gegen welche Beschwerde bekommt. Empfohlen wird ein hybrider Produktfinder: Die KI übersetzt freie Eingaben in feste Kategorien (Sportart, Körperregion, Anlass, Intensität), die Empfehlung selbst kommt aus einer von Bauerfeind gepflegten und von Regulatory freigegebenen Regelbasis.

- **Frei generierende KI-Empfehlung (LLM formuliert die Empfehlung selbst):** nicht empfohlen. Jede Antwort ist eine neue, ungeprüfte Werbeaussage im Sinne des HWG, kann eine individuelle medizinische Einschätzung werden (MDR-Risiko) und kann halluzinieren.
- **Rein regelbasierter Fragebogen:** rechtlich am sichersten, aber weniger komfortabel bei freien Fragen wie „Ich laufe Trail und mein Knie zwickt bergab“.
- **Hybrid (Empfehlung):** KI nur für Verstehen, Nachfragen und Navigation. Jede inhaltliche Aussage zu Produkt, Wirkung und Einsatz stammt wörtlich aus freigegebenen Textbausteinen.

Zwei Dinge entscheiden, ob das Tool selbst Medizinprodukt wird: Es darf keine Diagnose stellen und keine individuelle Therapieentscheidung treffen. Es ordnet Produkte nach deren eigener Zweckbestimmung zu und verweist bei Schmerz, Verletzung oder Warnzeichen an Ärztin, Arzt oder Fachhandel.

## MDR: Wird der Produktfinder selbst ein Medizinprodukt?

Die Bandagen und Orthesen von Bauerfeind sind überwiegend Medizinprodukte der Klasse I. Für reine Sportprodukte ohne medizinische Zweckbestimmung gilt das nicht; das muss pro Produkt aus der Gebrauchsanweisung geprüft werden. Die Frage ist aber eine andere: Wird die **Software** des Produktfinders durch ihre Funktion zum Medizinprodukt (Medical Device Software, MDSW)?

Maßgeblich ist [MDCG 2019-11 Rev. 1 (Juni 2025)](https://health.ec.europa.eu/document/download/b45335c5-1679-4c71-a91c-fc7a4d37f12b_en), der EU-Leitfaden zur Qualifizierung von Software. Die relevanten Prüfschritte:

1. **Verarbeitet die Software Daten über Speichern, Kommunikation oder „einfache Suche“ hinaus?** Einfache Suche heißt: Datensätze anhand von Merkmalen finden, wie in einem Katalog. Eine Suche ist laut Leitfaden aber nicht mehr „einfach“, wenn sie zu einem medizinischen Zweck beiträgt, ausdrücklich auch bei NLP-gestützter Suche.
2. **Geschieht das zum Nutzen einzelner Patientinnen und Patienten?** Allgemeine, nicht individualisierte Informationen und generische Behandlungspfade gelten nicht als individuell.
3. **Hat die Software eine medizinische Zweckbestimmung** (Diagnose, Vorbeugung, Überwachung, Behandlung oder Linderung einer Krankheit oder Verletzung)?

Wird die Software als MDSW eingestuft, greift Regel 11 der MDR. Software, die Informationen für diagnostische oder therapeutische Entscheidungen liefert, landet dort praktisch immer mindestens in Klasse IIa. Das bedeutet Benannte Stelle, klinische Bewertung, Qualitätsmanagement nach ISO 13485 und Softwarelebenszyklus nach IEC 62304. Für eine Marketing-Landingpage wäre das unverhältnismäßig.

**Folgerung für das Design:**

| Funktion | Einordnung (Einschätzung) |
| --- | --- |
| Filter: Sportart, Körperregion, Anlass (Prävention, Stabilität, Regeneration) führt zu Produkten | eher keine MDSW, Katalog- bzw. Sortimentsnavigation |
| Zuordnung: „Bei Knieproblemen nach Überlastung kommt Produkt X in Frage, laut Gebrauchsanweisung für …“ | eher keine MDSW, solange nur die freigegebene Zweckbestimmung wiedergegeben wird |
| Einschätzung: „Deine Symptome deuten auf Patellaspitzensyndrom, nimm Produkt X“ | kritisch: individuelle Diagnose plus Therapieempfehlung, MDSW-Risiko |
| Freies LLM, das Beschwerden bewertet und selbst Produkte wählt | kritisch: Ausgabe nicht vorhersehbar, Zweckbestimmung faktisch nicht kontrollierbar |

Entscheidend ist, was Bauerfeind als Zweckbestimmung des Tools festlegt und kommuniziert, und dass das Verhalten der Software dazu passt. Ein Disclaimer „kein Medizinprodukt“ allein reicht nicht, wenn das Tool tatsächlich individuelle Einschätzungen liefert.

## HWG und UWG: Jede Antwort ist Werbung

Auf einer Landingpage, die zu Produkten führt, ist jede Aussage des Produktfinders Werbung für Medizinprodukte. Das [Heilmittelwerbegesetz](https://www.gesetze-im-internet.de/heilmwerbg/BJNR006049965.html) gilt damit für jede einzelne KI-Antwort genauso wie für einen Katalogtext. Wer die Aussage technisch erzeugt hat, spielt keine Rolle: Bauerfeind ist Werbender.

Die wichtigsten Grenzen:

- **§ 3 HWG, Irreführung:** Keine Wirkung behaupten, die nicht wissenschaftlich hinreichend belegt ist, und keinen sicheren Erfolg versprechen. Gerichte haben z. B. Werbung für Kinesio-Tapes untersagt, weil Wirkungen als Tatsache dargestellt wurden, obwohl der Nachweis fehlte ([OLG Celle, 13 W 77/13; LG Ulm, 10 O 35/13 KfH](https://www.it-recht-kanzlei.de/Kinesiologie-Tapes-OLG-Celle-LG-Ulm.html)). Ein LLM formuliert typischerweise genau solche Wirkversprechen („entlastet“, „beugt Verletzungen vor“, „beschleunigt die Heilung“).
- **§ 12 HWG, Laienwerbung:** Bestimmte schwere Erkrankungen dürfen gegenüber Laien nicht beworben werden. Eine freie KI kann solche Krankheitsbilder ungefragt ansprechen.
- **§ 11 HWG, Laienwerbung allgemein:** Für Medizinprodukte gelten Teile der Verbotsliste entsprechend, etwa keine Angst erzeugen (Nr. 7) und keine missbräuchlichen oder irreführenden Äußerungen Dritter wie Empfehlungen oder Erfahrungsberichte (Nr. 11). Welche Nummern genau greifen, sollte die Rechtsabteilung bestätigen.
- **UWG §§ 3a, 5:** Ein HWG-Verstoß ist zugleich unlauter. Wettbewerber und Verbände können abmahnen. Gerade im Bandagenmarkt wird aktiv abgemahnt.

Praktische Konsequenz: Eine Aussage darf nur dann auf die Seite, wenn sie vorher geprüft wurde. Bei einer frei generierenden KI ist das unmöglich, weil jede Antwort neu ist. Bei einer Regelbasis mit freigegebenen Textbausteinen ist es der normale Freigabeprozess.

## EU AI Act und DSGVO

**AI Act:** Ein Produktfinder, der Sportprodukte zuordnet, ist kein Hochrisiko-KI-System. Hochrisiko wäre er nur, wenn er selbst ein Medizinprodukt mit Pflicht zur Benannten Stelle wäre (Anhang I), was das empfohlene Design vermeidet. Seit 2. August 2026 gilt aber die Transparenzpflicht aus Art. 50: Wer mit einem KI-System interagiert, muss das erkennen können, sofern es nicht offensichtlich ist ([Goodwin, Aug. 2026](https://www.goodwinlaw.com/en/insights/publications/2026/08/alerts-technology-dpc-eu-ai-act-transparency-obligations-now-in-force)). Das KI-Omnibus-Paket hat nur die Hochrisiko-Fristen verschoben (Anhang III auf 2. Dezember 2027, Anhang I auf 2. August 2028), nicht diese Pflicht. Für den Produktfinder heißt das: ein sichtbarer Hinweis wie „Diese Suche nutzt KI, um deine Eingabe zu verstehen“.

**DSGVO:** Freie Eingaben wie „mein Kreuzband ist seit der OP instabil“ sind Gesundheitsdaten nach Art. 9 DSGVO. Diese dürfen nur mit ausdrücklicher Einwilligung verarbeitet werden und sollten möglichst gar nicht gespeichert oder an einen KI-Anbieter außerhalb der EU übermittelt werden. Ein geführter Fragebogen mit Auswahlfeldern (Körperregion, Sportart) erhebt deutlich weniger sensible Daten als ein Freitextfeld. Zu klären sind: EU-Hosting des Modells, Auftragsverarbeitungsvertrag, keine Nutzung der Eingaben zum Training, kurze Löschfristen und kein Tracking der Beschwerdeangaben für Retargeting.

## Haftung und Halluzinationsrisiko

Bauerfeind haftet für Aussagen seines Produktfinders wie für jede andere Aussage auf der eigenen Website. Der Einwand „das hat die KI gesagt“ entlastet nicht; ein kanadisches Gericht hat 2024 Air Canada für eine falsche Auskunft des eigenen Chatbots haften lassen (Moffatt v. Air Canada, aus dem Gedächtnis zitiert). Zusätzlich bezieht die neue EU-Produkthaftungsrichtlinie 2024/2853 Software ausdrücklich ein; sie ist bis Dezember 2026 in nationales Recht umzusetzen.

Typische Fehler eines frei generierenden Sprachmodells in diesem Anwendungsfall:

| Fehlerart | Beispiel | Folge |
| --- | --- | --- |
| Erfundenes Produkt oder Feature | „Die Sports Knee Support gibt es auch mit Schiene (fiktiv)“ | Irreführung, Frust im Shop |
| Falsche Indikation | Kompressionsstrumpf bei Verdacht auf Thrombose empfohlen | Gesundheitsrisiko, Haftung |
| Wirkversprechen | „verhindert Bänderrisse“ | HWG-Verstoß, Abmahnung |
| Fehlende Kontraindikation | Kompression bei pAVK oder offenen Wunden nicht ausgeschlossen | Gesundheitsrisiko |
| Diagnose | „Das klingt nach Läuferknie“ | MDR-Risiko, Selbstdiagnose |
| Fremdmarken, Preise, Verfügbarkeit | Wettbewerbsprodukt oder falscher Preis genannt | UWG, Vertrauensverlust |

Retrieval aus dem eigenen Katalog (RAG) und strenge System-Prompts senken diese Fehler deutlich, schließen sie aber nicht aus. Deshalb sollte das Modell keine Produkt- oder Wirkaussage selbst formulieren dürfen.

## Architekturoptionen im Vergleich

Vier Varianten kommen in Frage. Die Hybrid-Variante C verbindet natürliche Eingabe mit kontrollierten Aussagen und ist die Empfehlung.

| Option | So funktioniert sie | Vorteile | Nachteile | Rechtliches Risiko |
| --- | --- | --- | --- | --- |
| A. Geführter Fragebogen, rein regelbasiert | 3 bis 5 Klickfragen (Sportart, Körperregion, Anlass, Intensität), Entscheidungstabelle liefert Produkte und freigegebene Texte | volle Kontrolle, schnell gebaut, kein KI-Hinweis nötig, gut testbar, DSGVO-arm | starr, freie Fragen bleiben unbeantwortet, wirkt weniger modern | niedrig |
| B. Fragebogen plus KI-Suchfeld nur zur Navigation | Wie A; zusätzlich ein Suchfeld, dessen Eingabe die KI in die Fragebogen-Kategorien übersetzt und vorbefüllt | natürlicher Einstieg, Ergebnis bleibt regelbasiert | KI-Transparenzhinweis und Datenschutz für Freitext nötig | niedrig |
| C. Hybrid: KI für Intent und Rückfragen, Regelbasis für Empfehlung (empfohlen) | KI versteht Freitext, fragt bei Lücken nach und erkennt Warnzeichen; Antwort wird aus freigegebenen Bausteinen zusammengesetzt | wirkt wie Beratung, beantwortet „wann brauche ich welche Bandage“, Aussagen bleiben geprüft | mehr Aufbauaufwand: Intent-Schema, Testfälle, Monitoring | niedrig bis mittel |
| D. Freier KI-Berater mit Katalog-Wissen (RAG) | LLM liest Katalog und formuliert Empfehlung und Begründung selbst | maximal flexibel, schnell als Prototyp | ungeprüfte Werbeaussagen, Halluzination, Diagnose-Gefahr, schwer abnehmbar | hoch |

Option A ist ein sinnvoller erster Release, wenn es schnell gehen soll. Option C lässt sich darauf aufbauen, weil sie dieselbe Regelbasis nutzt. Option D ist nur als interner Prototyp vertretbar, nicht als öffentlicher Produktfinder.

## Empfohlene Architektur: KI versteht, Regelbasis empfiehlt

*Diagram: Die KI versteht, die Regelbasis empfiehlt (Hybrid-Architektur · KI für Intent, Regelbasis für Empfehlung)*

Die KI hat genau drei Aufgaben: Freitext in feste Kategorien übersetzen, bei Lücken nachfragen und Warnzeichen erkennen. Alles, was Nutzende als Empfehlung lesen, kommt aus der Regelbasis.

**Bausteine:**

1. **Intent-Schema:** feste Felder, z. B. Sportart (Laufen, Fußball, Tennis, Ski, Basketball, Volleyball, Fitness, Radfahren …), Körperregion (Knie, Sprunggelenk, Wade, Rücken, Schulter, Ellenbogen, Handgelenk), Anlass (Prävention und Stabilität, Leistung und Kompression, Regeneration, nach Verletzung mit ärztlicher Freigabe, akute Beschwerden), Intensität. Die KI gibt nur gültige Werte aus diesem Schema zurück (strukturierte Ausgabe, kein Fließtext).
2. **Regelbasis:** Tabelle, die Kombinationen aus Sportart, Region und Anlass auf Produkte und freigegebene Textbausteine abbildet. Gepflegt von Produktmanagement, freigegeben von Regulatory und Recht, versioniert.
3. **Sicherheitsweiche:** Warnzeichen wie akuter Unfall, starke Schwellung, Taubheit oder Verdacht auf Thrombose führen immer zum Hinweis auf ärztliche Abklärung, nie zu einer Produktliste. Diese Prüfung läuft zusätzlich über eine feste Schlagwortliste, nicht nur über die KI.
4. **Ausgabe:** Die Seite setzt Produktkarten, Textbausteine und Pflichthinweise zusammen. Die KI schreibt höchstens neutrale Bedienfloskeln („Ich habe Laufen und Knie verstanden. Stimmt das?“), die ebenfalls als Vorlagen festgelegt werden können.

|  | Vorteile | Nachteile |
| --- | --- | --- |
| Hybrid-Architektur | Jede Aussage ist vorab geprüft und abmahnsicher formulierbar. Freie Fragen wie „wann brauche ich welche Bandage“ werden verstanden. Ergebnis ist reproduzierbar und testbar. KI-Modell ist austauschbar, weil das Wissen in der Regelbasis liegt. | Höherer Aufwand für Schema, Regelbasis und Testfälle. Antworten klingen weniger individuell als ein freier Chat. Die Regelbasis muss bei jedem Sortimentswechsel gepflegt werden. Bei Freitext bleiben AI-Act-Hinweis und DSGVO-Pflichten. |

Diese Regelbasis ist zugleich das Ergebnis der parallelen Arbeit zu Zielgruppe, Beschwerden und Sortiment: Sie ist die Antwort auf „wann brauche ich in welchem Sport welche Bandage“, nur in prüfbarer Form.

## Formulierungsleitplanken

Der Produktfinder ordnet zu, er verspricht nicht. Diese Leitplanken gelten für die Textbausteine der Regelbasis und als harte Regeln für die KI-Schicht.

| Thema | Unkritischer (vorbehaltlich Freigabe) | Kritisch |
| --- | --- | --- |
| Zuordnung | „Für Läuferinnen und Läufer mit Wunsch nach mehr Kniestabilität kommt in Frage: …“ | „Du brauchst unbedingt Produkt X.“ |
| Wirkung | Wortlaut der Zweckbestimmung aus der Gebrauchsanweisung | „verhindert Verletzungen“, „heilt“, „wirkt garantiert“ |
| Beschwerden | „Bei Beschwerden im Bereich der Achillessehne …“ (Region, Anlass) | „Das klingt nach Achillessehnenentzündung.“ (Diagnose) |
| Gesunde Sportler | „Für Halt bei schnellen Richtungswechseln“, „zur Regeneration nach dem Training“, nur wenn belegt | „Senkt dein Verletzungsrisiko um 50 %“ ohne Studie |
| Schmerz, Verletzung, OP | „Bitte lass das ärztlich abklären. Im Fachhandel wirst du individuell beraten.“ | Produktempfehlung als Ersatz für ärztliche Abklärung |
| Warnzeichen (starke Schwellung, Taubheit, Verdacht auf Thrombose, akuter Unfall) | Sofort Hinweis auf ärztliche Abklärung, keine Produktliste | Jede Produktempfehlung |
| Kontraindikationen | Pflichthinweise aus der Gebrauchsanweisung beim Produkt | weglassen oder umformulieren |

Zusätzlich auf der Seite: KI-Hinweis nach AI Act, Hinweis „ersetzt keine ärztliche Beratung“, Link zur Fachhandelssuche und die Pflichtangaben zum Medizinprodukt.

## Nächste Schritte und offene Fragen

- [ ] Regulatory Affairs: Zweckbestimmung des Produktfinders schriftlich festlegen („Sortimentsnavigation auf Basis der Produkt-Zweckbestimmungen, keine Diagnose, keine Therapieempfehlung“) und MDSW-Einordnung bestätigen
- [ ] Rechtsabteilung: Textbausteine und Leitplanken nach HWG und UWG prüfen, inklusive welcher Teil von § 11 und § 12 HWG greift
- [ ] Produktmanagement: Matrix Sportart × Körperregion × Anlass × Produkt mit belegter Zweckbestimmung pro Produkt aufbauen; klären, welche Sportprodukte Medizinprodukte sind und welche nicht
- [ ] Datenschutz: Freitext ja oder nein, EU-Hosting, Auftragsverarbeitung, Speicherdauer, Einwilligung
- [ ] Produkt und Tech: Intent-Schema, Liste der Warnzeichen und ein Testset von mindestens einigen hundert Beispieleingaben inklusive Grenzfällen festlegen; Abnahme nur, wenn keine Antwort außerhalb der freigegebenen Bausteine liegt
- [ ] Betrieb: Monitoring der Eingaben (anonymisiert), regelmäßige Stichproben, Prozess für Änderungen an Produkten und Texten

Offene Frage an das Team: Soll der erste Release Option A (nur Fragebogen) sein und Option C danach folgen, oder direkt Option C?

## Quellen

- [MDCG 2019-11 Rev. 1, Qualifizierung und Klassifizierung von Software (Juni 2025)](https://health.ec.europa.eu/document/download/b45335c5-1679-4c71-a91c-fc7a4d37f12b_en)
- [Heilmittelwerbegesetz (gesetze-im-internet.de)](https://www.gesetze-im-internet.de/heilmwerbg/BJNR006049965.html)
- [IT-Recht Kanzlei zu Kinesio-Tapes: OLG Celle und LG Ulm](https://www.it-recht-kanzlei.de/Kinesiologie-Tapes-OLG-Celle-LG-Ulm.html)
- [Goodwin: EU AI Act Transparenzpflichten seit August 2026 in Kraft](https://www.goodwinlaw.com/en/insights/publications/2026/08/alerts-technology-dpc-eu-ai-act-transparency-obligations-now-in-force)

Aus dem Gedächtnis und nicht gegengeprüft: Moffatt v. Air Canada (2024) und die Umsetzungsfrist der Produkthaftungsrichtlinie 2024/2853.
