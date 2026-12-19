# Offline Field Library

A local dashboard for finding a manual, map or field guide when you don't have a connection. It groups files by subject and builds a searchable index on the drive. Kiwix serves larger archives such as Wikipedia separately.

**This is a [fork](https://github.com/aeasley77/offline-field-library) of the source, not a populated drive.** The [technical case study](docs/Offline_Field_Library_Technical_Case_Study.pdf) describes the full setup. The category folders here contain source notes, not the reference collection.

## Try the dashboard from source

The bundled copy of `pypdf` has truncated files. A normal launch fails while importing the PDF reader. To try browsing and text search without it, use a **fresh test checkout** with Git and Python 3.13 with SQLite FTS5. Leave any working library alone.

On macOS or Linux:

```sh
git clone https://github.com/JohnLHolloway/offline-field-library.git
cd offline-field-library
mv app/vendor app/vendor.disabled
python3 -S app/server.py
```

Open <http://127.0.0.1:8765> on the same computer and search for `sources`. To try your own document, stop the server with Ctrl+C, put a trusted text file in `content/other/` and restart the server to rebuild the index. Keep the server on loopback. Don't commit the temporary rename or your documents.

This bypasses the vendored reader and skips Python site packages. Don't count on PDF text search with this setup. Even with a working reader, image-only scans need OCR.

## Using an assembled portable drive

With the matching [runtime files](app/runtime/README.md) and content already installed, double-click `Start Library.command` on macOS or `Start Library.bat` on Windows 10 or newer (x64). Keep the launcher window open. The [dashboard](http://127.0.0.1:8765) and [Kiwix](http://127.0.0.1:8081) run on the computer the drive is plugged into. Kiwix needs its own executable and a ZIM archive.

| What you need | Where to look |
| --- | --- |
| Platform support and indexing limits | [Application notes](app/README.md) |
| Adding references and backing up the drive | [Update guide](UPDATE%20GUIDE.md) |
| North Carolina map files | [Map guide](app/MAP%20GUIDE.md) |
| Design decisions and inventory | [Project handoff](PROJECT%20HANDOFF.md) |

Keep downloaded documents, map tiles, ZIM archives, runtimes, the generated database and backups out of Git. Record where each document came from in the category's `SOURCES.md` file, for example [radio](content/radio/SOURCES.md). Back up the drive separately.

## Limits and licensing

The map is for reference. There are no live alerts, shelter updates, routing or GPS navigation. Check safety-critical material against current official guidance before taking it offline.

There is no project-wide license in this checkout. The [pypdf license](app/vendor/pypdf-6.21.4.dist-info/licenses/LICENSE) applies to that dependency. Check permissions separately before redistributing source or reference material.

[John Holloway's projects and notes](https://www.johnholloway.us/)
