# Part 3: Prompt Preparation

Selected PR: #4199 - Allow to configure which fields are used to find duplicates  
Repository: beetbox/beets

---

## 3.1.1 Repository Context (200-300 words)

Beets is an open-source music library manager written in Python. Its core job is to import music files into a managed library, fix and enrich metadata using sources like MusicBrainz, and expose a strong query system for searching and updating that library. It is designed for users who want precise, repeatable control over their music collections, not just a basic player.

The typical users are collectors, DJs, archivists, and enthusiasts who care about consistent tags and clean library organization. Beets is primarily command-line driven, but it can be extended with plugins, including web interfaces.

The problem domain is digital music library management. That includes: (1) metadata acquisition and correction so fields like artist, album, title, and genre are accurate; (2) file organization and renaming into a consistent layout; (3) duplicate detection during import; (4) flexible querying across any metadata field; and (5) a plugin system that allows custom workflows.

Architecturally, the core database layer (`dbcore`) abstracts SQLite and defines models for albums and items (tracks). The import pipeline is the heart of the system: it scans user directories, matches music against online databases, asks the user to confirm choices, and then writes the results to the library. Duplicate detection happens inside this pipeline by comparing incoming items against existing entries.

---

## 3.1.2 Pull Request Description (200-300 words)

This PR adds a `duplicate_keys` configuration option so users can choose which metadata fields define duplicates during import.

Specific changes introduced:

1. A new `duplicate_keys` section in `config_default.yaml` with two defaults: `album` set to `albumartist album` and `item` set to `artist title`. These lists control which fields are compared.

2. A refactor in `beets/importer.py` that renames `chosen_ident()` to `chosen_info()` in both `ImportTask` and `SingletonImportTask`. The new method returns a metadata dictionary instead of a fixed tuple, which allows flexible field selection.

3. Two new `dbcore.Model` helpers: `field_query()` creates a `MatchQuery` for a single field, and `all_fields_query()` builds an `AndQuery` from multiple field-value pairs.

4. Updated `find_duplicates()` logic to read the configured field list and build queries using `all_fields_query()`.

5. Documentation updates in `config.rst` plus new tests in `test_importer.py`.

Why these changes are needed: the old duplicate detection was hardcoded, which made it impossible to distinguish the same album in different formats (FLAC vs MP3) or to include additional fields like `label`, `year`, or `format`. The new config makes duplicate detection precise and user-controlled.

Previous vs new behavior: previously, duplicates always matched on artist+album (albums) or artist+title (singletons). Now users can configure any set of fields, including flexible attributes, to define duplicates.

---

## 3.1.3 Acceptance Criteria

- [x] **AC1:** When `duplicate_keys.album` is set to `albumartist album format`, importing an album that already exists in a different format should NOT be flagged as a duplicate.

- [x] **AC2:** When `duplicate_keys.item` is set to `artist title`, importing a track with the same artist and title should be flagged as a duplicate (default behavior preserved).

- [x] **AC3:** When `duplicate_keys` is not configured, the system falls back to the defaults: `albumartist album` for albums and `artist title` for singletons.

- [x] **AC4:** `chosen_info()` returns a metadata dictionary for the current import task and works when the choice flag is ASIS, RETAG, or APPLY.

- [x] **AC5:** `all_fields_query()` builds an `AndQuery` with one `MatchQuery` per configured field, matching each field to the candidate metadata value.

- [x] **AC6:** Flexible attributes (custom fields) in `duplicate_keys` resolve correctly even when they are not part of the default schema.

- [x] **AC7:** Singletons use `duplicate_keys.item`, not `duplicate_keys.album`.

---

## 3.1.4 Edge Cases

**Edge Case 1: Empty or missing `duplicate_keys` configuration**
If `duplicate_keys` is not present, the system should use the defaults and avoid any config errors.

**Edge Case 2: Configured field has `None` value in metadata**
If a field resolves to `None`, the query builder should handle it safely, either by skipping the field or matching only items with the same `None` value.

**Edge Case 3: User configures non-existent field names**
If a field name is misspelled or does not exist, `field_query()` should fail gracefully without crashing the import process.

**Edge Case 4: Full re-import scenario**
If all files in an album are being re-imported, it should not be flagged as a duplicate even when metadata matches. Existing path checks must still work.

**Edge Case 5: Backward compatibility**
Users who upgrade without `duplicate_keys` configured should see identical behavior to previous versions.

---

## 3.1.5 Initial Prompt (300-500 words)

```
You are adding a feature to the beets music management system so users can configure which metadata fields are used to detect duplicate albums and tracks during import.

## Context

Beets is a Python music library manager. During import, it checks whether incoming music already exists in the library by comparing metadata fields. Today, duplicate detection is hardcoded: albums are compared by (albumartist, album) and singletons by (artist, title). Users want to customize these fields, for example by including "format" so FLAC and MP3 copies of the same album are not treated as duplicates.

## Task

Implement a `duplicate_keys` configuration option with these requirements:

1. Add a `duplicate_keys` section to the default configuration (`beets/config_default.yaml`) with:
   - `album: [albumartist, album]` for album duplicate detection
   - `item: [artist, title]` for singleton duplicate detection

2. Refactor the `chosen_ident()` method in `beets/importer.py` for both `ImportTask` and `SingletonImportTask`:
   - Rename it to `chosen_info()`
   - Return a metadata dictionary instead of a tuple
   - Include the fields needed for duplicate detection
   - Ensure it works when the choice flag is ASIS, RETAG, or APPLY

3. Add two class methods to `beets/dbcore/db.py` on `Model`:
   - `field_query(cls, field, pattern, query_cls=MatchQuery)` to build a query for one field
   - `all_fields_query(cls, pats, query_cls=MatchQuery)` to combine multiple field queries into an `AndQuery`

4. Update `find_duplicates()` in `beets/importer.py`:
   - Read the configured field list from `config['import']['duplicate_keys']`
   - Use `chosen_info()` instead of `chosen_ident()`
   - Build the duplicate query using `all_fields_query()`
   - Use `duplicate_keys.album` for albums and `duplicate_keys.item` for singletons

5. Document the new options in `docs/reference/config.rst`.

6. Add tests in `test/test_importer.py` verifying:
   - Default behavior stays the same when `duplicate_keys` is not configured
   - Custom field lists work for albums
   - Custom field lists work for singletons
   - Flexible attributes are handled correctly

## Edge Cases to Handle

- Missing or empty `duplicate_keys` should fall back to defaults
- Fields with `None` values should not break query construction
- Full re-imports (all album files match task paths) should not be flagged as duplicates
- Flexible attributes (custom fields) should resolve correctly

## Acceptance Criteria

- When `duplicate_keys.album` includes "format", importing the same album in different formats should NOT produce a duplicate warning
- When `duplicate_keys` is not set, behavior should match the old logic
- `all_fields_query()` should return an `AndQuery` containing a `MatchQuery` per configured field
- `chosen_info()` should return a dictionary with the fields needed for duplicate detection
- All existing tests should continue to pass

## Files to Modify

- beets/importer.py
- beets/dbcore/db.py
- beets/config_default.yaml
- docs/reference/config.rst
- test/test_importer.py

## Files to Create

- None (all modifications are to existing files)
```

---

Note: This document was edited for clarity, completeness, and flow.
