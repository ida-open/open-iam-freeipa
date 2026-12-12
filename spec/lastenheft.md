# Lastenheft — Open IAM FreeIPA Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-05

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md` (Baseline-Regelwerk
`grundlagen-source-precedence.md` §Spec-Stratifizierung).
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung
(Baseline-Regelwerk `grundlagen-source-precedence.md`
§Spec-Stratifizierung).
-->

## 1. Zweck und Geltungsbereich



Open IAM FreeIPA Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Provisionierung von Benutzerkonten, Hosts,
Service-Principals und Zugriffsregeln in
FreeIPA. Open IAM bestimmt Sollzustand, Freigaben, Übernahme und Verifikation. Der Adapter setzt ausschließlich die
freigegebene Zielvorgabe um. Der initiale fachliche Lieferumfang umfasst alle 15 Objektklassen: Benutzer, Gruppen,
Hosts, Hostgruppen, Service-Principals, HBAC-Regeln und Dienstkatalog, Sudo-Regeln und Kommandokatalog,
Netzwerkgruppen sowie administrative Rollen, Privilegien und Permissions. Keine fachliche Zurückstellung.
Die Implementierungsreihenfolge ist Entwicklungsplanung. Physisches Löschen ist nicht vorgesehen.

Bezugsgrundlage: <https://github.com/ida-open/open-iam> (SPEC-450, SPEC-452, SPEC-363).

## 2. Stakeholder



| Stakeholder                | Erwartung                               |
| -------------------------- | --------------------------------------- |
| Maintainer                 | Unabhängige Releases                    |
| IAM-Betreiber              | Sichere, überprüfbare Provisionierung   |
| FreeIPA-Administrator      | Delegierte Rechte und geschützte Konten |
| Sicherheitsverantwortliche | Keine unkontrollierte Rechtevergabe     |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `<PREFIX>-FA-<NN>` — mit Bereichssegment
`<PREFIX>-FA-<BEREICH>-<NNN>`, wenn dein Repo den Zählraum je Sub-Area führt
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe). Das Präfix ist im ganzen
Repo dasselbe und taucht in Make-Target-Kommentaren, ADRs und Commits wieder auf
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer). Jede
Anforderung trägt drei Pfade — Happy · Boundary · Negative — plus Out-of-Scope
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Akzeptanzkriterium). Eine
Anforderung, deren Bedarf ersatzlos entfällt, wird **nicht gelöscht**, sondern
trägt den Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Spec-Stratifizierung).
-->

### LH-FA-01 — Einbindung als Provisionierungsziel

**Beschreibung:** Der Adapter implementiert den öffentlichen Zielvertrag ohne Änderungen am Kern.

**Akzeptanzkriterien:**

- **Happy Path:** Given kompatible Komposition, when ein Ziel registriert wird, then ist der Zieltyp freeipa verfügbar.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then mehrere Bindungen bleiben
  getrennt.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then inkompatible API wird nicht freigegeben.

**Out-of-Scope:** Kernänderungen.

### LH-FA-02 — Betreiberbindung und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte technische Rechte.

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Bindung, when ein Auftrag ausgeführt wird, then wird nur die gebundene IPA-Instanz
  angesprochen.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then zwei Realms behalten getrennte
  Sitzungen.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then ungültige Zugangsdaten verhindern
  Änderungen.

**Out-of-Scope:** Verwaltung der IPA-Administratoren.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Klassen, Attribute und Zuordnungen werden vor Ausführung abgelehnt.

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Benutzerabbildung, when checkMapping aufgerufen wird, then wird sie ohne Netzwerk
  geprüft.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then fehlende optionale Felder
  bleiben unverändert.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then gesperrte Felder erzeugen Verstöße mit
  Feldpfad.

**Out-of-Scope:** beliebige RPC-Kommandos.

### LH-FA-04 — Istzustand und Kontenidentifikation

**Beschreibung:** Konten werden eindeutig identifiziert; Namenswiederverwendung darf keine fremden Konten übernehmen.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes Konto, when readState aufgerufen wird, then werden Kennungen, Zustand und
  Differenzen geliefert.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then umbenanntes Konto wird über
  stabile Kennung erkannt.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then mehrdeutige Treffer führen zu keinem
  Schreiben.

**Out-of-Scope:** automatische Übernahmeentscheidung.

### LH-FA-05 — Kontenanlage und Attributpflege

**Beschreibung:** Der Adapter setzt erlaubte Benutzerattribute und legt Konten gemäß Auftrag an.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Anlageauftrag, when apply ausgeführt wird, then entsteht genau das verlangte
  Konto.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then erneuter Auftrag erzeugt kein
  zweites Konto.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then fehlender Eigentumsnachweis verhindert
  Änderung fremder Konten.

**Out-of-Scope:** Passwortvergabe und SSH-Schlüssel.

### LH-FA-06 — Aktivierung und Deaktivierung

**Beschreibung:** Der Adapter setzt den verlangten Kontenzustand über FreeIPA um.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes aktives Konto, when DISABLED verlangt wird, then wird es deaktiviert.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then bereits deaktiviertes Konto
  bleibt unverändert.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then geschütztes Konto wird nicht geändert.

**Out-of-Scope:** physisches Löschen und sofortige Beendigung bestehender Sitzungen.

### LH-FA-07 — Gruppenzuordnungen

**Beschreibung:** Direkte Benutzerzuordnungen zu bestehenden freigegebenen Gruppen werden abgeglichen.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Gruppe, when eine Zuordnung verlangt wird, then wird die direkte Mitgliedschaft
  hergestellt.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then nicht verwaltete Gruppen
  bleiben unverändert.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then privilegierte oder nicht freigegebene
  Gruppe wird nicht verändert.

**Out-of-Scope:** Verschachtelte Gruppen und indirekte Rechte.

### LH-FA-08 — Bestandsaufnahme

**Beschreibung:** Konten im vereinbarten Geltungsbereich werden vollständig und ohne Schreibzugriff aufgezählt.

**Akzeptanzkriterien:**

- **Happy Path:** Given mehrere Konten, when listAccounts aufgerufen wird, then werden alle Konten gemäß Seitenvertrag
  geliefert.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then leerer Bestand wird von Fehler
  unterschieden.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then abgeschnittenes Suchergebnis wird nicht
  als vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung nicht durch den öffentlichen Kontenvertrag abbildbarer Objekte.

### LH-FA-09 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt respektiert die Freigabe und Sperren der ApplySession.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Auftrag, when ein Schreibschritt ansteht, then wird die Sitzung vor dem Schreiben
  geprüft.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then STOP nach Teilerfolg
  verhindert weitere Änderungen.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then unbekannter Ausgang führt nicht zu blindem
  Wiederholen.

**Out-of-Scope:** eigene Auftragswarteschlange.

### LH-FA-10 — Fehler und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte Konten und Gruppen bleiben unberührt.

**Akzeptanzkriterien:**

- **Happy Path:** Given RPC-Fehler, when eine Antwort ausgewertet wird, then wird ein bereinigter Vertragsfehler
  geliefert.
- **Boundary:** Given ein Grenzfall, when der entsprechende Vertrag ausgeführt wird, then Teilerfolg wird nicht als
  vollständiger Erfolg gemeldet.
- **Negative:** Given ein Fehler- oder Schutzfall, when er erkannt wird, then Timeout nach Schreiben wird als
  unbekannter Ausgang behandelt.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik.



### LH-FA-11 — Provisionierung von HBAC-Regeln

**Beschreibung:** Freigegebene HBAC-Regeln werden angelegt und abgeglichen. Verwaltete Angaben: Benutzer, Gruppen,
Hosts, Hostgruppen und HBAC-Dienste.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine freigegebene Zielvorgabe, when apply ausgeführt wird, then wird das Objekt angelegt
  oder geändert und der Istzustand ist überprüfbar.
- **Boundary:** Given ein bereits konformes Objekt, when derselbe Auftrag wiederholt wird, then erfolgt kein
  unnötiger Schreibzugriff; nicht verwaltete Angaben bleiben unverändert.
- **Negative:** Given eine unzulässige Zielvorgabe, when sie geprüft wird, then gilt: Eine nicht freigegebene Kategorie
  all oder fremde Regel wird abgelehnt.

**Out-of-Scope:** Physisches Löschen; Dienstkatalog siehe LH-FA-17.

### LH-FA-12 — Provisionierung von Sudo-Regeln

**Beschreibung:** Freigegebene Sudo-Regeln werden angelegt und abgeglichen. Verwaltete Angaben: Benutzer, Gruppen,
Hosts, erlaubte und verbotene Kommandos, RunAs und Optionen.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine freigegebene Zielvorgabe, when apply ausgeführt wird, then wird das Objekt angelegt
  oder geändert und der Istzustand ist überprüfbar.
- **Boundary:** Given ein bereits konformes Objekt, when derselbe Auftrag wiederholt wird, then erfolgt kein
  unnötiger Schreibzugriff; nicht verwaltete Angaben bleiben unverändert.
- **Negative:** Given eine unzulässige Zielvorgabe, when sie geprüft wird, then gilt: Eine nicht freigegebene RunAs-
  oder Kommandoausweitung wird abgelehnt.

**Out-of-Scope:** Physisches Löschen; Kommandokatalog siehe LH-FA-18.

### LH-FA-13 — Provisionierung von Hosts

**Beschreibung:** Freigegebene Hosts werden angelegt und abgeglichen. Verwaltete Angaben: FQDN, erlaubte Attribute und
direkte Hostgruppenmitgliedschaften.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine freigegebene Zielvorgabe, when apply ausgeführt wird, then wird das Objekt angelegt
  oder geändert und der Istzustand ist überprüfbar.
- **Boundary:** Given ein bereits konformes Objekt, when derselbe Auftrag wiederholt wird, then erfolgt kein
  unnötiger Schreibzugriff; nicht verwaltete Angaben bleiben unverändert.
- **Negative:** Given eine unzulässige Zielvorgabe, when sie geprüft wird, then gilt: Ein fremder Host mit gleicher FQDN
  wird nicht übernommen.

**Out-of-Scope:** Host-Enrolment, DNS-Verwaltung und Keytab-Ausgabe; physisches Löschen.

### LH-FA-14 — Provisionierung von Kerberos-Service-Principals

**Beschreibung:** Freigegebene Kerberos-Service-Principals werden angelegt und abgeglichen. Verwaltete Angaben:
Dienstname, Hostbezug, Realm und erlaubte Metadaten.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine freigegebene Zielvorgabe, when apply ausgeführt wird, then wird das Objekt angelegt
  oder geändert und der Istzustand ist überprüfbar.
- **Boundary:** Given ein bereits konformes Objekt, when derselbe Auftrag wiederholt wird, then erfolgt kein
  unnötiger Schreibzugriff; nicht verwaltete Angaben bleiben unverändert.
- **Negative:** Given eine unzulässige Zielvorgabe, when sie geprüft wird, then gilt: Ein fremder Realm oder nicht
  freigegebener Hostbezug wird abgelehnt.

**Out-of-Scope:** Keytab-Ausgabe, Schlüsselrotation und Zertifikatsverwaltung; physisches Löschen.

### LH-FA-15 — Benutzergruppen

**Beschreibung:** Gruppenanlage und erlaubte Metadaten für `group`.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Vorgabe, when apply ausgeführt wird, then ist der Sollzustand verifizierbar.
- **Boundary:** Given konformes Objekt, when erneut abgeglichen wird, then erfolgt kein Schreibzugriff.
- **Negative:** Given administrative und automatische Gruppen, when die Schutzprüfung erfolgt, then wird die Änderung
  abgelehnt.

**Out-of-Scope:** Physisches Löschen; nicht ausdrücklich freigegebene Rechte und Referenzen.

### LH-FA-16 — Hostgruppen

**Beschreibung:** Anlage und direkte Hostmitgliedschaften für `hostgroup`.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Vorgabe, when apply ausgeführt wird, then ist der Sollzustand verifizierbar.
- **Boundary:** Given konformes Objekt, when erneut abgeglichen wird, then erfolgt kein Schreibzugriff.
- **Negative:** Given fremde Hosts und verschachtelte Gruppen, when die Schutzprüfung erfolgt, then wird die Änderung
  abgelehnt.

**Out-of-Scope:** Physisches Löschen; nicht ausdrücklich freigegebene Rechte und Referenzen.

### LH-FA-17 — HBAC-Dienstkatalog

**Beschreibung:** Dienstdefinitionen und direkte Dienstgruppenmitgliedschaften für `hbacsvc, hbacsvcgroup`.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Vorgabe, when apply ausgeführt wird, then ist der Sollzustand verifizierbar.
- **Boundary:** Given konformes Objekt, when erneut abgeglichen wird, then erfolgt kein Schreibzugriff.
- **Negative:** Given nicht freigegebene Dienste, when die Schutzprüfung erfolgt, then wird die Änderung abgelehnt.

**Out-of-Scope:** Physisches Löschen; nicht ausdrücklich freigegebene Rechte und Referenzen.

### LH-FA-18 — Sudo-Kommandokatalog

**Beschreibung:** Kommandodefinitionen und direkte Kommandogruppenmitgliedschaften für `sudocmd, sudocmdgroup`.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Vorgabe, when apply ausgeführt wird, then ist der Sollzustand verifizierbar.
- **Boundary:** Given konformes Objekt, when erneut abgeglichen wird, then erfolgt kein Schreibzugriff.
- **Negative:** Given Wildcards und nicht freigegebene Kommandos, when die Schutzprüfung erfolgt, then wird die Änderung
  abgelehnt.

**Out-of-Scope:** Physisches Löschen; nicht ausdrücklich freigegebene Rechte und Referenzen.

### LH-FA-19 — Netzwerkgruppen

**Beschreibung:** Netzwerkgruppen und explizite Mitgliedschaften für `netgroup`.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Vorgabe, when apply ausgeführt wird, then ist der Sollzustand verifizierbar.
- **Boundary:** Given konformes Objekt, when erneut abgeglichen wird, then erfolgt kein Schreibzugriff.
- **Negative:** Given implizite oder transitive Rechteausweitung, when die Schutzprüfung erfolgt, then wird die Änderung
  abgelehnt.

**Out-of-Scope:** Physisches Löschen; nicht ausdrücklich freigegebene Rechte und Referenzen.

### LH-FA-20 — Administrative Rollen

**Beschreibung:** Rollen und explizite Zuordnung vorhandener Privilegien sowie
Benutzer, Gruppen, Hosts und Hostgruppen für `role`.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Vorgabe, when apply ausgeführt wird, then ist der Sollzustand verifizierbar.
- **Boundary:** Given konformes Objekt, when erneut abgeglichen wird, then erfolgt kein Schreibzugriff.
- **Negative:** Given Selbstprivilegierung und geschützte Rollen, when die Schutzprüfung erfolgt, then wird die Änderung
  abgelehnt.

**Out-of-Scope:** Physisches Löschen; nicht ausdrücklich freigegebene Rechte und Referenzen.

### LH-FA-21 — Administrative Privilegien

**Beschreibung:** Privilegien und explizite Zuordnung vorhandener Permissions für `privilege`.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Vorgabe, when apply ausgeführt wird, then ist der Sollzustand verifizierbar.
- **Boundary:** Given konformes Objekt, when erneut abgeglichen wird, then erfolgt kein Schreibzugriff.
- **Negative:** Given nicht freigegebene Rechteausweitung, when die Schutzprüfung erfolgt, then wird die Änderung
  abgelehnt.

**Out-of-Scope:** Physisches Löschen; nicht ausdrücklich freigegebene Rechte und Referenzen.

### LH-FA-22 — Administrative Permissions

**Beschreibung:** Anlage und kontrollierte Änderung delegierter Rechte für `permission`.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Vorgabe, when apply ausgeführt wird, then ist der Sollzustand verifizierbar.
- **Boundary:** Given konformes Objekt, when erneut abgeglichen wird, then erfolgt kein Schreibzugriff.
- **Negative:** Given globale Rechte, Schlüsselzugriff und Selbstprivilegierung, when die Schutzprüfung erfolgt, then
  wird die Änderung abgelehnt.

**Out-of-Scope:** Physisches Löschen; nicht ausdrücklich freigegebene Rechte und Referenzen.

## 4. Nichtfunktionale Anforderungen und Randbedingungen



### LH-QA-01 — Sicherheit

**Anforderung:** TLS mit Hostprüfung; delegierte Rechte, keine globalen Admin-Zugangsdaten.

**Nachweis:** Negativtests für Zertifikat, fremde Gegenstelle und geschützte Objekte.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Bestände.

**Nachweis:** Grenztests; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Ziel-Port-Contract-Testkit verwenden.

**Nachweis:** Alle anwendbaren TGT-CT-Fälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbare FreeIPA-Testinstanz mit synthetischen Konten.

**Nachweis:** Anlage, Sperre, Gruppen, Rechte und Wiederholung gegen echte Instanz prüfen.

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Rechte, Versionen, Grenzen und Wiederanlauf dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung.

**Nachweis:** Abhängigkeitsprüfung.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen; FreeIPA separat betreiben.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten und Testimages.

### LH-RB-03 — Schnittstelle

**Anforderung:** Native JSON-RPC-API als Kandidat; keine direkten LDAP-Schreibzugriffe.

**Nachweis:** API-Vertrag und unterstützte Version vor Freigabe bestätigen.



## 5. Globale Out-of-Scope-Punkte



Trusts, DNS, Passwortverwaltung, physisches Löschen, Keytab-Ausgabe und
Quelladapter.

## 6. Glossar



- **FreeIPA:** Identitäts- und Zugriffsverwaltung für Linux.
- **ProvisioningTarget:** Öffentlicher Driven Port von Open IAM.
- **uid:** Loginname; nicht zwingend dauerhafte Identität.
- **ipaUniqueID:** Kandidat für stabile Objektkennung.
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Zuordnungen.

## 7. Historie

<!--
Regeln dieser Sektion: Ab Status `Accepted` ist **jede** Änderung an diesem
Dokument eine Vertragsänderung — auch das **Hinzufügen** einer neuen
Anforderung. Sie entsteht **nur** aus einem Change Request, nie aus einem
ADR oder Slice. Fußabdruck pro angenommenem CR: Version-Bump oben plus eine
Zeile hier, mit dem CR unter „Verweis" (Baseline-Regelwerk
`grundlagen-source-precedence.md` §Spec-Stratifizierung).

**Einzige Ausnahme: die Tatsachenberichtigung** — eine Stelle, die etwas anderes
behauptete, als vereinbart war. Sie braucht keinen Change Request, wenn sie hier
**als solche ausgewiesen** ist und keine Aussage einer Anforderung berührt;
„Verweis" trägt dann `—`. Wer eine Sinn-Änderung so etikettiert, hat die
Trennung von Entscheidung und Umsetzung verloren.

Sind Auftraggeber und Entwickler **dieselbe Person**, fehlt nur die
Ticket-Form, nicht der Vorgang. Dann trägt der **Commit** die Trennung: Die
Änderung an dieser Datei liegt in einem eigenen Commit, **vor** dem Slice, der
sie umsetzt — und „Verweis" nennt diesen Vorgang statt eines Tickets.

**Auch hier gilt die Decken-Regel:** keine ADR, kein Slice, kein Carveout,
keine Welle, kein Verweis auf `specification.md` oder `architecture.md` — in
keiner Spalte. Kein Spec-Stratum nimmt seine Historie davon aus. Die Spalte
„Verweis" trägt den **externen** CR; der steht außerhalb des Repos und damit
außerhalb der Referenz-Richtung. Wer im Repo bemerkt hat, dass eine Änderung
nötig wird, hält das auf seiner Seite fest — etwa in der Closure-Notiz des
Slice (Baseline-Regelwerk `modul-03-spec.md`
§Ziel-Form: Akzeptanzkriterium).
-->

Vor Accepted keine Historienzeile.
