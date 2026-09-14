# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden hier dokumentiert.

Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
die Versionierung folgt [Semantic Versioning](https://semver.org/lang/de/).

## [Unveröffentlicht]

## [0.1.0] – 2026-09-14

Erste versionierte Fassung. Sie fasst den bisherigen Entwicklungsstand zusammen: 19 Commits seit 2026-02-13.

### Hinzugefügt

- Add QTStageProtokoll template for comprehensive stage test protocols
- Add complete master template with all 295 testcases and enhanced QTStageProtokoll generator

### Behoben

- Replace Here-String with string concatenation in New-QTStageProtokollDocument
- Add UTF-8 BOM to Generate-QADocument.ps1 for Windows PowerShell compatibility
- Improve validation for optional arrays in QTStageProtokoll
- Revert Generate-QADocument.ps1 to working version - will update generator in next commit
- Update QTStageProtokoll generator to support both old and new template formats

### Geändert

- remove AI-generated emojis from source and documentation

### Dokumentation

- add prominent 80% time savings metrics table to README
- ADR und SCOPE Dokumentation ergänzt (additiv)

### Weitere Änderungen

- Add Azure DevOps Pipeline Integration
- Add structured QT@Stage test cases and mapping
- Update project before first push
- Add helper script to auto-generate TestProtokoll config
- Add snapshot tests and PDF export via Pandoc
- Azure DevOps Pipeline aktualisiert
- Azure DevOps Pipeline2 aktualisiert
- Update contact email to tobias.buss.dev@gmail.com

[Unveröffentlicht]: https://github.com/tib019/qa-documentation-generator/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/tib019/qa-documentation-generator/releases/tag/v0.1.0
