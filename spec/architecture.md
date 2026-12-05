# Architecture — Open IAM FreeIPA Adapter

**Status:** Draft

<!--
**Hard Rule:** Diese Datei enthält *keine* Wellen, Slices, Commit-Hashes
oder Closure-Daten, **keine ADR-Bezüge** — die Sicht steht im
Stabilitäts-Rang über der ADR — und **keine Historie**: `Letzte Änderung`
oben ist ein Frische-Marker, kein Protokoll. Die zeitliche Schicht lebt in
`docs/plan/planning/in-progress/roadmap.md` und den späteren Closure-Notizen.
Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Architektur-Sicht.

-->

## 1. Komponenten-Übersicht

<!--
Regeln dieser Sektion: **Hier werden die `ARC-*` für Komponenten vergeben** —
eine Zeile je Kasten des Diagramms, damit es *eine* Stelle gibt. Die Kennung
ist eine Adresse, damit ein Slice sagen kann, welche Komponente er
berührt; sie ist **keine** Anforderung. Gezählt wird fortlaufend je Datei —
§3 setzt die Reihe fort, statt neu zu beginnen (Baseline-Regelwerk
`grundlagen-source-precedence.md` §ID-Schema als Klammer, §Vergabe).
-->

```mermaid
flowchart LR
    IAM[ARC-008 Open IAM] --> A[ARC-001 Adapter]
    A --> B[ARC-002 Bindung]
    B --> K[ARC-009 SecretProvider]
    A --> R[ARC-004 Istabgleich]
    A --> W[ARC-005 Auftragsausführung]
    A --> M[ARC-006 Mapping und Differenzen]
    R --> C[ARC-003 RPC-Client]
    W --> C
    C --> F[ARC-010 FreeIPA]
    T[ARC-011 Testkit] --> A
    A --> D[ARC-007 Interne Typen]
```

| ID      | Verantwortung                                                         |
| ------- | --------------------------------------------------------------------- |
| ARC-001 | ProvisioningTarget und Orchestrierung                                 |
| ARC-002 | Bindung und Geheimnisse                                               |
| ARC-003 | HTTPS, Sitzung und RPC-Parsing                                        |
| ARC-004 | Istzustand und Kontenbestand; klassenabhängige Objektleser            |
| ARC-005 | Schreibschritte und ApplySession für alle freigegebenen Objektklassen |
| ARC-006 | Reine Mapping- und Differenzlogik                                     |
| ARC-007 | Interne Datentypen                                                    |
| ARC-008 | Öffentlicher Open-IAM-Vertrag                                         |
| ARC-009 | Geheimniszugriff                                                      |
| ARC-010 | FreeIPA-API                                                           |
| ARC-011 | Port-Contract-Testkit                                                 |

## 2. Schichten und Constraints

<!--
Regeln dieser Sektion: Welche ADR eine Layering-Regel verbindlich macht,
deklariert die ADR aufwärts in ihrem `Schärft:`-Feld — kein ADR-Bezug in dieser
Sicht (Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).

Eine Schicht ist eine *Gruppierung* über Komponenten, keine eigene Sache:
Fällt sie mit einer Komponente zusammen, nennt die Zeile deren `ARC-*` aus §1;
umfasst sie mehrere, bleibt die Spalte leer und die Constraint gilt für alle.
-->

Library-First. ARC-001 koordiniert; ARC-006 und ARC-007 führen keine Netzwerkzugriffe aus. ARC-004 liest nur; ARC-005
darf nur über ARC-003 schreiben und nutzt ApplySession. ARC-003 kennt keine IAM-Lebenszyklusregeln. Keine Abhängigkeit
von internen Kernmodulen, keine eigene Runtime oder Datenbank.

## 3. Externe Abhängigkeiten

<!--
Regeln dieser Sektion: Auch die Schnittstelle zu einem externen System trägt
eine `ARC-*` — die Kennung benennt den *Berührungspunkt*, nicht das fremde
System (Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).
-->

| Grenze  | Vertrag                       |
| ------- | ----------------------------- |
| ARC-008 | open-iam-api, SPEC-450        |
| ARC-009 | SecretProvider                |
| ARC-010 | HTTPS JSON-RPC, Version offen |
| ARC-011 | Ziel-Port-Contract-Testkit    |

FreeIPA läuft separat; reale Container-Testinstanz ist vorgesehen, nicht nachgewiesen.

## 4. Sequenz-Diagramme



### Istabgleich und Auftrag

```mermaid
sequenceDiagram
    participant I as Open IAM
    participant A as ARC-001 Adapter
    participant R as ARC-004 Istabgleich
    participant W as ARC-005 Ausführung
    participant F as ARC-010 FreeIPA
    I->>A: readState
    A->>R: Kennungen und Sollvorgabe
    R->>F: Klassenabhängiges show / find
    F-->>R: Istzustand
    R-->>I: TargetState via Adapter
    I->>A: apply(command, session)
    A->>W: geprüfter Auftrag
    loop Je erlaubtem Schreibschritt
        W->>I: ApplySession.beforeWrite
        I-->>W: PROCEED oder STOP
        alt PROCEED
            W->>F: RPC über ARC-003
            F-->>W: Ergebnis oder Fehler
        else STOP
            Note over W: Keine weiteren Schreibschritte
        end
    end
    W-->>A: ProvisioningResult
    A-->>I: Ergebnis
    I->>A: readState zur Verifikation
```

### Unbekannter Ausgang

```mermaid
sequenceDiagram
    participant I as Open IAM
    participant A as Adapter
    participant F as FreeIPA
    I->>A: apply
    A->>F: freigegebener Schreibaufruf
    F--xA: Timeout
    A-->>I: OUTCOME_UNKNOWN
    Note over I,A: Kein blindes Wiederholen - neuer Istabgleich
```

### Regel- und Infrastrukturprovisionierung

ARC-004 liest HBAC-, Sudo-, Host- und Service-Objekte über ARC-003. ARC-006 prüft Klassen, Referenzsyntax,
Positivlisten und Differenzen ohne Netzwerk. ARC-004 prüft die tatsächlichen Referenzen lesend. ARC-005 führt die
klassenspezifischen Schreibschritte aus;
Regelaktivierung erfolgt erst nach Prüfung der vollständigen Regel. Host- und Service-Zustände werden nicht
mit Benutzerzuständen gleichgesetzt. ARC-008 bleibt die einzige fachliche Schnittstelle zum Kern.

### Klassenregister und Schutzgrenzen

ARC-006 führt den reinen Klassen- und Zuordnungskatalog nach SPEC-027 bis SPEC-030. ARC-004 und ARC-005
verwenden klassenspezifische Leser und Schreibstrategien über ARC-003 für alle 15 Objektklassen.
Administrative Strategien sind gleichrangiger Lieferumfang und prüfen transitive Rechte, delegierte Befugnisse
und indirekte Selbstprivilegierung. Jede Klasse benötigt ihre Freigabenachweise.
Keine eigene Kern-Lebenszykluslogik für Anwendungstypen.
Gemeinsam genutzte Kataloge und Regeln werden als eigene Objekte adressiert; Referenzänderungen benötigen
Schutzprüfung und gegebenenfalls gemeinsame Sperren. Nicht ausdrückbare Änderungen werden abgelehnt.

## 5. Fehlermodelle und Resilienz



RPC-Fehler und Teilergebnisse werden im Transport erkannt und in der Auftragsausführung fachlich klassifiziert. Bei
unbekanntem Schreibausgang erfolgt kein automatischer Retry. Bei STOP keine weiteren Änderungen. Bestandsfehler liefern
keine erfolgreiche Teilseite. Keine Rohdaten in Diagnose. Replikation und fehlende atomare Mehrschritttransaktion sind
Grenzen.

## 6. Vertrauensgrenzen und Datenflüsse

<!--
Regeln dieser Sektion: Eine Vertrauensgrenze liegt dort, wo Daten oder Steuerung
von außen nach innen kreuzen. Sie sitzt an einer Schnittstelle und trägt deren
`ARC-*` aus §1 oder §3 — **keine neuen Kennungen**; ein Datenfluss ohne eigene
Schnittstelle steht bei den `ARC-*` seiner Endpunkte. **Keine Bedrohungen, kein
Minderungsstand**: Ihr Ausgang steht als `LH-*` mit Prüfung, als ADR oder als
Slice in `open/` (Baseline-Regelwerk `modul-04-adrs.md` §Bedrohung, Grenze,
Ausgang; `modul-03-spec.md` §Ziel-Form: Architektur-Sicht).
-->

| Grenze  | Daten                                                      |
| ------- | ---------------------------------------------------------- |
| ARC-008 | Zielbindung, Sollvorgabe, Istzustand, Auftrag und Ergebnis |
| ARC-009 | Geheimnisreferenz und Zugangsdaten                         |
| ARC-010 | HTTPS, Sitzungscookie, RPC-Argumente und Antworten         |
| ARC-011 | Synthetische Testdaten und Ergebnisse                      |

ARC-002 übergibt Zugangsdaten nur an den Transportpfad. ARC-004 und ARC-005 verwenden ARC-003; ARC-006 verarbeitet
ausschließlich fachliche Werte. Sitzungen sind bindungsgebunden.
