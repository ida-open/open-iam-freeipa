# Open IAM FreeIPA Adapter

**Sprache:** [English](README.md)

**Projektstatus:** Spezifikationsphase (Draft). Noch keine lauffähige Adapterimplementierung.

## Was ist Open IAM FreeIPA Adapter?

Open IAM FreeIPA Adapter ist eine geplante, eigenständig veröffentlichbare Erweiterung für
[Open IAM](https://github.com/ida-open/open-iam). Sie soll Benutzerkonten und direkte
Gruppenmitgliedschaften sowie HBAC-Regeln, Sudo-Regeln, Hosts und Kerberos-Service-Principals in
[FreeIPA](https://www.freeipa.org/) provisionieren. Die Bibliothek soll den öffentlichen Zielvertrag
`ProvisioningTarget` implementieren, ohne eigene Runtime oder Datenbank und ohne Änderungen am Open-IAM-Kern.

## Was kann ich heute tun?

- Die Entwürfe [Lastenheft](spec/lastenheft.md), [Spezifikation](spec/specification.md) und [Architektur](spec/architecture.md) prüfen.
- Die vorhandenen Harness-Werkzeuge über das Root-Makefile aufrufen.

```bash
make help
make gates
```

Eine lauffähige Implementierung, eine reale FreeIPA-Testinstanz und veröffentlichte Artefakte sind noch nicht
nachgewiesen.

## Warum Open IAM FreeIPA Adapter?

FreeIPA verwaltet Linux-Konten, Hosts, Kerberos-Dienste und Zugriffsrichtlinien. Open IAM soll freigegebene
Sollzustände automatisiert umsetzen und verifizieren. Eigenständige Releases entkoppeln den Connector vom Kern.

## Kerngedanke

Open IAM bestimmt Sollzustand, Freigaben, Übernahme und Verifikation. Der Adapter soll ausschließlich die
freigegebene Zielvorgabe umsetzen und den Istzustand zurückmelden.

```mermaid
flowchart LR
    I[Open IAM] -->|ProvisioningTarget| A[FreeIPA Adapter]
    A -->|HTTPS JSON-RPC| F[FreeIPA]
    F -->|Istzustand| A
    A -->|Ergebnis| I
```

Der initiale fachliche Lieferumfang umfasst alle 15 Objektklassen: `user`, `group`, `host`, `hostgroup`, `service`,
`hbacrule`, `hbacsvc`, `hbacsvcgroup`, `sudorule`, `sudocmd`, `sudocmdgroup`, `netgroup`, `role`, `privilege` und
`permission`. Administrative Delegation ist gleichrangiger Bestandteil des Provisionings. Eine Freigabe ist erst
nach Nachweis der Port-Kompatibilität, Schutzgrenzen und effektiven Rechte aller Klassen vorgesehen.

Physisches Löschen, Passwortvergabe, Host-Enrolment und Keytab-Ausgabe gehören nicht zum Umfang.

## Was macht es vertrauenswürdig?

- **Prozess:** [AGENTS.md](AGENTS.md) (Hard Rules), [Harness](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [Lastenheft](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien), [Spezifikation](spec/specification.md) und [Architektur](spec/architecture.md).
- **Gates:** `make gates` bindet `environment-check`, `baseline-verify` und `docs-check-host` ein. Adapterspezifische Code- und Test-Gates stehen noch aus.
- **Auditierbarkeit:** Entscheidungen sind in [docs/plan/adr/](docs/plan/adr/) vorgesehen, Planung in [docs/plan/planning/](docs/plan/planning/). Die ADR-Ablage ist noch leer; die [Roadmap](docs/plan/planning/in-progress/roadmap.md) dient als Einstieg in die weitere Planung.
- **Testbarkeit:** Port-Contract-Tests, HTTP-Testdoubles und Integrationstests gegen eine reale FreeIPA-Instanz sind geplant.
- **Lizenz:** Das Repository steht unter der [MIT-Lizenz](LICENSE). FreeIPA bleibt ein separat betreibbares System.
- **Schnittstelle:** Die native JSON-RPC-API ist als Schnittstelle vorgesehen; direkte LDAP-Schreibzugriffe sind ausgeschlossen.

API-Referenz: <https://freeipa.readthedocs.io/en/latest/api/commands.html>.
