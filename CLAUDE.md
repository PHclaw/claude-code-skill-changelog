# Changelog Generator

Generate changelogs from git history using Keep a Changelog format.

## Procedure
1. Read git log: `git log --oneline <from>..HEAD`
2. Categorize commits: Added/Changed/Deprecated/Removed/Fixed/Security
3. Detect breaking changes for version suggestion
4. Generate CHANGELOG.md (or release notes)
5. Offer to update version files and create git tag

## Version Suggestion
- MAJOR (x.0.0): breaking changes, removed features
- MINOR (x.Y.0): new features, additions
- PATCH (x.y.Z): bug fixes, security patches

## Format
Keep a Changelog format with categories. Filter out merge commits and chore duplicates. Merge related commits into single entries.

## Rules
- Only use what is in git history, don't fabricate
- Maintain existing format if CHANGELOG.md exists
- For >50 commits, summarize groups instead of listing each