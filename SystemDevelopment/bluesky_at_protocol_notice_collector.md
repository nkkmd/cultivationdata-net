# Bluesky AT Protocol Notice Collector (Python): JSON Exporter

## 1. Overview

This Python application periodically retrieves notices from a configured Bluesky account through the AT Protocol and saves selected posts as structured JSON. The result can be consumed by other applications or a separate website publisher.

See the companion [Bluesky AT Protocol Notice Collector (JavaScript): Web Viewer](bluesky_at_protocol_notice_collector_js.md) for direct browser-based display.

This complete reference listing is adapted from the original collector. It preserves periodic collection and the JSON schema while strengthening credential handling, input validation, date handling, duplicate filtering and atomic snapshot replacement. It is not a verbatim copy of the original implementation.

## 2. Key Features

- Authenticated author-feed retrieval using the AT Protocol SDK.
- Configurable notice marker, date range and polling interval.
- Account filtering, validated source links and duplicate removal.
- UTF-8 JSON snapshot export with atomic replacement.
- Generic operational logging and delayed retry after errors.

## 3. System Architecture

```text
Bluesky / AT Protocol SDK
          |
          v
Python collector (every 900 seconds after processing)
          |
          v
Filter by author, marker, date and record key
          |
          v
Atomic JSON snapshot -> downstream consumers
```

The collector runs independently of website visitors. The file is local unless an operator deliberately publishes it.

## 4. Source Code

Save as `bluesky_notice_collector.py`. This example requires Python 3.11 or newer.

```python
"""Periodically collect public Bluesky notices into a JSON snapshot."""
import json
import logging
import os
import re
import tempfile
import time
from datetime import datetime, timedelta, timezone
from pathlib import Path
from urllib.parse import quote

from atproto import Client
from dotenv import load_dotenv

CHECK_INTERVAL = 900
NOTICE_FETCH_LIMIT = 50
NOTICE_COUNT = 50
DAYS_RANGE = 90
NOTICE_TAG = "#notice"
JSON_FILE_PATH = Path("output/notice.json")

HANDLE_RE = re.compile(
    r"(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+"
    r"[A-Za-z](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?"
)
POST_RE = re.compile(
    r"at://[^/]+/app\.bsky\.feed\.post/([A-Za-z0-9._~:-]{1,512})"
)


class BlueskyNoticeError(Exception):
    """Notice retrieval or export failed."""


def valid_handle(handle: str) -> bool:
    return (
        isinstance(handle, str)
        and len(handle) <= 253
        and HANDLE_RE.fullmatch(handle) is not None
    )


def is_within_date_range(value: str, now: datetime) -> bool:
    """Use an inclusive UTC calendar-date cutoff and reject future dates."""
    if not isinstance(value, str):
        return False
    try:
        posted = datetime.fromisoformat(value.replace("Z", "+00:00"))
        if posted.tzinfo is None:
            return False
        posted = posted.astimezone(timezone.utc)
        threshold = now.date() - timedelta(days=DAYS_RANGE)
        return posted.date() >= threshold and posted <= now
    except (ValueError, OverflowError):
        return False


def create_post_url(handle: str, uri: str) -> str | None:
    if not valid_handle(handle) or not isinstance(uri, str):
        return None
    match = POST_RE.fullmatch(uri)
    if not match or match.group(1) in (".", ".."):
        return None
    return (
        "https://bsky.app/profile/" + quote(handle, safe="")
        + "/post/" + quote(match.group(1), safe="")
    )


def get_bluesky_client(handle: str, app_password: str) -> Client:
    try:
        client = Client()
        client.login(handle, app_password)
        return client
    except Exception:
        raise BlueskyNoticeError("Authentication failed") from None


def collect_notices(feed, handle: str, now: datetime) -> dict:
    notices = {}
    seen = set()
    for item in feed[:NOTICE_FETCH_LIMIT]:
        post = getattr(item, "post", None)
        author = getattr(getattr(post, "author", None), "handle", None)
        if not valid_handle(author) or author.lower() != handle.lower():
            continue
        record = getattr(post, "record", None)
        text = getattr(record, "text", None)
        timestamp = getattr(record, "created_at", None)
        if not isinstance(text, str) or NOTICE_TAG not in text:
            continue
        if not is_within_date_range(timestamp, now):
            continue
        url = create_post_url(author, getattr(post, "uri", None))
        if url is None or url in seen:
            continue
        seen.add(url)
        notices[str(len(notices))] = {
            "text": text,
            "url": url,
            "datetime": timestamp,
        }
        if len(notices) >= NOTICE_COUNT:
            break
    return notices


def save_to_json(data: dict, file_path: Path) -> None:
    """Replace a completed UTF-8 snapshot; leave the old file on write failure."""
    temporary = None
    try:
        file_path.parent.mkdir(parents=True, exist_ok=True)
        with tempfile.NamedTemporaryFile(
            mode="w", encoding="utf-8", dir=file_path.parent,
            prefix=".notice-", suffix=".tmp", delete=False
        ) as stream:
            temporary = Path(stream.name)
            json.dump(data, stream, ensure_ascii=False, indent=4)
            stream.write("\n")
        os.replace(temporary, file_path)
    except Exception:
        raise BlueskyNoticeError("JSON export failed") from None
    finally:
        if temporary is not None:
            try:
                temporary.unlink(missing_ok=True)
            except OSError:
                logging.warning("Temporary file cleanup failed")


def bsky_get_notice(handle: str, app_password: str) -> None:
    """Poll sequentially; reuse the SDK client after a successful login."""
    client = None
    while True:
        try:
            if client is None:
                client = get_bluesky_client(handle, app_password)
            result = client.get_author_feed(
                actor=handle, limit=NOTICE_FETCH_LIMIT
            )
            if not isinstance(result.feed, list):
                raise BlueskyNoticeError("Unexpected feed structure")
            notices = collect_notices(
                result.feed, handle, datetime.now(timezone.utc)
            )
            save_to_json(notices, JSON_FILE_PATH)
            logging.info("Saved %d notice(s)", len(notices))
        except Exception:
            # Avoid logging raw exceptions, tokens, or post bodies.
            logging.error("Notice collection failed; will retry")
            client = None
        time.sleep(CHECK_INTERVAL)


def main() -> None:
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s - %(levelname)s - %(message)s",
    )
    load_dotenv(dotenv_path=Path(".env"), override=False)
    handle = os.getenv("BLUESKY_HANDLE", "")
    app_password = os.getenv("BLUESKY_PASSWORD", "")
    if not valid_handle(handle) or not app_password:
        raise SystemExit("Configure BLUESKY_HANDLE and BLUESKY_PASSWORD")
    try:
        bsky_get_notice(handle, app_password)
    except KeyboardInterrupt:
        logging.info("Notice collection stopped")


if __name__ == "__main__":
    main()
```

## 5. Configuration and Input

| Setting | Default or example | Purpose |
| --- | --- | --- |
| `BLUESKY_HANDLE` | `example.bsky.social` | Target account and login handle; required environment variable. |
| `BLUESKY_PASSWORD` | Not shown | Revocable app password; required environment variable. |
| `NOTICE_TAG` | `#notice` | Literal notice marker. |
| `CHECK_INTERVAL` | 900 seconds | Delay after each completed or failed collection. |
| `NOTICE_FETCH_LIMIT` | 50 | Requested number of feed entries. |
| `NOTICE_COUNT` | 50 | Maximum number of exported notices. |
| `DAYS_RANGE` | 90 | Inclusive UTC calendar-date cutoff. |
| `JSON_FILE_PATH` | `output/notice.json` | Trusted local destination. |

Use the same tag in both implementations if they are expected to select the same notices. A localized marker can be used instead of `#notice`.

## 6. Feed Retrieval

The SDK logs in using the configured account and calls `client.get_author_feed(actor=handle, limit=NOTICE_FETCH_LIMIT)`, corresponding to `app.bsky.feed.getAuthorFeed`. The client is reused between successful polls. After a failure the example discards the client and retries after the configured interval; exact session refresh behavior is determined by the installed SDK.

The example uses authenticated retrieval to preserve the original Python architecture. Public author-feed access can alternatively be implemented without login through the public AppView endpoint, as shown in the JavaScript guide.

## 7. Notice Extraction and Data Structure

Both reference implementations inspect a single author-feed page in the order returned by the API. A notice must be authored by the configured handle, contain the configured literal text marker, have a valid timestamp within the selected UTC calendar-date window, and have a valid post record key. Duplicate reconstructed post URLs are omitted.

With a range of 90 days, the cutoff is midnight UTC on the date 90 days before the current UTC date (inclusive); timestamps later than the current instant are excluded. This is a calendar-date window, not exactly 90 rolling 24-hour periods.

The marker check is a case-sensitive substring search, not a semantic hashtag/facet parser. For example, a longer string containing the marker can also match. The author-feed endpoint can include reposts and other feed entries; the author check excludes posts by other accounts. It is a handle-based filter, not stable DID-based identity verification.

Each selected entry contains `text`, `url` and `datetime`. The latter is the original creation timestamp rather than the collection time.

## 8. JSON Export

The output is an object indexed by consecutive string keys. For example:

```json
{
  "0": {
    "text": "#notice Scheduled maintenance",
    "url": "https://bsky.app/profile/example.bsky.social/post/3abcdefghijkl",
    "datetime": "2026-11-28T08:30:00Z"
  }
}
```

A successful poll replaces the snapshot even if no notices match (in which case the result is `{}`). A failed retrieval or write does not intentionally replace the previous successful snapshot.

A temporary file in the destination directory is closed before `os.replace()` publishes the complete snapshot. This reduces partial-write risk on supported filesystems, but is not a power-loss durability guarantee or a historical backup. Use a private directory with a single writer.

## 9. Function Reference

| Function | Responsibility |
| --- | --- |
| `valid_handle()` | Check a basic DNS-style handle format. |
| `is_within_date_range()` | Check the UTC date cutoff and exclude future timestamps. |
| `create_post_url()` | Validate a handle and record key, then construct a Bluesky HTTPS link. |
| `get_bluesky_client()` | Authenticate the SDK client. |
| `collect_notices()` | Filter feed entries and assemble JSON-ready data. |
| `save_to_json()` | Write and replace the UTF-8 snapshot. |
| `bsky_get_notice()` | Run the sequential polling loop. |
| `main()` | Load configuration, initialize logging and run the collector. |

## 10. Usage Examples

Create an isolated environment and install the required packages:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install atproto python-dotenv
```

For POSIX systems, start from a trusted private directory and use restrictive permissions (for example, `umask 077`). Configure `BLUESKY_HANDLE` and `BLUESKY_PASSWORD` through a protected environment or a local, access-restricted `.env` file. The password must be an app password; no actual secret belongs in an example, Git repository or shell history.

```dotenv
BLUESKY_HANDLE=example.bsky.social
BLUESKY_PASSWORD=REPLACE_WITH_APP_PASSWORD
```

Exclude credentials and private outputs from version control:

```gitignore
.env
.venv/
output/
*.log
```

Run:

```sh
python bluesky_notice_collector.py
```

Stop with Ctrl+C. For unattended operation, a process supervisor may capture stdout/stderr to a protected log and manage restarts. No administrator privileges are required by the reference example. Review and pin dependency versions for a production deployment.

## 11. Error Handling and Logging

Authentication, network, unexpected feed structure and file failures are handled by the polling loop. It logs a generic failure message, avoids raw exceptions and retries after the configured interval. Successful polls log the number of notices, not their text or credentials. Missing configuration terminates at startup.

The script has no explicit SDK request deadline or exponential backoff; consult the SDK's supported configuration and service rate limits for unattended production use. It no longer creates a hard-coded log file; use the process supervisor if file logging is required.

## 12. Security and Operational Considerations

- Use a dedicated, revocable Bluesky app password, not the primary account password. Keep credentials and session data out of public files, client-side code, logs and source control. Revoke any exposed credentials.
- Load only a trusted local `.env` file; restrict access to it and the output directory. The example uses `override=False` to preserve existing environment values.
- Do not accept arbitrary filesystem paths from remote input. Atomic replacement assumes a trusted directory and one writer. Protect exports and logs from unauthorized access, including on non-POSIX platforms.
- Treat exported post text and metadata as untrusted. JSON is not an HTML sanitizer; consumers must use safe DOM operations and validate URLs before opening or fetching them. Never execute exported text as code or perform unrestricted server-side URL fetches.
- The example constructs only Bluesky HTTPS post links. It does not download remote attachments.
- Use reviewed, compatible and pinned dependencies; monitor security advisories. Avoid verbose SDK diagnostics that could reveal secrets. Apply appropriate timeouts and rate-limit handling for production.
- An authenticated feed may differ from the public view; review moderation, attribution, privacy, deletion and redistribution requirements before publishing snapshots.

## 13. Comparison with the JavaScript Implementation

| Aspect | Python | JavaScript |
| --- | --- | --- |
| Execution | Long-running Python process | Browser, once per page load |
| API access | Authenticated AT Protocol SDK | Unauthenticated public AppView |
| Input | Configured account, tag, interval | Configured account, tag |
| Feed window | Up to 50 entries per poll | Up to 50 entries per page load |
| Notice selection | Up to 50 matching posts | Up to 3 matching posts |
| Output | UTF-8 JSON snapshot | DOM elements |
| Persistence | Local file, overwritten on success | No application-level persistence |
| Failure | Preserve last snapshot on request/write failure; retry later | Show an unavailable message without blocking other page functions |
| Main use | Scheduled collection and reuse | Lightweight notice display on a website |

## 14. Limitations and Future Improvements

- Only the first feed page is inspected. Older notices can be missed even if they fall within the date range.
- The selected records are not guaranteed to be in global chronological order; the service's feed order is preserved.
- The marker is a literal substring rather than a parsed hashtag facet.
- Handles can change; use a verified DID-based identity model if stable identity is required.
- The example does not reconstruct all moderation labels or verify the authenticity of the original content independently of the API.
- The examples collect text, source URLs and creation timestamps, not attachments or a complete archive. Deleted or edited posts can affect subsequent results.

Further improvements include cursor pagination, DID-based filtering, a configurable SDK timeout, exponential backoff, monitored scheduling and optional historical snapshots. The original direct file write and hard-coded system log path are deliberately not retained.

## 15. Troubleshooting

| Symptom | Checks |
| --- | --- |
| Missing configuration | Verify the environment or protected local `.env` file. |
| Repeated collection failure | Check app-password validity, network access, API availability and SDK compatibility. |
| Empty snapshot | Verify the marker, author, date cutoff and first-page feed contents. |
| Snapshot not updated | Check output directory permissions, disk capacity and application logs. |
| Notices older than the feed page are missing | Pagination is not implemented. |

## 16. Dependencies

- Python 3.11+ and standard library: `json`, `logging`, `os`, `re`, `tempfile`, `time`, `datetime`, `pathlib`, `urllib.parse`.
- `atproto`: AT Protocol SDK.
- `python-dotenv`: local environment-file loading.

The standard-library UTC timezone replaces the original `pytz` dependency.

## 17. References

- [AT Protocol documentation](https://atproto.com/)
- [Bluesky: app.bsky.feed.getAuthorFeed](https://docs.bsky.app/docs/api/app-bsky-feed-get-author-feed)
- [AT URI scheme](https://atproto.com/specs/at-uri-scheme)
- [Python SDK for AT Protocol](https://github.com/MarshalX/atproto)
- [Python: os.replace](https://docs.python.org/3/library/os.html#os.replace)
- [Companion JavaScript documentation](bluesky_at_protocol_notice_collector_js.md)

---
- Created: 2024-10-26
- Updated: 2026-11-29
