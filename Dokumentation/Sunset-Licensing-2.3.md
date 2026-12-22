# Notary 2.3 / 1D: Sunset-Lizenzmodell

## Ziel

Bestehende Installationen behalten die Feature-Freigaben ihres vorhandenen,
ansonsten gültigen App Tokens auch nach Überschreiten von `validUntil`.
Der Licensing Service und sein API-Vertrag bleiben unverändert. Check-ins und
Transport-Heartbeat bleiben aktiv; weder Netzwerkfehler noch zeitlicher Ablauf
allein entziehen die bisherigen Freigaben.

## Umfang

- Notary wählt ausdrücklich `AppTokenExpirationPolicy.ignoreExpiration` für die
  lokale Validierung und neue Serverantworten. AppTokenKit verwendet für andere
  Nutzer weiterhin die bisherige strikte Prüfung als Default.
- Die GUI-Projektion übernimmt dieselbe Ablaufregel für die vom Runner geprüften
  Features. Das signierte Ablaufdatum bleibt unverändert gespeichert und sichtbar.
- Tokenformat, Signatur, vertrauenswürdiger Key, Schema, Issuer, Produkt,
  Activation-Code-Zuordnung und `validFrom` werden weiterhin geprüft.
- Neue validierte Server-Tokens ersetzen die bisherigen Freigaben, statt sie zu
  vereinigen. Der bestehende Token-Version-Rollback-Schutz bleibt erhalten.
- Explizite Server-Ablehnungen bleiben wirksam und werden weiterhin persistent
  gespeichert; Offline-Fallback hebt eine solche Ablehnung nicht auf.
- Ohne vorhandenes gültig signiertes Token werden keine Features freigeschaltet.
  Lokale Compliance-Evaluation wird durch diese Änderung nicht modifiziert.

## Grenzen

Das aktuelle Token enthält nur das bereits auf die Token-Laufzeit begrenzte
`validUntil`, kein separates langfristiges Lizenzende. Ohne Serveränderung kann
Notary diese beiden Ursachen nicht unterscheiden: 2.3 ignoriert deshalb die
zeitliche Ablaufwirkung dieses Feldes vollständig, auch jenseits von 2039.
Ein Server, der wegen Lizenzablauf `license_not_valid` antwortet, kann die
Freigabe weiterhin entziehen. Eine Verlängerung der Kundenlizenzen auf dem Server
ist ein davon getrennter administrativer Schritt; sie wird hier nicht ausgeführt.

Neue Signing Keys auf dem Server widerrufen bereits ausgegebene Tokens nicht
automatisch. Entfernte oder geänderte vertrauenswürdige Public Keys werden bei
der lokalen Prüfung berücksichtigt, sobald die entsprechende Client-Version
installiert ist. Eine spätere 3.0 mit neuen Keys aktualisiert alte 2.3-Installationen
nicht von selbst. Offline können Clients keine neuen Server-Widerrufe erfahren.

## Verifikation und Auslieferung

Tests prüfen strikten Default und explizite Sunset-Regel getrennt, einschließlich
abgelaufener Tokens, ungültiger Signaturen/Keys, falschem Produkt, `validFrom`,
fehlendem Token, GUI-Projektion, Offline-Cache, weiterhin aktivem 304-Check-in,
Ersatz-Tokens und persistentem Widerruf nach Neustart.

Der Betreiber hat Notarisierung und Veröffentlichung als finales Sunset-Release
freigegeben. Keine automatische Installation auf dem Entwicklungs-Mac.

Vorbereiteter Stand: 2.3 / 1D47m. App-Token-Referenztests, zwölf Licensing-
Regressionsszenarien, Transport-Regressionstests und Deploy-Activation-Tests
bestanden. Die Command Line Tools konnten die Kern-Tests ausführen; für deren
`@main`-Testprogramm wurde `-Xswiftc -parse-as-library` verwendet.
Nach Bestätigung der Xcode-Lizenzbedingungen wurde der vollständige interne
Build auf dem Mac Studio mit Xcode erfolgreich erstellt. App, Dienst und
Menüleisten-Komponente sind Developer-ID-signiert; der Installer ist mit
Developer ID Installer und vertrauenswürdigem Zeitstempel signiert. Die
Signaturprüfungen sowie die App-Token- und Transport-/Licensing-Tests des
Release-Builds sind bestanden.

Finaler Kandidat: 2.3 / 1D48 ohne Kanalbuchstaben, Paket
`dist/notary-2.3-1D48.pkg`. Vollständige interne Implementierungen signiert;
App-Token-, Transport-/Licensing- und Deploy-Activation-Regressionstests bestanden.
Notarisierung versucht, aber Apple weist das gespeicherte `notary-profile`
mit HTTP 401 (Invalid credentials) ab. Nach Erneuerung der Zugangsdaten erneut
einreichen, bei Accepted staplen, prüfen und erst dann veröffentlichen.
Gatekeeper meldet bis dahin `Unnotarized Developer ID`. Keine Installation,
kein GitHub-Release und keine Serveränderung vorgenommen.

Fortsetzung auf dem MacBook Pro: Derselbe signierte 1D48-Installer wurde erneut
eingereicht. Apple blockiert nun mit HTTP 403: Eine erforderliche Vereinbarung
fehlt oder ist abgelaufen. Vor erneuter Einreichung muss der berechtigte
Kontoinhaber die erforderlichen Vereinbarungen im Apple-Developer-Konto prüfen
und bestätigen. Die Signaturen des extrahierten Paket-Inhalts (App und Dienst)
sowie App-Token-, zwölf Licensing-/Transport- und Deploy-Activation-Tests bestehen
auch auf dem MacBook Pro. Weiterhin kein Stapling, keine Veröffentlichung und
keine Installation durchgeführt.

Abschluss nach Bestätigung der Apple-Developer-Vereinbarungen: Derselbe 1D48-
Installer wurde auf dem MacBook Pro von Apple akzeptiert (Submission-ID
`7bf47d6e-c466-43f2-8b0c-c9b95e03515a`). Ticket eingebettet und validiert;
Gatekeeper und Installer-Signaturprüfung bestanden. Release-Tests erneut
bestanden. Veröffentlichung als stabiles Sunset-Release `v2.3-1D48`.
Keine Installation und keine Änderung am Licensing Service.
SHA-256 des finalen Pakets:
`5c5ab97af76f0ceb75e4db4578a787157a399cc4a4988db8dc0cf92f1681709a`.
