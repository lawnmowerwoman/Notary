# Changelog

Alle wesentlichen Änderungen an Notary sollen hier in knapper Form dokumentiert werden.

## 2.3 - 1D48: Sunset

- Finaler interner Build signiert, von Apple notarisiert und mit eingebettetem Ticket. Gatekeeper-, Signatur-, App-Token-, zwölf Licensing-/Transport- und Deployment-Regressionstests bestanden. SHA-256: `5c5ab97af76f0ceb75e4db4578a787157a399cc4a4988db8dc0cf92f1681709a`.

- Version 2 befindet sich im Sunset. Apfelwerk als Lizenznehmer plant aktuell keine Weiterentwicklung. Eine Version 3 bei entsprechendem Kundeninteresse ist möglich, aber weder zugesagt noch terminiert.
- Ausschließlich die zeitliche Ablaufwirkung von `validUntil` entfällt in Notary, einschließlich lokalem Cache, neuen Server-Tokens und GUI-Projektion. Signaturprüfung, Key-Vertrauen, Produkt-/Issuer-Zuordnung, `validFrom`, bestehende Feature Flags, Server-Ablehnungen und Rollback-Schutz bleiben erhalten.
- Licensing-Check-in und Transport-Heartbeat bleiben aktiv. Kein Serverupdate, keine pauschale Freischaltung ohne gültig signiertes Token, keine Änderung der Compliance-Evaluation. AppTokenKit behält die strikte Ablaufprüfung als Default für andere Nutzer.
- Bestehende Reporter-/Configurator-Funktionen und direkte Token-Verteilung bleiben verfügbar; eigenständige Admin-App und Token Escrow sind vorerst geparkt.
- [Release Notes](Dokumentation/Release-Notes-2.3.md) und [Sunset-Lizenzmodell](Dokumentation/Sunset-Licensing-2.3.md).

## 2.2 - 1C45 (2026-10-14)

- Stabiles Release ohne Kanalbuchstaben: vollständige interne Report-, Configurator- und Transport-Implementierungen, signiert, notarisiert und mit eingebettetem Apple-Ticket. Öffentliche Quellen behalten die Dummy-Integrationen.
- Activation-Code-basiertes Licensing mit lokal geprüftem App-Token-Cache und Offline-Fallback; Aktivierungscode per Profil oder `Tools/deploy.sh --activation=NOTX...`. Direkte Token-Verteilung bleibt als Übergangsweg unterstützt.
- Drei-Minuten-Verläufe für Netzwerk und CPU im Menubar-Element, reguläre XProtect-Auswertung ab macOS 27.2 und korrigierte moderne MacBook-Erkennung.
- Class-C-State-Zugriff und getrennte Read-/Decode-Diagnostik aus 1C44k übernommen. Seit dessen Rollout laut Betreiber keine erneuten Cocoa-257-Fehler auf Testgeräten/Build Agents; Security-Agent-Timeouts bleiben mit unverändertem einstündigem Fallback als eigener Punkt offen.
- Eigenständiger Reporter, Configurator und Token Escrow/Broker auf 2.3 verschoben; bestehende Funktionen bleiben in 2.2 erhalten. Neue Check-Intervalle bleiben Metadaten, keine geänderte Laufzeitsteuerung.
- [Vollständige Release Notes](Dokumentation/Release-Notes-2.2.md). SHA-256: `6205397c4faba4e93d307f56ea4ce2435897401d76998370dd79fa0b533a6c5b`.

## Unreleased

- Öffentliche Beta `2.2 (1C44k)` im k-Channel: vollständiger Confidential Build mit State-Datei-Schutzklassen-Migration als Cocoa-257-Kandidat, moderner MacBook-Erkennung, Activation-Code-Deployment und Intervall-Metadaten. Signiert, notarisiert und gestapled; Regressionstests und isolierte Licensing-Integration bestanden. Display-Off-/Sleep-/Wake-Feldtest bleibt erforderlich. SHA-256: `afaa89a532e554af10dedd08adb640ecb9c10bf0a524bbc1ec9d6e2ed377757e`.
- Dienst-State auf Data Protection Class C umgestellt, mit Migration bestehender Plists vor dem Zyklus und unveränderten Root-/0600-Rechten. Beide Plist-Schreibpfade behalten dieselbe Schutzklasse; Lesefehler werden nicht mehr fälschlich als Decode-Fehler gemeldet. Sleep/Wake-Feldtest für Cocoa 257 bleibt erforderlich.
- Notebook-Erkennung korrigiert: Moderne `Mac...`-Modellkennungen werden anhand der eingebauten Deckel-Hardware erkannt; Hibernate-Prüfung überspringt MacBooks nicht mehr fälschlich als Desktop. Nicht ermittelbarer Gerätetyp wird als unknown behandelt, ohne Power-Einstellungen zu ändern.
- Engagement-Intervallklassen 0 bis 5 als Registry-Metadaten definiert, getrennt von Severity und Fehlerstrategie. SIP/SSV pro Service-Start und XProtect stündlich mit fünf Minuten Retry sowie einer Stunde Status-Erhalt vorbereitet; Laufzeitsteuerung noch unverändert.
- Deploy-Script: `--activation=NOTX...` setzt den Aktivierungscode in der bestehenden lokalen Plist, ohne Profile oder vorhandene Token zu ersetzen. Ohne Option bleibt der vorhandene Code erhalten; Profilwerte haben weiterhin Vorrang.
- Öffentliche Beta `2.2 (1C42m)`: Ministry-Licensing-Check-in mit sicherem Offline-Token-Cache, Drei-Minuten-Verläufe für Netzwerk und CPU im Menubar-Element, reguläre XProtect-Auswertung ab macOS 27.2 sowie Verbesserungen an Stabilität und Performance. Confidential Paket signiert, notarisiert und gestapled. SHA-256: `0be393d1a396efe46a516a37e3ae3ed4195ed6e0e29e706ffd154d06f96f628f`.
- 1C-Beta: Server-App-Token und tatsächliche Token-Version werden atomar in der bestehenden privaten Plist gespeichert. Ein gültiger Cache bleibt bei Netzwerk-/TLS-/Serverfehlern nutzbar; bestätigte Lizenzablehnungen bleiben auch nach Neustarts wirksam. Server-Token haben für den konfigurierten Aktivierungscode Vorrang vor älteren Profil-Token. GUI-Features übernehmen die vom Runner geprüften Freigaben aus dem rootgeschützten Report.
- Licensing-Check-In fuer Notary 1C vorbereitet: Runner kann mit konfiguriertem Activation Code bei `license.ministryofcode.de` ein kurzlebiges App Token abrufen und im bestehenden lokalen Token-Cache speichern.
- Menu-Bar-Element zeigt kompakte 3-Minuten-Verlaufsgrafiken für Netzwerkempfang/-versand und CPU-Auslastung.
- XProtect-Auswertung für macOS 27.2 wieder aktiviert: Notary überspringt `xprotect check` nur noch für die betroffenen macOS-27.0/27.1-Builds.
- Release `2.1 (1B37)` veröffentlicht: App-Token-Unterstützung mit Feature-Gating, persistenter Activation Code, Menu-Bar-Status, macOS-27-Start/Stop-Härtung, Jamf-Last-Contact-Reporting und öffentliches Deploy-Script mit `Notary Last Contact`-EA. SHA-256: `e108d6a357d5fc5b569685af146d44324781ab4e122433d8592b0b8640dab72f`.
- `xprotect check` wird unter macOS 27 und neuer übersprungen und als `SKIP` bewertet, weil Apples CLI dort `XProtectUpdateError Code=11` melden kann.
- Beta-Kandidat `2.1.1 (1B36a)` veröffentlicht: Activation-Code-Persistenz, App-Token-gesteuerte Features, Menu-Bar-Status, macOS-27-Start/Stop-Härtung, Jamf-Last-Contact-Reporting und öffentliches Deploy-Script mit `Notary Last Contact`-EA. SHA-256: `fbacfb6863bd69afdeccfdc1da5a3ab24de75935387edf6a3da5035278e17ee9`.
- Rapid-Fix `2.1.1 (1B21h)` veröffentlicht: Status Companion erlaubt macOS-Poweroff/Logout-Terminierung und blockiert den Shutdown nicht mehr. SHA-256: `5ac58558e466b69d68a5b8855413b75b45f4aa07df8c06237015bfdd6df6cd66`.
- Public-Beta-Kandidat `2.1 (1B20h)` veröffentlicht: Confidential Release Build, signiert, notarisiert und gestapled. SHA-256: `3ba1753ce8edd628b45d194b4022f3cd3c03216c5260a8c7b0d951f7e9a090b8`.
- App-Token-UX finalisiert: Generator speichert `.atoken`, schlägt Customer-Namen als Dateinamen vor und filtert den Öffnen-Dialog auf App Token.
- Token-Status in Menubar und Report-GUI sichtbar gemacht; gültige Transport-Capability erscheint als `Transport`.
- Erfolgreiche Tokenvalidierung protokolliert jetzt zusätzlich Activation Code und Ablaufdatum.
- App-Token-Persistenz korrigiert: Der Runner bewahrt den extern verwalteten `apptoken`-Eintrag in `/var/db/notary.plist`, wenn er seinen Laufzeit-State speichert.
- Public/Confidential Transport-Architektur getrennt: öffentliche Builds verwenden einen sicheren Dummy ohne Netzwerkzugriff; interne Builds binden den echten Transporter über denselben stabilen Transport-Vertrag ein.
- `.local`-Konvention eingeführt: lokale/vertrauliche Quellen und Dokumentation liegen in `*.local/` und werden nicht Teil des öffentlichen Repositorys.
- Confidential Release Target ergänzt: `make release-confidential` prüft die lokale vertrauliche Implementierung hart und gibt vor der Signierung den Confidential-Build-Status sowie die Zahl eingebetteter Public Keys aus.
- AppToken-Public-Key-Registry wird als Build-Artefakt aus lokalen Public-Key-Dateien erzeugt; `AppTokenKit` bleibt frei von Build- und Dateisystempfaden.
- Git-Tagging für öffentliche Vorabstände geschärft: Beta-/RC-Tags beginnen künftig mit dem Build-Label, z. B. `1B32h-v2.1-beta`; nur finale Releases beginnen mit der Marketing-Version, z. B. `v2.1-1B227`. GitHub-Release-Titel dürfen weiterhin lesbar mit Leerzeichen gesetzt werden.
- Menu-Bar-StatusItem mit Shield-Icon ergänzt: zeigt den lokalen Notary-Status aus dem öffentlichen Report und öffnet Report, Configurator oder Jamf Reporter.
- Report-GUI als gerätebezogenes Dashboard überarbeitet, inklusive Seriennummer, Hardware-Modell, Management-Zuordnung und Build-Hinweis im Kopfbereich.
- Jamf Reporter als lokale Admin-Ansicht ergänzt: filterbare Geräteliste aus Jamf sowie Detailblöcke für letzten Transport, Proof und gruppierte Notary-Issues pro Gerät.
- Transporter erkennt eine vorhandene `Notary Percent`-EA nachträglich und aktiviert das Prozent-Reporting automatisch; bei manuell in Jamf angelegter EA kann dies wegen EA-Cache/Cooldown ohne erneuten Deploy-Lauf bis zu 24 Stunden dauern.
- Konfigurator um schema-basierten Editor, Import bestehender `.mobileconfig`-Werte für `de.twocent.notary` und Export einer vollständigen Mobileconfig mit Betriebs-Payloads erweitert.
- Neuen System-Uptime-Check mit konfigurierbaren Schwellenwerten für Warnung und Maximal-Laufzeit ergänzt.
- Sichtbaren Uptime-Hinweis in `Notary.app` ergänzt, inklusive 24h-Cooldown sowie Unterdrückung bei Vollbild- und aktiver Screen-Sharing-Sitzung.
- Uptime-Hinweis-Start auf entkoppelten GUI-Spawn umgestellt und Hinweisfenster in Größe und Lebenszyklus stabilisiert.
- Persistente Wiederverwendung des Jamf-API-Tokens mit Erneuerung erst bei Ablauf eingeführt.
- Transport-Updates auf Änderungen der Findings begrenzt.
- Heartbeat des Transporters auf 60 Minuten reduziert und an erfolgreiche Updates gekoppelt.
- GitHub-Repository, `main`-Branch und Start-Tag `v2.0.0` eingerichtet.
- Repository-Dokumentation an den aktuellen Runner-/Transporter-Stand angepasst.
- Unterschied zwischen heutigem Runner und geplantem Engagement in der Doku geschärft.
- Branching-, PR- und Release-Grundlagen für GitHub dokumentiert.
- Runner-, Proof- und Transporter-Logik als Vorbereitung für ein späteres Engagement entkoppelt.
- Managed-Profile-Reload-Baustein über Darwin-Notifications als Vorbereitung für das Engagement ergänzt.
- Ersten Engagement-Service mit Main Loop, Timer und Profil-Reload-Trigger eingeführt, ohne den One-shot-Runner zu entfernen.
- Report-only NotaryGUI als Dummy-Ausgabe ergänzt und impliziten GUI-Start für Console-Sessions vorbereitet.
- LaunchDaemon-Deployment auf `--engagement` mit internem Zyklusintervall umgestellt.
- NotaryGUI um strukturierte Reportansicht, Menüführung und Auto-Refresh auf Report-Änderungen erweitert.
- Managed-Config-Ableitung pro Lauf auf einen einzelnen Build reduziert, um doppelte Warnungen und unnötige Normalisierung zu vermeiden.
- Report-Karten in NotaryGUI für Runner- und Compliance-Werte auf Mehrzeilenanzeige mit sauberem Umbruch umgestellt.
- GUI-Report-Monitor bei Shutdown und Dateiersatz defensiver gemacht und Engagement-Lifecycle um Stop-/Cleanup-Geländer erweitert.
- Engagement um Signal-Handling für SIGTERM/SIGINT sowie optionales SIGHUP-Reload ergänzt; LaunchDaemon-Deployment mit `ExitTimeOut` gehärtet.
- CLI-Startpfad für `--engagement` auf lazy Config-Ladung umgestellt, damit Managed-Config-Warnungen beim Service-Start nicht doppelt entstehen.
- Shutdown-Härtung ergänzt: `SIGTERM`/`SIGINT` brechen laufende Engagement-Zyklen kooperativ ab und unterbinden danach Transport-, State- und Public-Report-Persistenz.
- Architektur-Merker für spätere Trennung in gemeinsamen `NotaryCore` plus getrennte GUI-/Service-Frontends dokumentiert.
- Benchmark-Matrix aus Schema, aktuellem Notary-Code und Jamf-/mSCP-Referenzskripten als Arbeitsgrundlage für `#5` ergänzt.
- Drei bestehende Schema-Checks vollständig verdrahtet: `DisableDiagnosticData`, `LimitAuditRecordsAccess` und `SetSudoTimeout`.
- `SetSudoTimeout` fachlich geschärft: Notary prüft und erzwingt jetzt den konfigurierten Minutenwert statt nur das Vorhandensein einer Sudo-Policy-Datei.
- Nächste Benchmark-Welle umgesetzt: `RetainInstallLog`, `DisableBluetoothSharing`, `DisableMediaSharing` und `DisableAirDrop` sind jetzt im Runner verdrahtet.
- Per-User-Prüfungen um `currentHost`-Defaults-Unterstützung erweitert, damit Bluetooth-Sharing zuverlässig im Benutzerkontext gelesen und erzwungen werden kann.
- Verbleibende Schema-Checks ergänzt: `DisableAdTracking`, `DisableSiri`, `ForceShowWifiStatus` und `EnableLibraryValidation` sind jetzt ebenfalls im Runner verdrahtet.
- Das aktuelle `Config-Schema-1.2.json` ist damit vollständig im Notary-Code abgebildet.
- Transport-Trigger gegen Timeout-Rauschen gehärtet: Timeout-Schwankungen bleiben im lokalen Proof sichtbar, lösen aber ohne echte Finding-/Compliance-Änderung kein Jamf-Update mehr aus.
- Deploy-Script schreibt `/var/db/notary.plist` jetzt atomisch und gelockt über macOS-Bordmittel statt über `defaults`, um sporadische Schreibfehler auf einzelnen Clients zu vermeiden und keine Command Line Tools vorauszusetzen.
- Deploy-Script ergänzt fehlende Jamf-Credentials jetzt gezielt aus vorhandener `notary.plist` und vermeidet beim State-Kopieren problematische `cp`-Metadatenpfade.
- Deploy-Script behandelt temporär blockierte oder verwaiste `notary.plist`-Locks robuster durch interne Retries und Stale-Lock-Bereinigung.
- Deploy-Script verwendet jetzt ein BSD-kompatibles `mktemp`-Template und räumt fehlerhafte Alt-Tempdateien in `/var/db` mit auf.
- GUI- und Icon-Richtung erstmals als Styleguide dokumentiert, inklusive moderner `Proof im Shield`-Referenz für ein Apple-nahes App-Icon.
- Packaging-Zielbild für `Notary.app` in `/Applications` plus separates Service-Binary unter `/usr/local/libexec` dokumentiert; Deploy-Script räumt den alten `/usr/local/sbin/notary`-Pfad als Legacy auf.
- Packaging auf sichtbare `Notary.app` plus Service-Binary unter `/usr/local/libexec/notary` umgestellt; Deploy-Script zeigt jetzt auf den neuen Service-Pfad.
- Report-GUI beim Beenden gehärtet, auf robustes Dateistempel-Refresh umgestellt und um About-Menü sowie Bundle-App-Icon ergänzt.
- Report-GUI zeigt jetzt zusätzlich die gestartete App-Version gegenüber der zuletzt beurkundeten Runner-Version; `Issues` und `Details` wurden vergrößert, und `About` ist direkt im Fenster erreichbar.
- Deploy-Script unterstützt jetzt `--ignorelocal` zum erzwungenen Neuaufbau von `/var/db/notary.plist` und fällt bei lokalen Leseproblemen automatisch auf eine frische State-Datei zurück.
- Source-Pfad in `Core`, `Service` und `UI` aufgeteilt.
- SwiftPM in echte Targets für `NotaryCore`, `notary` und `NotaryApp` getrennt; die sichtbare App läuft damit nicht länger als umbenanntes CLI-Binary im Bundle.
- Versions- und Schema-Generator auf paketfähige `Core`-Ausgabe umgestellt, damit generierte Dateien den Multi-Target-Build nicht zurückdrehen.
- Veraltetes `Config-Schema-f-Beta.json` aus dem aktiven Stand entfernt.
