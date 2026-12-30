# Privacy and data handling — VidPickX 3.0.0

> Browser-only 3.0.0 is the first public edition. Full Edition is planned for a separate later release.

[한국어](PRIVACY_KO.md)

Browser-only processes media in the browser without a VidPickX account or cloud backend. Download requests go to source sites and media servers. New installs default to site-specific access; all HTTP/HTTPS access is an explicit option. The later Full Edition adds an optional local Windows Native engine; Native network access is separate. Native-specific processing described below applies only to Full Edition and is not included in Browser-only.

| Data | Processing and storage |
|---|---|
| Tab URL, media URLs, selected posts | Detection and saving; queued jobs retain a snapshot of selected data in extension session storage |
| Job titles and progress | Session storage; terminal records older than 24 hours are eligible for removal at the next idle queue reconciliation |
| Language, folder handle, launch mode | Extension IndexedDB and chrome.storage.local |
| Job destination binding | Extension IndexedDB: job UUID, creation time, reservation/binding state and destination descriptor (direct folder handle, browser Downloads mode, or Native folder token and name). Only the binding UUID crosses the message/session-storage boundary for the destination descriptor. |
| BAND text, author, date, URL, attachments | Saved to the selected folder at the user's request; may contain personal data |
| Direct folder video staging (File System Access) | Browser-private OPFS; video bytes are staged before final destination creation. A completed stage is normally removed after successful delivery; a failed attempt is cleaned up when writer release and safe cleanup are established. |
| Browser Downloads / Native-folder fallback (Native only in Full) | Browser-private OPFS; media is staged before delivery through the browser or Native folder writer. Logical metadata and filename placeholders may remain. |
| Native folder settings (Full only) | LOCALAPPDATA/VideoDownloader/folders.json; folder tokens and paths |
| Native processing (Full only) | Temporary folder and remote media requests; new yt-dlp disk caching is disabled |

## Job destination retention

A queued job uses its bound destination rather than later folder settings. Binding cleanup depends on queue reconciliation and safe matching of records. Valid orphan bindings at least 24 hours old may be eligible for cleanup only when no worker or conflicting job/payload reference remains; a valid bound payload-only orphan may also be reconciled under these safeguards. Uncertain or invalid records may remain. This is eligibility, not a guaranteed deletion deadline.

## Temporary media retention and storage use

Direct folder video staging and both fallback delivery paths may retain some or all temporary media bytes when delivery or writer release is uncertain, abort or cleanup fails, or the browser or process crashes or is forcibly terminated. Retained or orphaned stages may consume browser storage; direct staging can require additional temporary disk space. Normal cleanup is not a guarantee of deletion, and no fixed retention period or automatic orphan cleanup is promised for these payloads. Final destination placeholders may also remain after a failure during final file creation, copy or commit. Existing destination files are not automatically deleted or reused to recover from these failures. Native extraction also uses temporary local files; abnormal termination may leave files behind. The 24-hour job-record rule above is not a retention limit for media payloads or user-saved files.

VidPickX limits error output to known product messages or numeric HTTP status; unknown raw errors are replaced with a generic message. This does not automatically erase browser-owned history, pre-existing caches/logs, files left by forced termination, or files saved by the user. Chrome product acceptance was completed; full retention/compatibility across all browsers and failure conditions is not certified. This is a technical disclosure, not legal or security certification.
