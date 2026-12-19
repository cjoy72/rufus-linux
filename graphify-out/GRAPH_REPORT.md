# Graph Report - rufus-linux  (2026-12-19)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 472 nodes · 900 edges · 24 communities (13 shown, 11 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 49 edges (avg confidence: 0.85)
- Token cost: 22,864 input · 283 output

## Graph Freshness
- Built from commit: `e788f3c9`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Backend State Properties
- Portal File Picker
- Worker Command Execution
- Theme System
- App Entry and Includes
- ISO Analysis Results
- Translation and Localization
- ISO Analyzer and Tests
- Windows Unattend Generation
- Backend Option Setters
- Backend UI Helpers
- Device and Save Dialogs
- Worker Job Management
- Backend Initialization
- Worker Completion Handling
- Operation Start Flow
- Selected Device

## God Nodes (most connected - your core abstractions)
1. `Backend` - 188 edges
2. `IsoAnalysis` - 34 edges
3. `Theme` - 28 edges
4. `Translator` - 23 edges
5. `WindowsUnattendOptions` - 16 edges
6. `RufusLinuxTests` - 16 edges
7. `FilePicker` - 13 edges
8. `PortalFilePicker` - 12 edges
9. `emitLog()` - 12 edges
10. `runCommand()` - 9 edges

## Surprising Connections (you probably didn't know these)
- `FakeFilePicker` --inherits--> `FilePicker`  [EXTRACTED]
  tests/rufus-linux_tests.cpp → src/filepicker.h
- `Backend` --references--> `WindowsUnattendOptions`  [EXTRACTED]
  src/backend.h → src/unattend.h
- `Backend` --references--> `IsoAnalysis`  [EXTRACTED]
  src/backend.h → src/isoanalyzer.h
- `Backend` --references--> `FilePicker`  [EXTRACTED]
  src/backend.h → src/filepicker.h
- `Backend::Backend()` --references--> `FilePicker`  [EXTRACTED]
  src/backend.cpp → src/filepicker.h

## Import Cycles
- None detected.

## Communities (24 total, 11 thin omitted)

### Community 0 - "Backend State Properties"
Cohesion: 0.02
Nodes (40): Backend, m_analysis, m_badBlocksPasses, m_bootSelection, m_busy, m_cancelRequested, m_checkBadBlocks, m_clusterSize (+32 more)

### Community 1 - "Portal File Picker"
Cohesion: 0.06
Nodes (18): Backend::openImageDialog(), FilePicker, operator<<(), PortalFilePicker, m_activeOpenPath, m_activeSavePath, m_pendingSaveTag, PortalFilePicker::PortalFilePicker() (+10 more)

### Community 2 - "Worker Command Execution"
Cohesion: 0.16
Nodes (21): collectMounts(), copyFreeDosAssets(), DiskWorker, emitDone(), emitError(), emitEvent(), emitLog(), emitProgress() (+13 more)

### Community 3 - "Theme System"
Cohesion: 0.07
Nodes (14): Theme::accentForeground(), Theme::refreshRounding(), Theme::reload(), Theme, m_accent, m_debounce, m_directory, m_hyprctl (+6 more)

### Community 4 - "App Entry and Includes"
Cohesion: 0.09
Nodes (5): main(), printHelp(), runCliHash(), runCliInspect(), runCliList()

### Community 5 - "ISO Analysis Results"
Cohesion: 0.06
Nodes (28): IsoAnalysis, compressionFormat, error, fileCount, fileName, fileSize, hasBiosBoot, hasLargeFile (+20 more)

### Community 6 - "Translation and Localization"
Cohesion: 0.11
Nodes (9): Translator::reload(), Translator, m_catalogDirectory, m_debounce, m_language, m_languageFile, m_strings, m_watcher (+1 more)

### Community 7 - "ISO Analyzer and Tests"
Cohesion: 0.13
Nodes (5): detectCompressionByMagic(), hasGptHeader(), hasMbrSignature(), IsoAnalyzer, RufusLinuxTests

### Community 8 - "Windows Unattend Generation"
Cohesion: 0.13
Nodes (13): isDisallowedUsername(), UnattendGenerator, WindowsUnattendOptions, arch, bypassOnlineAccount, bypassTpmSecureBootRam, createLocalAccount, disableBitLocker (+5 more)

### Community 9 - "Backend Option Setters"
Cohesion: 0.10
Nodes (4): Backend::cancelChecksums(), Backend::clearBanner(), Backend::clearLog(), Backend::updateElapsedText()

### Community 11 - "Backend UI Helpers"
Cohesion: 0.16
Nodes (5): Backend::imageSizeText(), Backend::missingToolWarning(), Backend::targetSystemText(), mkfsCommandFor(), packageHintFor()

### Community 12 - "Device and Save Dialogs"
Cohesion: 0.18
Nodes (6): Backend::canStart(), Backend::confirmationSummary(), Backend::maxPersistenceMB(), Backend::openSaveDriveDialog(), Backend::openSaveLogDialog(), Backend::refreshDevices()

### Community 13 - "Worker Job Management"
Cohesion: 0.22
Nodes (5): Backend::buildJobPayload(), Backend::cancelOperation(), Backend::computeChecksums(), Backend::onWorkerStderr(), Backend::onWorkerStdout()

## Knowledge Gaps
- **99 isolated node(s):** `m_analysis`, `m_badBlocksPasses`, `m_bootSelection`, `m_busy`, `m_cancelRequested` (+94 more)
  These have ≤1 connection - possible missing edges. (Counts symbols only; 209 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **11 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Backend` connect `Backend State Properties` to `Portal File Picker`, `App Entry and Includes`, `ISO Analysis Results`, `ISO Analyzer and Tests`, `Windows Unattend Generation`, `Backend Option Setters`, `Backend Status Properties`, `Backend UI Helpers`, `Device and Save Dialogs`, `Worker Job Management`, `Backend Initialization`, `Checksum Verification`, `Worker Completion Handling`, `Persistence Size Settings`, `Operation Start Flow`, `Device List`, `Test Device Injection`, `Selected Device`?**
  _High betweenness centrality (0.568) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Theme` (e.g. with `.private()` and `.themeReadsAccent()`) actually correct?**
  _`Theme` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `m_analysis`, `m_badBlocksPasses`, `m_bootSelection` to the rest of the system?**
  _99 weakly-connected nodes found - possible missing edges._
- **Should `Backend State Properties` be split into smaller, more focused modules?**
  _Cohesion score 0.02247191011235955 - nodes in this community are weakly interconnected._
- **Why does `IsoAnalysis` connect `ISO Analysis Results` to `Backend State Properties`, `App Entry and Includes`, `ISO Analyzer and Tests`?**
  _High betweenness centrality (0.135) - this node is a cross-community bridge._
- **Should `Portal File Picker` be split into smaller, more focused modules?**
  _Cohesion score 0.06028368794326241 - nodes in this community are weakly interconnected._
- **Why does `Theme` connect `Theme System` to `App Entry and Includes`, `ISO Analyzer and Tests`?**
  _High betweenness centrality (0.083) - this node is a cross-community bridge._