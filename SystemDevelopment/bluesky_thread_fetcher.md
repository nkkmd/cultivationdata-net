# Bluesky Thread Fetcher (Python): JSON Exporter

## 1. Overview

BlueskyThreadFetcher is a Python module designed to retrieve threads from Bluesky and save selected posts as structured JSON files. It collects post text, timestamps, and metadata for images, videos, and external links in a reusable format.

This implementation is intended for offline processing, data export, and integration with other applications. The companion [Bluesky Thread Fetcher (JavaScript): Web Viewer](bluesky_thread_fetcher_js.md) retrieves public thread data directly in the browser and renders it as HTML without saving a JSON file.

## 2. Key Features

- Authentication using the `atproto` client.
- Retrieval of a thread identified by an AT URI.
- Recursive extraction of posts by the selected author.
- Structured JSON output containing text, timestamps, and available media metadata.
- UTF-8 file output, atomic snapshot replacement, and automatic creation of parent directories.
- Custom exceptions and console or optional file logging.

## 3. System Architecture

```text
AT URI + account credentials
            |
            v
Authenticated atproto client
            |
            v
      Thread response
            |
            v
Recursive author-filtered extraction
            |
            v
      ThreadContent objects
            |
            v
       UTF-8 JSON file
```

The JSON file is a snapshot of the data returned at retrieval time. Images and videos themselves are not downloaded; their remote URLs are stored. Availability of those resources is not guaranteed after export.

## 4. Source Code

The following complete listing retains the original export format and adds credential-safe error handling, per-export state reset, basic URI validation, and atomic file replacement. It is a documentation example, not a change to a deployed application.

Save the complete listing below as `bluesky_thread_fetcher.py`. It preserves the original implementation's processing behavior, classes, and methods, with a generalized example URI and concise English comments and docstrings. Review the limitations described below before using it for repeated or production exports.

```python
"""Fetch Bluesky threads and save their contents as structured JSON files."""

from atproto import Client
from atproto.exceptions import AtProtocolError
import json
import logging
from pathlib import Path
from typing import Dict, List, Optional
import re
import tempfile
import os
import sys
from dotenv import load_dotenv


class BlueskyError(Exception):
    """Base exception for Bluesky-related operations."""
    pass


class AuthenticationError(BlueskyError):
    """Authentication-related error."""
    pass


class ThreadFetchError(BlueskyError):
    """Thread retrieval or processing error."""
    pass


class FileOperationError(BlueskyError):
    """File system operation error."""
    pass


class ThreadContent:
    """Structured content of an individual post."""

    def __init__(self, text: str, created_at: str):
        self.text = text
        self.created_at = created_at
        self.images: List[Dict[str, str]] = []
        self.video: List[Dict[str, str]] = []
        self.external_link: List[Dict[str, str]] = []

    def to_dict(self) -> Dict:
        """Convert post content to a dictionary for JSON serialization."""
        content_dict = {
            "text": self.text,
            "datetime": self.created_at
        }
        if self.images:
            content_dict["images"] = self.images
        if self.video:
            content_dict["video"] = self.video
        if self.external_link:
            content_dict["external"] = self.external_link
        return content_dict


class BlueskyThreadFetcher:
    """Retrieve a Bluesky thread and save it as a JSON file."""

    def __init__(
        self,
        username: str,
        password: str,
        output_path: Path,
        log_path: Optional[Path] = None
    ):
        if not all([username, password, output_path]):
            raise ValueError("username, password, and output_path are required parameters")

        self.username = username
        self.password = password
        self.output_path = Path(output_path)
        self._setup_logging(log_path)
        self.client: Optional[Client] = None
        self.thread_contents: Dict[str, ThreadContent] = {}

    def _setup_logging(self, log_path: Optional[Path]) -> None:
        """Configure console logging and optional file logging."""
        self.logger = logging.getLogger(__name__)
        self.logger.setLevel(logging.INFO)

        formatter = logging.Formatter(
            '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
        )

        console_handler = logging.StreamHandler()
        console_handler.setFormatter(formatter)
        self.logger.addHandler(console_handler)

        if log_path:
            try:
                log_path.parent.mkdir(parents=True, exist_ok=True)
                file_handler = logging.FileHandler(
                    log_path,
                    encoding='utf-8'
                )
                file_handler.setFormatter(formatter)
                self.logger.addHandler(file_handler)
            except Exception as e:
                self.logger.warning("Failed to set up optional file logging")

    def _authenticate(self) -> None:
        """Initialize the client and authenticate with Bluesky."""
        try:
            client = Client()
            client.login(self.username, self.password)
            self.client = client
            self.logger.info("Authentication successful")
        except Exception:
            raise AuthenticationError("Failed to authenticate") from None

    def _extract_thread_content(
        self,
        thread: any,
        author_handle: str,
        count: int = 0
    ) -> int:
        """Extract matching posts recursively and return the updated counter."""
        if not hasattr(thread, 'post') or not thread.post:
            return count

        post = thread.post
        if not hasattr(post, 'author') or post.author.handle != author_handle:
            return count

        if not hasattr(post, 'record') or not post.record.text:
            return count

        content = ThreadContent(
            post.record.text,
            post.record.created_at
        )

        if hasattr(post, 'embed') and post.embed:
            # Process images.
            if hasattr(post.embed, 'images'):
                for img in post.embed.images:
                    content.images.append({
                        "alt": img.alt,
                        "fullsize": img.fullsize
                    })

            # Process video.
            if hasattr(post.embed, 'playlist'):
                content.video.append({
                    "alt": post.embed.alt,
                    "playlist": post.embed.playlist
                })

            # Process external links.
            if hasattr(post.embed, 'external'):
                content.external_link.append({
                    "title": post.embed.external.title,
                    "uri": post.embed.external.uri
                })

        self.thread_contents[str(count)] = content
        count += 1

        # Process replies recursively.
        if hasattr(thread, 'replies'):
            for reply in (thread.replies or []):
                count = self._extract_thread_content(
                    reply,
                    author_handle,
                    count
                )
        return count

    def _save_to_json(self) -> None:
        """Serialize the extracted posts to a UTF-8 JSON file."""
        try:
            self.output_path.parent.mkdir(parents=True, exist_ok=True)
            output_data = {
                key: content.to_dict()
                for key, content in self.thread_contents.items()
            }

            # Write a private temporary file in the destination directory.
            # os.replace publishes the completed snapshot atomically on supported filesystems.
            temp_path = None
            try:
                with tempfile.NamedTemporaryFile(
                    mode="w", encoding="utf-8", dir=self.output_path.parent,
                    prefix=".thread-", suffix=".tmp", delete=False
                ) as f:
                    temp_path = Path(f.name)
                    json.dump(output_data, f, ensure_ascii=False, indent=4)
                os.replace(temp_path, self.output_path)
            finally:
                if temp_path is not None:
                    temp_path.unlink(missing_ok=True)
            self.logger.info("JSON file saved successfully")
        except Exception:
            raise FileOperationError("Failed to save JSON") from None

    def fetch_and_save_thread(self, thread_uri: str) -> None:
        """Authenticate if necessary, retrieve a thread, and save its content."""
        try:
            # This example intentionally accepts handle-based post URIs only.
            match = re.fullmatch(
                r"at://([A-Za-z0-9-]+(?:\.[A-Za-z0-9-]+)+)/"
                r"app\.bsky\.feed\.post/([A-Za-z0-9._~:-]{1,512})",
                thread_uri
            )
            if not match or match.group(2) in (".", ".."):
                raise ValueError("Expected a handle-based post AT URI")
            author_handle = match.group(1)
            self.thread_contents.clear()
            self.logger.info("Starting thread fetch")

            if not self.client:
                self._authenticate()

            thread_data = self.client.get_post_thread(uri=thread_uri)
            self._extract_thread_content(thread_data.thread, author_handle)
            self._save_to_json()
            self.logger.info("Thread fetch and save completed")

        except AuthenticationError:
            raise ThreadFetchError("Failed to authenticate") from None
        except AtProtocolError:
            raise ThreadFetchError("Failed to fetch thread") from None
        except (FileOperationError, ValueError):
            raise
        except Exception:
            raise ThreadFetchError("Failed to process thread") from None


def main():
    """Load credentials and retrieve a thread using the configured AT URI."""
    load_dotenv(dotenv_path=Path(".env"), override=False)
    username = os.getenv("BLUESKY_USERNAME")
    password = os.getenv("BLUESKY_PASSWORD")

    if not all([username, password]):
        raise ValueError("Environment variables BLUESKY_USERNAME and BLUESKY_PASSWORD are required")

    output_path = Path('output/thread.json')
    log_path = Path('logs/fetch.log')

    try:
        fetcher = BlueskyThreadFetcher(
            username=username,
            password=password,
            output_path=output_path,
            log_path=log_path
        )
        fetcher.fetch_and_save_thread(
            'at://example.bsky.social/app.bsky.feed.post/3abcdefghijkl'
        )

    except (ValueError, BlueskyError) as e:
        logging.error("Export failed")
        sys.exit(1)
    except KeyboardInterrupt:
        logging.info("Operation cancelled by user")
        sys.exit(0)
    except Exception as e:
        logging.error("Export failed")
        sys.exit(1)


if __name__ == '__main__':
    main()
```

## 5. Configuration and Input

Install the external dependencies in a suitable Python environment:

```bash
python -m pip install atproto python-dotenv
```

Set the credentials through environment variables or a local `.env` file. Use a dedicated app password where supported; do not commit the file or expose credentials in published source code.

```dotenv
BLUESKY_USERNAME=example.bsky.social
BLUESKY_PASSWORD=your_app_password
```

| Setting | Purpose |
| --- | --- |
| `username` | Account used to authenticate with Bluesky. |
| `password` | Credential used for authentication. |
| `output_path` | Destination JSON file, provided as a `Path`. |
| `log_path` | Optional log file path, provided as a `Path`. |
| `thread_uri` | AT URI of the selected post. |

An example AT URI is `at://example.bsky.social/app.bsky.feed.post/3abcdefghijkl`. Replace the handle and record key with those of an actual post. The account used for authentication and the target author need not be the same. This implementation derives the target author's handle from the AT URI and compares it to returned handle strings; a DID-based authority is not handled correctly by that filter.

## 6. Thread Retrieval

`fetch_and_save_thread()` initializes and authenticates the client if needed, calls `get_post_thread(uri=thread_uri)`, extracts the handle from the URI, processes the returned thread, and writes the result. Unlike the JavaScript viewer, the Python implementation uses the client's default thread-retrieval parameters; it does not explicitly request a reply depth or parent height.

## 7. Thread Extraction and Data Structure

### 7.1 Recursive traversal

`_extract_thread_content()` visits the selected node and recursively processes its replies. A node is excluded if the post is unavailable, the author handle does not match, or the post text is empty. In this implementation, exclusion also stops traversal of that node's descendants. The resulting sequence follows the reply-tree traversal order, not necessarily chronological order.

### 7.2 Output JSON format

`ThreadContent.to_dict()` returns `text` and `datetime`, and adds media fields only when populated. Each included post is keyed by a sequential string index.

```json
{
    "0": {
        "text": "Post content 1",
        "datetime": "2024-01-01T12:00:00Z"
    },
    "1": {
        "text": "Post content 2",
        "datetime": "2024-01-01T12:05:00Z",
        "images": [
            {
                "alt": "Image description",
                "fullsize": "https://example.com/image.jpg"
            }
        ]
    },
    "2": {
        "text": "Post content 3",
        "datetime": "2024-01-01T12:10:00Z",
        "video": [
            {
                "alt": "Video description",
                "playlist": "https://example.com/video.m3u8"
            }
        ]
    },
    "3": {
        "text": "Post content 4",
        "datetime": "2024-01-01T12:15:00Z",
        "external": [
            {
                "title": "Link title",
                "uri": "https://example.com/"
            }
        ]
    }
}
```

## 8. Media Processing

| Field | Stored metadata |
| --- | --- |
| `images` | Alternative text (`alt`) and full-size image URL (`fullsize`). |
| `video` | Alternative text (`alt`) and HLS playlist URL (`playlist`). |
| `external` | Link title (`title`) and URL (`uri`). |

The implementation checks the top-level embed for these fields. It does not recursively inspect nested media embeds, reconstruct quoted posts or rich-text facets, or save media files.

## 9. JSON Export

The exporter serializes the extracted posts using `json.dump()` with UTF-8, four-space indentation, and `ensure_ascii=False`. It writes to a temporary file in the destination directory and then uses `os.replace()` to replace the previous snapshot. Temporary files are created with restrictive permissions on POSIX systems. This reduces the risk of publishing a partially written snapshot; it is not a backup or a guarantee of durability across power loss. Use a private, trusted destination directory and retain backups if previous snapshots must be preserved.

## 10. Class and Method Reference

### 10.1 Custom exception classes

```text
BlueskyError
├── AuthenticationError
├── ThreadFetchError
└── FileOperationError
```

### 10.2 ThreadContent

Holds individual post content in `text`, `created_at`, `images`, `video`, and `external_link`. Its `to_dict()` method converts these attributes into the output schema.

### 10.3 BlueskyThreadFetcher

| Method | Responsibility |
| --- | --- |
| `__init__()` | Validate required parameters, initialize the client state and logging. |
| `_setup_logging()` | Configure console and optional file logging. |
| `_authenticate()` | Create the `atproto` client and log in. |
| `_extract_thread_content()` | Filter posts and recursively extract content. |
| `_save_to_json()` | Serialize and write the collected posts. |
| `fetch_and_save_thread()` | Coordinate the complete retrieval and export process. |
| `main()` (module function) | Load environment variables and execute the example export. |

## 11. Usage Examples

### 11.1 Run as a script

Configure the `.env` file, change the example AT URI in `main()`, and run:

```bash
python bluesky_thread_fetcher.py
```

The default output is `output/thread.json`; the default log path is `logs/fetch.log`.

### 11.2 Use as a Python module

```python
import os
from pathlib import Path
from dotenv import load_dotenv
from bluesky_thread_fetcher import BlueskyThreadFetcher

load_dotenv(dotenv_path=Path(".env"), override=False)

fetcher = BlueskyThreadFetcher(
    username=os.environ['BLUESKY_USERNAME'],
    password=os.environ['BLUESKY_PASSWORD'],
    output_path=Path('output/thread.json'),
    log_path=Path('logs/fetch.log')
)
fetcher.fetch_and_save_thread(
    'at://example.bsky.social/app.bsky.feed.post/3abcdefghijkl'
)
```

## 12. Error Handling and Logging

| Condition | Current behavior |
| --- | --- |
| Missing required parameters | Raises `ValueError`. |
| Authentication error | Raises `AuthenticationError` internally, then wraps it as `ThreadFetchError` in the public method. |
| Retrieval or processing error | Raises `ThreadFetchError`. |
| File operation error | Raises `FileOperationError`. |
| Optional log file cannot be initialized | Logs a warning and continues. |

Logs are sent to the console and optionally to a UTF-8 log file. The format is:

```text
%(asctime)s - %(name)s - %(levelname)s - %(message)s
```

## 13. Security and Operational Considerations

- Use a dedicated, revocable Bluesky app password rather than the primary account password. Inject credentials through environment variables or a local, access-restricted `.env` file in a trusted working directory; the example explicitly loads that file without overriding existing environment variables. Never publish it, access tokens, session data, or logs containing secrets.
- Exclude `.env`, private exports and logs from Git before running the example. On POSIX systems, create private directories and use restrictive permissions (for example, `umask 077`); on other platforms, configure equivalent access controls. Existing files may need their permissions corrected separately.
- Use trusted, locally configured output and log paths; do not derive them from arbitrary user input. The example can replace an existing output file. It is not designed for hostile shared directories, concurrent writers or arbitrary server-side file paths.
- The example avoids logging raw authentication/API exceptions or supplied URIs. Third-party library debug logging may still disclose sensitive data; do not enable it in production without review. Revoke and replace any exposed app password.
- Exported text and URLs are untrusted data. JSON serialization is not HTML escaping or URL validation. Do not inject it into HTML or JavaScript source, execute it, or fetch arbitrary exported URLs from a server. Validate URLs and use safe DOM APIs when displaying exports; enforce destination allowlists and network restrictions for any server-side media retrieval.
- Install reviewed, compatible versions of dependencies in an isolated environment; pin and audit versions in production. Respect service rate limits, moderation, rights and privacy. Review exports before publishing them, particularly when using authenticated access, and account for later edits/deletions.

The listing is a security-conscious documentation example, not an assertion that every deployment is secure.

## 14. Comparison with the JavaScript Implementation

| Aspect | Python Thread Fetcher | JavaScript Thread Viewer |
| --- | --- | --- |
| Execution environment | Python runtime | Web browser |
| API access | Authenticated `atproto` client | Unauthenticated public AppView HTTP GET |
| Input | AT URI | Record key and configured handle |
| Main output | JSON file | Dynamically rendered HTML |
| Intermediate data | `ThreadContent` objects | Plain JavaScript objects |
| Author selection | Author handle from input URI | Configured author or all returned authors |
| Traversal through excluded posts | Stops at excluded node | Continues through descendant replies |
| Media handling | Saves media metadata | Displays remotely hosted media |
| Post relationships | Not included in output schema | Stores post, parent, and root URIs |
| Logging | Console and optional log file | Browser console and page error message |
| Data persistence | Local JSON snapshot | None by default |
| Dependencies | Python packages and standard library | Browser APIs and hls.js for current video rendering |

The two implementations serve different purposes. The Python version is appropriate when a reusable snapshot is required. The JavaScript version is appropriate when a website should display the currently available contents of a Bluesky thread without a separate export and upload procedure.

## 15. Limitations and Future Improvements

- Only posts matching the handle extracted from the input URI are included; excluded nodes also prune their descendants.
- Empty-text posts are skipped, even if media is present.
- Ancestor posts are not traversed, and no explicit reply depth or pagination is implemented.
- Handle-based matching does not support DID authorities directly and is sensitive to handle changes.
- Post, parent, and root URIs and author handles are not included in the exported schema.
- Media metadata is stored, but the referenced media files are not downloaded.
- The example clears `thread_contents` before each valid retrieval. Multiple instances may still add duplicate logging handlers to the shared logger.
- The recursion tolerates null replies but assumes non-null replies are iterable.
- There is no explicit retry, complete response schema validation, or power-loss durability guarantee.

Possible extensions include DID-based identity comparison, independent traversal and filtering, richer embed handling, bounded traversal, and more robust logging configuration. These are improvement proposals, not features of the current code.

## 16. Troubleshooting

| Problem | Checks and possible remedies |
| --- | --- |
| Authentication failure | Check credentials, app password, and network connectivity. |
| Thread retrieval failure | Confirm the AT URI, availability, client version, and rate limits. |
| Empty or incomplete JSON | Check the handle, text content, reply-tree filtering, and API response limits. |
| File operation failure | Check destination path, write permissions, and available disk space. |
| Duplicate logs | Review shared logger configuration when creating multiple instances. |

## 17. Dependencies and References

### External Python packages

- `atproto`
- `python-dotenv`

### Python standard library

- `json`, `logging`, `pathlib`, `typing`, `re`, `tempfile`, `os`, `sys`.

### References

- [Bluesky Thread Fetcher (JavaScript): Web Viewer](bluesky_thread_fetcher_js.md)
- [Bluesky HTTP API: app.bsky.feed.getPostThread](https://docs.bsky.app/docs/api/app-bsky-feed-get-post-thread)
- [AT Protocol: AT URI Scheme](https://atproto.com/specs/at-uri-scheme)
- [atproto Python SDK](https://atproto.blue/)
- [python-dotenv](https://pypi.org/project/python-dotenv/)
- [Python: json](https://docs.python.org/3/library/json.html)
- [Python: logging](https://docs.python.org/3/library/logging.html)

---
- Created: 2024-10-28
- Updated: 2026-11-29
