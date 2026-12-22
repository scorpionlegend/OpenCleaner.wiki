# Junk Detection

OpenCleaner uses hybrid junk detection combining predefined rules with file metadata analysis. Detection is always separated from deletion.

## Rule-Based Detection

Rules in `src/rules.rs` match files by:
- File extension (`.tmp`, `.cache`, `.log`, ...)
- Filename patterns
- Directory-based rules (temp/cache/log locations)
- Size thresholds

Rules are represented by `JunkRule` and collected in a `RuleSet`. The default set covers temporary files, cache files, log files, browser cache, partial downloads and thumbnails.

## Metadata Analysis

`FileMetadata` captures path, size, modified/created times and usage information (`UsageInfo`: access count, last access, currently-in-use).

## Hybrid Approach

1. Rule-based matching - fast initial filtering
2. Metadata analysis - contextual assessment
3. Confidence scoring - every detection carries a confidence level

## Confidence Levels

- **High** - strong rule match (e.g. `.tmp` inside a temp directory)
- **Medium** - weaker rule or metadata pattern
- **Low** - uncertain; requires user review

## Categories

Temporary files, cache files, log files, application leftovers, residual files.

## False-Positive Prevention

- Never assume a file is junk based solely on extension
- Apply exclusion rules before flagging
- Never flag files currently in use
- Require multiple criteria for high confidence
- Require user review before deletion
- Record the reason for each classification

## Detection Pipeline

```text
File encountered
  -> rule filter (fast path)
  -> metadata collection
  -> confidence calculation
  -> present to cleaning API
  -> user approval
  -> cleaning engine -> safe deletion
```
