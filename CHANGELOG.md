# Change log

Plugin versioning is derived from Moodle releases, it does not comply with the semantic versioning standard.

The format of this change log follows the advice given at [Keep a CHANGELOG](https://keepachangelog.com).

## [Unreleased]

### Added

- Czech translation and AI-produced previews of German, French, Italian, Portuguese and Spanish translations
- description in the activity chooser

### Changed

- migration to new forms library
- bundled libraries are loaded without their Composer autoloader
- upgraded bundled libraries, including league/commonmark 2.10.11
- capability names and setting descriptions are more precise

### Removed

- unused group restriction of content items

### Fixed

- chapter tags were not saved when only tags changed
- HTML in inline math was not escaped, it ignored the Markdown HTML setting and broke formulas such as `a<b`
- disclosure button settings previewed text of the next content even when hidden from the user
- disclosure button labels and unknown content types from restored backups were not cleaned before display
- Markdown images used the title instead of the alt text
- tag search did not find any chapters
- links to books and all chapters pages by book id were not encoded in backups
- only the last orphaned sub-chapter was listed in edit mode
- content updated event contained the previous content data
- updating a disclosure button could lose custom labels that were not submitted
