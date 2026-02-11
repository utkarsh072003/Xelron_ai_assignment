# Part 3: Prompt Preparation

### 3.1.1 Repository Context
Beets is an open-source music library management tool mainly used by audiophiles and users who maintain large digital music collections. It provides a centralized and programmatic way to organize audio files that are often poorly tagged or inconsistently structured. Developed in Python, Beets acts as a bridge between raw music files and a structured database by converting unorganized metadata into a clean and searchable format. One of its primary goals is to automate music tagging by matching local files with authoritative sources such as the MusicBrainz database. Along with metadata correction, it also supports automatic file renaming, folder organization, and cleanup operations through a command-line interface.

The typical users of Beets are individuals who require more control and accuracy than traditional media players provide. These users often rely on strict naming rules and consistent metadata so that every track contains correct information about artist, album, release year, and genre. The main problem Beets solves is the inconsistency found in digital music metadata, especially when files come from different platforms or sources. By using SQLAlchemy, Beets maintains a searchable SQLite database that stores information about all media items. Its design is modular, meaning that the core system manages database operations and file handling, while additional functionality can be added through plugins. These plugins allow features such as lyric downloading, replay gain calculation, or album artwork embedding. Overall, Beets converts an unorganized music collection into a structured and reliable digital archive.

### 3.1.2 Pull Request Description
Pull Request #3883 introduces the `origin` metadata field as a permanent and standard attribute within the Beets library system. Before this change, information about where a music file originated from was handled inconsistently, which could result in loss of data during import. Many users prefer to keep track of the source of their music, whether it was purchased from Bandcamp, downloaded from a specific online store, or obtained through promotional distribution. Although this information sometimes existed in raw metadata tags such as ID3, Beets did not previously include a dedicated column in its internal database to store it.

Previously, the system treated `origin` as a flexible attribute. Flexible attributes in Beets are not indexed by default and may not always persist during import unless explicitly configured by the user. This pull request changes that behavior by adding `origin` directly to the core library schema. The importer is now responsible for detecting origin-related tags like `ORIGIN` or `SOURCEMEDIA` and mapping them automatically to the internal field. This ensures consistency between the metadata stored in audio files and the data maintained in the Beets database. Additionally, the change enables two-way synchronization. When a user updates the origin through the command line, the modification is saved in the database and written back into the file’s metadata tags, ensuring that the information remains attached to the file even outside the Beets environment.

### 3.1.3 Acceptance Criteria
* When importing a file that already contains an `ORIGIN` metadata tag, the value should be stored correctly in the Beets database and visible using the command `beet ls -f '$origin'`.
* The importer should check multiple possible tag keys (such as `ORIGIN`, `SOURCE`, or `SOURCEMEDIA`) and use the first available value for the internal `origin` field.
* Running the command `beet modify origin=NewSource` must update the value in the database and make it immediately searchable.
* After executing the `beet write` command, the origin value stored internally should be written back into the file’s metadata tags (ID3v2 for MP3 files and Vorbis comments for FLAC files).
* Files that do not contain origin information should still import successfully, with the field assigned a `None` value.

### 3.1.4 Edge Cases
* **Case 1: Conflicting Tags:** If a file contains both `ORIGIN` and `SOURCEMEDIA` tags with different values, the system should follow a defined priority rule, for example giving preference to the `ORIGIN` tag.
* **Case 2: Read-Only Filesystem:** When files are stored on a read-only medium, the system should allow updates in the local database while safely catching and logging an `IOError` during the tag-writing process instead of crashing.
* **Case 3: Character Encoding:** The implementation must correctly handle non-ASCII or special characters in the origin field, ensuring that database storage and CLI display work without errors.

### 3.1.5 Initial Prompt
"You are a Senior Python Developer working on the Beets music library manager. Your task is to implement support for a new metadata field named 'origin', which represents the source or distribution platform of a music file. The goal is to make this field a permanent, searchable, and standard attribute within the library core.

**Repository Context:**  
Beets is a command-line music organization tool that uses SQLAlchemy to manage its database. The system extracts metadata from audio files, matches it with external databases, and stores the results in an SQLite database.

**Tasks to Implement:**  
1. **Database Schema Update:** Update `beets/library.py` by adding 'origin' as a fixed attribute in the `Item` class. The field should be defined as a string using Beets’ internal type system, similar to existing fields like 'genre' or 'comments'.  
2. **Metadata Extraction:** Modify `beets/autotag/hooks.py` so that the importer checks for raw tags such as `ORIGIN` or `SOURCEMEDIA` and assigns them to the `ItemInfo` object.  
3. **CLI & Query Support:** Register the new field so users can search and query it using commands like `beet ls origin:Bandcamp` or reference it through `$origin` in path formats.  
4. **Tag Synchronization:** Update the tag-writing logic (for example in `beets/mediafile.py` or related write-back hooks) so that any changes made to the origin field in the database are written back to the physical file when `beet write` is executed.

**Technical Requirements:**  
* **Consistency:** Follow the structure and design pattern used by existing metadata fields to maintain code consistency.  
* **Error Handling:** Address the edge cases described earlier, especially handling read-only files without crashing the system.  
* **Empty Values:** If no origin information is available, store `None` in the database.  
* **Testing:** Create a new test file named `test/test_origin_metadata.py` that:
    * Mocks an audio file containing an `ORIGIN` tag.
    * Runs the file through the importer.
    * Verifies that the library item stores the correct origin value.
    * Updates the origin and confirms the change persists after reloading the library.

Ensure that the implementation remains backward compatible so that existing users do not need to perform manual database migration steps."

---

### Integrity Declaration
I declare that all written content in this assessment reflects my own understanding and analysis. The explanations and documentation have been written independently and represent my personal interpretation of the technical concepts discussed above.
