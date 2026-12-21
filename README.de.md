# Open IAM FreeIPA Adapter

**Projektstatus:** Spezifikationsphase (Draft).

<!--
**Rolle:** Rang 6 der Source Precedence — verweist auf die kanonischen
Quellen, dupliziert sie nicht. Regeln: Baseline-Regelwerk
`modul-02-harness-bootstrap.md` §Ziel-Form: Projekt-README.
Hinweis: Die repo-lokale Source Precedence in harness/README.md führt die Projekt-README auf Rang 7.
-->

## Was ist Open IAM FreeIPA Adapter?



Geplante eigenständige Erweiterung für [Open IAM](https://github.com/ida-open/open-iam), die Benutzerkonten und direkte
Gruppenmitgliedschaften sowie HBAC-Regeln, Sudo-Regeln, Hosts und Kerberos-Service-Principals in
[FreeIPA](https://www.freeipa.org/) provisioniert. Die Bibliothek implementiert
ProvisioningTarget; keine eigene Runtime.

## Was kann ich heute tun?

<!--
Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.
-->

Die Entwürfe [Lastenheft](spec/lastenheft.md), [Specification](spec/specification.md) und
[Architecture](spec/architecture.md) prüfen. Eine lauffähige Implementierung, reale Testinstanz und veröffentlichte
Artefakte sind noch nicht nachgewiesen.

## Warum Open IAM FreeIPA Adapter?



FreeIPA verwaltet Linux-Konten, Hosts, Kerberos-Dienste und Zugriffsrichtlinien. Open IAM soll freigegebene Sollzustände
automatisiert umsetzen und
verifizieren. Eigenständige Releases entkoppeln den Connector vom Kern.

## Kerngedanke



```mermaid
flowchart LR
    I[Open IAM] -->|ProvisioningTarget| A[FreeIPA Adapter]
    A -->|HTTPS JSON-RPC| F[FreeIPA]
    F -->|Istzustand| A
    A -->|Ergebnis| I
```

Initialer fachlicher Lieferumfang: alle 15 Objektklassen — user, group, host, hostgroup, service,
hbacrule, hbacsvc, hbacsvcgroup, sudorule, sudocmd, sudocmdgroup, netgroup, role, privilege und permission.
Administrative Delegation ist gleichrangiger Bestandteil des Provisionings.
Freigabe erst nach Nachweis der Port-Kompatibilität, Schutzgrenzen und effektiven Rechte aller Klassen.
Kein physisches Löschen, keine Passwortvergabe, kein Host-Enrolment und keine Keytab-Ausgabe.

## Was macht es vertrauenswürdig?

<!--
Gates: welche Sensors laufen — nur existierende nennen; halluzinierte
Gates sind die häufigste Form von Harness-Lüge, Baseline-Regelwerk
`modul-13-quality-gates.md`.
-->

Verträge mit LH-, SPEC- und ARC-Kennungen; geplante Port-Contract-Tests, HTTP-Testdoubles und reale FreeIPA-Tests.
MIT-Lizenz für den eigenständigen Adapter vorgesehen. Harness-Gates und Repository-Struktur sind noch zu prüfen.

API-Referenz: <https://freeipa.readthedocs.io/en/latest/api/commands.html>.
