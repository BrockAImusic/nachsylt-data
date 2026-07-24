# Nach Sylt – Fahrplandaten

Remote-Fahrplandaten für die iOS-App **Nach Sylt** (Bahn-, Fähr- und Flugdaten;
der Autozug-Fahrplan kommt aus dem Schwester-Repo `sylt-autozug-data`).

- `verkehr.json` – Bahn (RE 6 + ICE L, Niebüll ↔ Westerland), FRS Syltfähre
  (Havneby ↔ List, Saisonfenster 2026), Flugrouten Flughafen Sylt.
- Erzeugt von `tools/build_verkehr.py` im App-Projekt `NachSylt`.
  Änderungen bitte dort im Generator machen und die Datei hierher kopieren –
  die App lädt sie beim Start, validiert streng und fällt bei Fehlern auf die
  gebündelten Daten zurück.

Quellen: bahn.de-Abfahrtstafeln, frs-syltfaehre.de/fahrplan-2026,
flughafen-sylt.de. Alle Angaben ohne Gewähr.
