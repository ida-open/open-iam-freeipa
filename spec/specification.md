# Specification — Open IAM FreeIPA Adapter

**Status:** Draft — technische Kandidaten, keine bestätigte Produktabnahme.



## 1. Algorithmen und Datenflüsse

<!--
Regeln dieser Sektion: Tatsächlicher Code gehört in `src/`, nicht hierher.
ID-Schema `<PREFIX>-FA-<NN>.<Buchstabe>` für Verfeinerungen einzelner
Lastenheft-IDs (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Was **keine** einzelne Lastenheft-ID verfeinert,
trägt eine `SPEC-<NNN>` — siehe §2 bis §7.
-->

### LH-FA-01.a — Einbindung als Provisionierungsziel

`targetType = freeipa` ist ein Entwurf. Die Komposition registriert den Adapter über den öffentlichen Port. Keine
interne Kernabhängigkeit.

### LH-FA-02.a — Betreiberbindung und Zugang

Je Versuch TargetAccess und SecretProvider verwenden. HTTPS-Gegenstelle nach SPEC-357 Nr. 5 prüfen. Kandidat: POST
/ipa/session/login_password mit delegiertem Benutzer; Cookie nur je Bindung und Versuch. Kerberos/SPNEGO als Alternative
prüfen. Keine Redirects zu fremden Hosts.

### LH-FA-03.a — Abbildungsprüfung

checkMapping ist rein. Klassen und Zuordnungen nach SPEC-027 bis SPEC-030 prüfen.
Feldpfade ohne Werte melden.
accountDisable je unterstützter Identitätsklasse prüfen; accountDelete=false; identityOnMultiUserClass gemäß
tatsächlicher Identitätsabbildung.
delayedVisibility erst nach Replikationstest
festlegen. identifyingFields enthält die klassenspezifischen Kennungsfelder; writtenFields gemäß SPEC-509 prüfen. Keine
frei konfigurierbaren RPC-Methoden.

### LH-FA-04.a — Istzustand und Kontenidentifikation

readState sucht gemäß SPEC-450 nach externalId/stableId, vorgewählter Kennung, dann matchValue. uid als externalId und
ipaUniqueID als stableId sind Kandidaten. Bei abweichender stabiler Kennung niemals fremdes Konto ändern. Alle Treffer
der ersten erfolgreichen Suche liefern; bei Fehler matches leer. Differenzen nur für verlangte Felder und direkte
Zuordnungen innerhalb der Positivliste. Klassenabhängige Suche nach LH-FA-11.a bis LH-FA-22.a. user_show/user_find;
stabile Suche und Rechte nachweisen.

### LH-FA-05.a — Kontenanlage und Attributpflege

Vor Anlage Eigentums- und Erstellungsnachweis nach SPEC-450 Nr. 6 prüfen. uid vorwählen, CreationProof vor Schreibaufruf
aufzeichnen, sofern Kernvertrag dies verlangt. user_add mit Pflichtfeldern; user_mod nur erlaubte Attribute und
explizite Entfernung. Fehlende Attribute nicht ändern. Kein Passwort oder zufälliges Passwort anfordern. UID/GID-Vergabe
durch IPA. recordDelivered nach bestätigtem Ergebnis gemäß Kernvertrag. Anlage ohne Anmeldegeheimnis und Wiederanlauf
nach Timeout real testen.

### LH-FA-06.a — Aktivierung und Deaktivierung

user_disable und user_enable nur bei gefordertem Zustandswechsel. nsaccountlock als Zustandskandidat. Deaktivierung ist
keine Garantie für sofortige Ungültigkeit bestehender Kerberos-Tickets. DELETED nicht unterstützen; keine
user_del-Aufrufe. runDate ignorieren gemäß SPEC-450.

### LH-FA-07.a — Gruppenzuordnungen

group_show/group_find zur Prüfung vorhandener Gruppen; group_add_member und group_remove_member nur für direkte
Benutzerzuordnung. Fehlende assignments bedeutet keine Änderung, leere Liste entzieht nur verwaltete Gruppen. sameGrant
vergleicht Art, Name und qualifier gemäß bestätigter IPA-Namenssemantik. Gruppen mit administrativen oder indirekt
privilegierten Rechten ausschließen; serverseitige Delegation nachweisen. Automatische Standard- und Privatgruppen nicht
verwalten.

### LH-FA-08.a — Bestandsaufnahme

user_find für aktive und deaktivierte reguläre Konten; staged/preserved und Trust-Konten außerhalb des initialen Scopes.
truncated oder fehlende Leserechte sind Fehler. Keine angenommene serverseitige Pagination: vollständige begrenzte
Abfrage und deterministische lokale Seiten sind Kandidat. Cursor bindungsgebunden, keine personenbezogenen
Klartextdaten; Konsistenz zwischen Seiten vor Freigabe nachweisen. Keine erfolgreiche Teilmenge.

### LH-FA-09.a — Sichere Auftragsausführung

Vor jedem fachlichen Schreiben beforeWrite prüfen; lockShared für gemeinsam veränderte Gruppen und Regeln gemäß SPEC-450
Nr. 6 g).
STOP beendet weitere Schritte. allowedChanges und Reihenfolge der Entzüge gemäß Kernvertrag einhalten. Bei unbekanntem
Ausgang kein automatisches Wiederholen des Schreibens; erneuter Istabgleich durch Framework. Keine eigene Transaktion
über RPC-Aufrufe behaupten.

### LH-FA-10.a — Fehler und Schutzgrenzen

HTTP-Erfolg allein genügt nicht: JSON-RPC error und fehlgeschlagene Mitgliedsoperationen prüfen. Schutz von admin,
Connector-Identität, administrativen Konten und Gruppen erzwingen; bei nicht belegbarer Schutzklassifikation keine
Änderung. Fehlerklassen und rejectedRevocations gemäß SPEC-450; keine Rohantworten in Logs.

### LH-FA-11.a — HBAC-Regeln

Kandidaten: hbacrule_find/show/add/mod/enable/disable sowie add/remove_user, add/remove_host und
add/remove_service mit Präfix hbacrule_. Referenzen nur auf vorhandene freigegebene Objekte. Kategorien all
und Wechselwirkungen mit bestehenden Regeln prüfen; keine Änderung von allow_all. Neue Regeln bis zur
vollständigen Prüfung deaktiviert halten; falls dies nicht sicher möglich ist, Anlage ablehnen. Aktivierung zuletzt.

### LH-FA-12.a — Sudo-Regeln

Kandidaten: sudorule_find/show/add/mod/enable/disable und die dokumentierten sudorule_add/remove-Operationen
für Benutzer, Hosts, erlaubte/verbotene Kommandos, RunAs und Optionen. Nur freigegebene Referenzen und Optionen.
Keine implizite Erweiterung auf all, keine unkontrollierten Wildcards oder externen Benutzer. Neue Regeln bis zur
vollständigen Prüfung deaktiviert halten; andernfalls Anlage ablehnen. Aktivierung zuletzt.

### LH-FA-13.a — Hosts

Kandidaten: host_find/show/add/mod und hostgroup_add_member/remove_member. FQDN als externe Kennung;
ipaUniqueID als stabile Kennung prüfen. Kein force, keine implizite DNS-Änderung, kein OTP oder Keytab-Abruf.
Host-Deaktivierung kann Schlüsselmaterial betreffen und ist nicht mit reversibler Kontosperre gleichzusetzen.
DISABLED für Hosts erst nach bestätigter Semantik und Port-Kompatibilität unterstützen; sonst Mapping ablehnen.

### LH-FA-14.a — Kerberos-Service-Principals

Kandidaten: service_find/show/add/mod. Kanonischer Principal service/FQDN@REALM als externe Kennung;
stabile Kennung prüfen. Nur freigegebene vorhandene Hosts und Realm; keine implizite Hostanlage, kein force.
Keine Schlüsselgenerierung, Keytab-Ausgabe oder Rotation durch den Adapter. service_disable kann Schlüssel
entziehen; Zustandsabbildung erst nach Prüfung wie bei Hosts. Delegation von Schlüsselzugriffen ist ausgeschlossen.

### LH-FA-15.a — Benutzergruppen

Gruppenanlage und erlaubte Metadaten. RPC-Kandidaten: group_find/show/add/mod.
Nur dokumentierte klassenspezifische Mitgliedsoperationen; keine generischen LDAP-Attributschreibwege.
Schutzgrenze: administrative und automatische Gruppen.
Kennung, Eigentumsnachweis, Pflichtfelder und effektive Rechte vor Freigabe real nachweisen.

### LH-FA-16.a — Hostgruppen

Anlage und direkte Hostmitgliedschaften. RPC-Kandidaten: hostgroup_find/show/add/mod.
Nur dokumentierte klassenspezifische Mitgliedsoperationen; keine generischen LDAP-Attributschreibwege.
Schutzgrenze: fremde Hosts und verschachtelte Gruppen.
Kennung, Eigentumsnachweis, Pflichtfelder und effektive Rechte vor Freigabe real nachweisen.

### LH-FA-17.a — HBAC-Dienstkatalog

Dienstdefinitionen und direkte Dienstgruppenmitgliedschaften. RPC-Kandidaten: hbacsvc_find/show/add/mod,
hbacsvcgroup_find/show/add/mod.
Nur dokumentierte klassenspezifische Mitgliedsoperationen; keine generischen LDAP-Attributschreibwege.
Schutzgrenze: nicht freigegebene Dienste.
Kennung, Eigentumsnachweis, Pflichtfelder und effektive Rechte vor Freigabe real nachweisen.

### LH-FA-18.a — Sudo-Kommandokatalog

Kommandodefinitionen und direkte Kommandogruppenmitgliedschaften. RPC-Kandidaten: sudocmd_find/show/add/mod,
sudocmdgroup_find/show/add/mod.
Nur dokumentierte klassenspezifische Mitgliedsoperationen; keine generischen LDAP-Attributschreibwege.
Schutzgrenze: Wildcards und nicht freigegebene Kommandos.
Kennung, Eigentumsnachweis, Pflichtfelder und effektive Rechte vor Freigabe real nachweisen.

### LH-FA-19.a — Netzwerkgruppen

Netzwerkgruppen und explizite Mitgliedschaften. RPC-Kandidaten: netgroup_find/show/add/mod.
Nur dokumentierte klassenspezifische Mitgliedsoperationen; keine generischen LDAP-Attributschreibwege.
Schutzgrenze: implizite oder transitive Rechteausweitung.
Kennung, Eigentumsnachweis, Pflichtfelder und effektive Rechte vor Freigabe real nachweisen.

### LH-FA-20.a — Administrative Rollen

Rollen und Zuordnung von Privilegien und Mitgliedern. RPC-Kandidaten: role_find/show/add/mod,
role_add_member, role_remove_member, role_add_privilege, role_remove_privilege.
Die Zuordnung einer Rolle aus Benutzersicht und die Mitgliedschaft aus Rollensicht dürfen nicht
durch unabhängige Sollzustände gleichzeitig verwaltet werden.
Nur dokumentierte klassenspezifische Mitgliedsoperationen; keine generischen LDAP-Attributschreibwege.
Schutzgrenze: Selbstprivilegierung und geschützte Rollen.
Kennung, Eigentumsnachweis, Pflichtfelder und effektive Rechte vor Freigabe real nachweisen.

### LH-FA-21.a — Administrative Privilegien

Privilegien und explizite Zuordnung vorhandener Permissions. RPC-Kandidaten: privilege_find/show/add/mod,
privilege_add_permission, privilege_remove_permission.
Nur dokumentierte klassenspezifische Mitgliedsoperationen; keine generischen LDAP-Attributschreibwege.
Schutzgrenze: nicht freigegebene Rechteausweitung.
Kennung, Eigentumsnachweis, Pflichtfelder und effektive Rechte vor Freigabe real nachweisen.

### LH-FA-22.a — Administrative Permissions

Anlage und kontrollierte Änderung delegierter Rechte. RPC-Kandidaten: permission_find/show/add/mod.
Nur dokumentierte klassenspezifische Mitgliedsoperationen; keine generischen LDAP-Attributschreibwege.
Schutzgrenze: globale Rechte, Schlüsselzugriff und Selbstprivilegierung.
Kennung, Eigentumsnachweis, Pflichtfelder und effektive Rechte vor Freigabe real nachweisen.

Klassenübergreifend: Objektklassen, TargetGrant-Arten, Scope, Identifikationsfelder, writtenFields und
Eigentumsnachweis gegen SPEC-450/452 bestätigen. Keine Umdeutung von Hosts oder Regeln zu Benutzerkonten.
listAccounts bleibt auf den Kontenvertrag begrenzt; eine zusätzliche Objektinventarisierung ist nur über einen
bereits veröffentlichten passenden Port zulässig. Fehlende Port-Fähigkeiten sind Freigabeblocker.
Vor jedem Schreiben Referenzen, Schutzgrenzen, allowedChanges, beforeWrite und erforderliche lockShared prüfen.
Teilweise erfolgreiche Regeländerungen sind kein Erfolg; unbekannten Ausgang durch erneuten Istabgleich klären.
E2E: Anlage, Änderung, Wiederholung, Fremdobjekt, Entzug, STOP, Timeout und Rechteprüfung je neuer Klasse.
Für HBAC und Sudo zusätzlich effektive Zugriffsentscheidungen mit positiven und negativen Gegenproben prüfen.

## 2. Datenstrukturen und Schemas

<!--
Regeln dieser Sektion: Jede Struktur trägt eine `SPEC-<NNN>` — eine Adresse,
keine Anforderung (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Gezählt wird fortlaufend je Datei, nicht je Sektion
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe).
-->

### SPEC-001 — Zielbindung

TargetRef und TargetAccess unverändert aus open-iam-api. Einstellungen: Realm, freigegebener HTTPS-Endpunkt,
Geheimnisreferenz und Zielscope. Konkrete Schlüssel und zulässige Scope-Semantik vor Freigabe festlegen.

### SPEC-002 — Feldkatalog (Kandidaten)

| Feld                  | Bedeutung                                                     |
| --------------------- | ------------------------------------------------------------- |
| uid                   | Login, identifizierend, keine Umbenennung im initialen Umfang |
| ipauniqueid           | Stabile Kennung, nur lesend                                   |
| givenname, sn, cn     | Namen                                                         |
| mail, telephonenumber | Kontaktattribute                                              |
| nsaccountlock         | Zustand, nur über Zustandsoperationen ändern                  |

Keine generischen setattr/addattr/delattr aus Mapping übernehmen. Typen, Mehrwertigkeit und Löschsemantik prüfen.

### SPEC-003 — Zielvertrag

ProvisioningTarget, TargetObject, TargetState, ApplySession, ProvisioningResult, AccountPage und TargetGrant
werden nicht lokal neu definiert. SPEC-450 und SPEC-363 sind maßgeblich.

### SPEC-004 — RPC-Vertrag

POST /ipa/session/json mit method, params (Argumentliste und Optionsobjekt), id und bestätigter API-Version.
Antwort-ID, result, error und methodenspezifische Teilergebnisse prüfen. Cookie und Referer gemäß IPA-Vertrag.
Authentifizierung und API-Version sind vor Freigabe gegen echte Instanz zu bestätigen.

## 3. Defaults und Konstanten

<!--
Regeln dieser Sektion: Die ADR, die einen Wert festlegt, deklariert das
aufwärts in ihrem `Schärft:`-Feld — kein ADR-Rückzeiger hier
(Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).
Die `SPEC-<NNN>` ist das, was ihr `Schärft:`-Feld **benennt**; ohne sie kann
eine ADR nur den ganzen Abschnitt nennen. Der Link zeigt weiter auf die
Sektion — Kennungen in Tabellenzellen haben keinen eigenen Anker, und kein
Sensor bemerkt, wenn eine umbenannt wird.
-->

| ID       | Konstante          | Entwurfswert              |
| -------- | ------------------ | ------------------------- |
| SPEC-005 | CONNECT_TIMEOUT    | 10 s                      |
| SPEC-006 | REQUEST_TIMEOUT    | 30 s                      |
| SPEC-007 | READ_RETRIES       | 2                         |
| SPEC-008 | WRITE_RETRIES      | 0 bei unbekanntem Ausgang |
| SPEC-009 | MAX_RESPONSE_BYTES | Offen                     |
| SPEC-010 | MAX_ACCOUNTS       | Offen                     |
| SPEC-011 | TOTAL_BUDGET       | Offen                     |

Grenzwerte sind vor Accepted zu bestätigen. Keine unbegrenzte Suche oder Antwortverarbeitung.

## 4. Fehler-Codes und Logging-Felder

<!--
Regeln dieser Sektion: Der Fehler-Code ist ein Laufzeit-Symbol, die
`SPEC-<NNN>` benennt die *Festlegung* darüber — beide stehen nebeneinander,
sonst hätte eine ADR, die die Fehlerbehandlung schärft, kein Ziel
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).
-->

| ID       | Fehlerklasse    | Fall                                                             |
| -------- | --------------- | ---------------------------------------------------------------- |
| SPEC-012 | RETRYABLE       | Vorübergehender Fehler mit sicher bekanntem Nichtschreiben       |
| SPEC-013 | OUTCOME_UNKNOWN | Schreibaufruf möglicherweise ausgeführt                          |
| SPEC-014 | PERMANENT       | Ungültige Abbildung, Rechte oder Schutzgrenze                    |
| SPEC-015 | AMBIGUOUS       | Mehrdeutigkeit im apply; readState liefert Treffer gemäß Vertrag |

SPEC-016: reasonCode und retryAfter aus bestätigtem Kernvertrag; keine neuen Codes erfinden.

SPEC-017: Logging nur correlationId, Zieltyp, bereinigte Fehlerklasse, Dauer und aggregierte Anzahl.
Keine Cookies, Geheimnisse, RPC-Rohdaten, Benutzernamen oder Gruppenwerte.

## 5. Metriken und Tracing-Felder

<!--
Regeln dieser Sektion: verbindliche OTel-Felder pro Span
(Baseline-Regelwerk `modul-15-observability.md`).
-->

SPEC-018: Dauer und Anzahl der RPC-Aufrufe, Fehler und Auftragsausgänge.

SPEC-019: Tracing nur mit Zieltyp, Operation und Fehlerklasse; keine hochkardinalen Personenattribute.

## 6. Externe Verträge



| ID       | Vertrag           | Quelle                                                          |
| -------- | ----------------- | --------------------------------------------------------------- |
| SPEC-020 | Open IAM          | SPEC-450, SPEC-452, SPEC-363, SPEC-509                          |
| SPEC-021 | FreeIPA API       | <https://freeipa.readthedocs.io/en/latest/api/commands.html>    |
| SPEC-022 | API-Nutzung       | <https://freeipa.readthedocs.io/en/stable/api/basic_usage.html> |
| SPEC-023 | Sitzungsbeispiele | <https://www.freeipa.org/page/API_Examples>                     |

Open-IAM- und FreeIPA-Version, API-Version, stabile Kennung, Rechte, Replikationsverhalten, Suchlimits und
Anlage-/Wiederanlaufnachweis sind Freigabeblocker. Der Hersteller empfiehlt für die API Python; direkter JSON-RPC
ist ein zu validierender Integrationsentwurf, kein bereits getesteter Vertrag.

## 7. Festlegungen der Harness-Werkzeuge

<!--
Regeln dieser Sektion: was ein Gate, ein Prüfer, ein Hook prüft und wie er an
seinen Randformen entscheidet. Setzt das Werkzeug genau eine Anforderung durch,
steht die Festlegung als deren Verfeinerung in §1, nicht hier. Eine Randform, die nach `Accepted` der Gate-ADR
auftaucht, wird dort fortgeschrieben, wo die Festlegung des Werkzeugs steht; womit das Werkzeug selbst gedeckt ist,
steht nicht hier, sondern bei ihm (Baseline-Regelwerk
`grundlagen-referenz-richtung.md` §Spec-Straten).
-->

SPEC-024: Alle anwendbaren TGT-CT-Fälle aus dem Open-IAM-Testkit.

SPEC-025: HTTP-Testdoubles für Fehler und Teilerfolg; reale FreeIPA-Instanz für Rechte, Konten, Gruppen, Regeln, Hosts
und Services.

SPEC-026: Containerimage und Version fixieren; DNS, FQDN, Zeit, TLS und systemd/cgroups im CI nachweisen.
Keine existierenden Make-Targets behaupten, solange das Zielrepository nicht geprüft ist.

### SPEC-027 — Objektklassen und Kennungen (Entwurf)

| objectClass  | Externe Kennung       | Mehrnutzerklasse (Kandidat) |
| ------------ | --------------------- | --------------------------- |
| user         | uid                   | Nein                        |
| group        | cn                    | Ja                          |
| host         | fqdn                  | Offen                       |
| hostgroup    | cn                    | Ja                          |
| service      | kanonischer Principal | Offen                       |
| hbacrule     | cn                    | Ja                          |
| hbacsvc      | cn                    | Ja                          |
| hbacsvcgroup | cn                    | Ja                          |
| sudorule     | cn                    | Ja                          |
| sudocmd      | Kommando              | Ja                          |
| sudocmdgroup | cn                    | Ja                          |
| netgroup     | cn                    | Ja                          |
| role         | cn                    | Ja                          |
| privilege    | cn                    | Ja                          |
| permission   | cn                    | Ja                          |

ipaUniqueID je Klasse prüfen; keine Umbenennung oder Wiederverwendung als Eigentumsnachweis. scope: realm, domain
als Kandidaten. checkMapping meldet identifyingFields, restrictingFields und writtenFields klassenspezifisch.
Mehrnutzerklasse bedeutet nach SPEC-452, dass mehrere die Rechte des Objekts nutzen können; die Einstufung ist
vor Freigabe je Klasse zu belegen, insbesondere bei Katalogobjekten. Identitäten initial nur auf user abbilden.

### SPEC-028 — Zuordnungsarten (Entwurf)

| kind                                                  | Ziel der Referenz                        |
| ----------------------------------------------------- | ---------------------------------------- |
| GROUP                                                 | group                                    |
| HOST_GROUP                                            | hostgroup                                |
| HBAC_USER, HBAC_GROUP                                 | user, group                              |
| HBAC_HOST, HBAC_HOST_GROUP                            | host, hostgroup                          |
| HBAC_SERVICE, HBAC_SERVICE_GROUP                      | hbacsvc, hbacsvcgroup                    |
| SUDO_USER, SUDO_GROUP                                 | user, group                              |
| SUDO_HOST, SUDO_HOST_GROUP                            | host, hostgroup                          |
| SUDO_ALLOW_COMMAND, SUDO_DENY_COMMAND                 | sudocmd                                  |
| SUDO_ALLOW_COMMAND_GROUP, SUDO_DENY_COMMAND_GROUP     | sudocmdgroup                             |
| SUDO_RUNAS_USER, SUDO_RUNAS_GROUP                     | user, group                              |
| SUDO_OPTION                                           | explizit freigegebene Option             |
| HOST_MEMBER, HBAC_SERVICE_MEMBER, SUDO_COMMAND_MEMBER | jeweiliges Katalogmitglied               |
| NETGROUP_MEMBER                                       | typisierte Netzwerkgruppenreferenz       |
| ROLE_USER, ROLE_GROUP                                 | user, group (Mitglieder einer Rolle)     |
| ROLE_HOST, ROLE_HOST_GROUP                            | host, hostgroup (Mitglieder einer Rolle) |
| ROLE                                                  | role (Zuordnung aus Benutzersicht)       |
| ROLE_PRIVILEGE, PRIVILEGE_PERMISSION                  | privilege, permission                    |

name ist die kanonische Referenz; qualifier initial leer, außer eine typisierte Referenz benötigt ihn.
Zulässige Kombinationen von Objektklasse und kind, Vergleichsregeln und Richtung je Operation festlegen.
Keine frei wählbaren RPC-Methoden. Zuordnungen nur innerhalb der Positivliste und allowedChanges.
Das Entfernen eines Verbots oder einer Einschränkung kann Rechte erweitern. SUDO_DENY_COMMAND und entsprechende
Gruppen sowie RunAs/Optionen und sonstige nicht monotone Änderungen bleiben gesperrt, bis der Kernvertrag die
Freigabe und Reihenfolge sicher ausdrücken kann. Kein Umdeklarieren als gewöhnlicher Entzug.

### SPEC-029 — Grenzen des Kernvertrags

SPEC-452 Nr. 3 erlaubt eigene Klassen und Zuordnungsarten. Je sourceTypeId höchstens eine ObjectMapping;
für Anwendungstypen nur ALL. Nur identity besitzt Lebenszyklus; Löschen eines Anwendungsquellobjekts löst
keinen Zielaufruf aus (SPEC-452 Nr. 4). Regeln, Hosts und Kataloge als eigene registrierte Anwendungstypen
abbilden, nicht als Benutzer. Ob deren Zuordnungen durch den Kern tatsächlich erzeugt werden, ist nachzuweisen.
listAccounts bleibt auf den Kontenvertrag beschränkt. Keine neuen öffentlichen Ports voraussetzen.
Für jede Klasse Anlage, Änderung, Identifikation, Eigentum, Wiederanlauf und Verifikation nach SPEC-450 belegen.
Nicht ausdrückbare Zustands- oder Rechteänderungen ablehnen; nötige Kernänderungen separat spezifizieren.

### SPEC-030 — Freigabenachweise und Schutzkatalog

Alle 15 Klassen gehören zum initialen fachlichen Lieferumfang. Jede Klasse benötigt Contract- und E2E-Belege.
Administrative Klassen benötigen den Nachweis serverseitiger Delegation und Ausschluss direkter und indirekter
Selbstprivilegierung. Änderungen an Rollen, Privilegien und Permissions auf transitive Rechteausweitung prüfen.
Geschützte Standard-Permissions und nicht freigegebene Erweiterungen des Geltungsbereichs bleiben gesperrt.
Fest gesperrt: Schlüsselmaterial, Passwörter, generische Mitgliedschafts- und Zustandsattribute, Strukturfelder.
Freischaltbare und einschränkende Felder je Klasse explizit katalogisieren; unbekannte Felder ablehnen.
Referenzänderungen an gemeinsam genutzten Katalogen auf effektive Rechte prüfen, auch bei indirekten Nutzern.
Keine Änderung an allow_all, geschützten Standardobjekten oder Connector-Rechten. Keine physische Löschung.

## 8. Historie

<!--
Regeln dieser Sektion: **kein ADR- und kein Slice-Verweis.** Die Decken-Regel
gilt für alle drei Spec-Straten, auch hier — welche ADR eine Festlegung
schärft, deklariert die ADR aufwärts in ihrem `Schärft:`-Feld
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Spezifikation).
-->

Vor Accepted keine Historienzeile.
