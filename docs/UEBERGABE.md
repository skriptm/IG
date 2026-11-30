# Übergabe (Stand 30.11.2026): Projekt eingefroren

Zuerst `CHANGELOG.md` lesen (Abschnitt 30.11.). Schlüssel und Zugangscodes stehen hier bewusst nicht.

## Was noch läuft
- **Make Auto-Reply 2841603** (Team 1047609): antwortet tagsüber per Claude auf Kommentare unter Posts von @andrelauinger. Einziges aktives Szenario.

## Was aus ist (deaktiviert, nicht gelöscht)
- Make: IG App API 10161848, App Init 10171545, Posts 10139638, Insights 10149108, Hub-Alarm 10170662, Button 10149203, Test 10212259. Data Stores 209784, 209450, 208242, 208884 bleiben mit letztem Stand.
- App (PWA, v1.18.1): online, zeigt den letzten Stand, keine Weiterentwicklung.
- Apps Script „IG Auto-Reply“ (`automation/ig-autoreply.gs`): `MODE = aus` (stellt André ein). Kann später den Make-Auto-Reply ersetzen (dann `live`, Make kündigen). Vorher neuen Code einfügen; Nacht-Fix (Kommentare nachts morgens beantworten) ist noch nicht drin.
- Geplante Aufträge „IG Wochen-Check Tokens“ und „IG Growth – Wochen-Backup“.
- Skill `instagram-comment-helper` (V8): nicht mehr genutzt.

## Wieder einschalten
Szenarien in Make aktivieren (App braucht 10161848 und 10171545), geplante Aufträge wieder aktivieren.

## Notfall „Stop“
André schreibt „Stop“: Make-Szenario 2841603 deaktivieren. Ist das Apps Script live: André stellt `MODE` auf `aus`.

## Offen, falls weitergemacht wird
- Zugangscode erneuern: steht im Klartext im Skill und im (deaktivierten) Auftrag „IG Wochen-Check Tokens“ sowie in den Router-Filtern der IG App API und des Init-Szenarios.
- Auto-Reply auf Apps Script umstellen, Make kündigen (10 €/Monat).
