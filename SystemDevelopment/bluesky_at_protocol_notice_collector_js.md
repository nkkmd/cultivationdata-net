# Bluesky AT Protocol Notice Collector (JavaScript): Web Viewer

## 1. Overview

This client-side JavaScript application retrieves public notices from a configured Bluesky account through the AT Protocol and displays them as short links on a web page. It requires neither account credentials nor an application server for retrieval.

See the companion [Bluesky AT Protocol Notice Collector (Python): JSON Exporter](bluesky_at_protocol_notice_collector.md) for periodic collection and persistent JSON output.

The complete reference listing below is adapted from an existing browser-side notice script. It retains public feed retrieval, date filtering and compact display while adding author and record-key validation, a bounded response, request timeout, generic error handling and configurable presentation. It is not a verbatim copy of a deployed script. The original uses a Japanese notice marker and Japanese date formatting; the reference example uses neutral settings.

## 2. Key Features

- Public Bluesky AppView retrieval without credentials.
- Configurable notice marker, date range and display limit.
- Account filtering, validated source links and duplicate removal.
- Safe DOM construction and Unicode-aware text shortening.
- Non-blocking page integration with bounded retrieval.

## 3. System Architecture

```text
Browser opens website
          |
          v
Public Bluesky AppView (getAuthorFeed)
          |
          v
Filter by author, marker, date and record key
          |
          v
Safe DOM nodes in the notice container
```

The viewer requests notices when the page loads. It does not periodically poll or write a JSON file.

## 4. Source Code

Save as `js/notice.js`.

```javascript
(function () {
    'use strict';

    const BSKY_NOTICE_HANDLE = 'example.bsky.social';
    const BSKY_AUTHOR_FEED_URL =
        'https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed';
    const NOTICE_TAG = '#notice';
    const MAX_ITEMS = 3;
    const NOTICE_FETCH_LIMIT = 50;
    const NOTICE_DAYS_RANGE = 90;
    const MAX_RESPONSE_BYTES = 4 * 1024 * 1024;
    const REQUEST_TIMEOUT_MS = 15000;
    const DISPLAY_LOCALE = 'en-GB';
    const DISPLAY_TIME_ZONE = 'UTC';

    function validHandle(value) {
        return typeof value === 'string' && value.length <= 253 &&
            /^(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+[A-Za-z](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$/.test(value);
    }

    function isWithinNoticeDateRange(value, now = new Date()) {
        // Reject missing offsets; compare calendar dates in UTC.
        if (typeof value !== 'string' ||
            !/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(?:\.\d+)?(?:Z|[+-]\d{2}:\d{2})$/.test(value)) {
            return false;
        }
        const posted = new Date(value);
        if (!Number.isFinite(posted.getTime()) || posted > now) return false;
        const threshold = new Date(now.getTime());
        threshold.setUTCHours(0, 0, 0, 0);
        threshold.setUTCDate(threshold.getUTCDate() - NOTICE_DAYS_RANGE);
        return posted >= threshold;
    }

    function createPostUrl(handle, uri) {
        if (!validHandle(handle) || typeof uri !== 'string') return null;
        const match = /^at:\/\/[^/]+\/app\.bsky\.feed\.post\/([A-Za-z0-9._~:-]{1,512})$/.exec(uri);
        if (!match || match[0] !== uri || match[1] === '.' || match[1] === '..') return null;
        return 'https://bsky.app/profile/' + encodeURIComponent(handle) +
            '/post/' + encodeURIComponent(match[1]);
    }

    function collectNotices(feed, now = new Date()) {
        if (!Array.isArray(feed)) throw new Error('Unexpected feed structure');
        const notices = [];
        const seen = new Set();
        for (const item of feed.slice(0, NOTICE_FETCH_LIMIT)) {
            const post = item?.post;
            const handle = post?.author?.handle;
            if (!validHandle(handle) ||
                handle.toLowerCase() !== BSKY_NOTICE_HANDLE.toLowerCase()) continue;

            const text = post?.record?.text;
            const datetime = post?.record?.createdAt || post?.record?.created_at;
            if (typeof text !== 'string' || !text.includes(NOTICE_TAG) ||
                !isWithinNoticeDateRange(datetime, now)) continue;

            const url = createPostUrl(handle, post.uri);
            if (!url || seen.has(url)) continue;
            seen.add(url);
            notices.push({ text, url, datetime });
            if (notices.length >= MAX_ITEMS) break;
        }
        return notices;
    }

    async function readJsonLimited(response) {
        const length = response.headers.get('content-length');
        if (length && Number(length) > MAX_RESPONSE_BYTES) {
            throw new Error('Response too large');
        }
        if (!response.body) throw new Error('Response stream unavailable');
        const reader = response.body.getReader();
        const decoder = new TextDecoder('utf-8', { fatal: true });
        let size = 0;
        let text = '';
        try {
            while (true) {
                const { done, value } = await reader.read();
                if (done) break;
                size += value.byteLength;
                if (size > MAX_RESPONSE_BYTES) throw new Error('Response too large');
                text += decoder.decode(value, { stream: true });
            }
            return JSON.parse(text + decoder.decode());
        } catch (error) {
            try { await reader.cancel(); } catch { /* Ignore cleanup failure. */ }
            throw error;
        } finally {
            reader.releaseLock();
        }
    }

    async function fetchNoticePosts() {
        if (!validHandle(BSKY_NOTICE_HANDLE)) throw new Error('Invalid handle');
        const params = new URLSearchParams({
            actor: BSKY_NOTICE_HANDLE,
            limit: String(NOTICE_FETCH_LIMIT)
        });
        const controller = new AbortController();
        const timer = setTimeout(() => controller.abort(), REQUEST_TIMEOUT_MS);
        try {
            const response = await fetch(BSKY_AUTHOR_FEED_URL + '?' + params, {
                signal: controller.signal,
                credentials: 'omit',
                redirect: 'error',
                referrerPolicy: 'no-referrer'
            });
            if (!response.ok) throw new Error('Bluesky API request failed');
            const data = await readJsonLimited(response);
            return collectNotices(data?.feed);
        } finally {
            clearTimeout(timer);
        }
    }

    function formatNoticeDate(value) {
        const date = new Date(value);
        return new Intl.DateTimeFormat(DISPLAY_LOCALE, {
            timeZone: DISPLAY_TIME_ZONE,
            year: 'numeric', month: '2-digit', day: '2-digit'
        }).format(date);
    }

    function renderNotices(data, notice) {
        const fragment = document.createDocumentFragment();
        for (const item of data) {
            const div = document.createElement('div');
            div.className = 'notice-item';
            const anchor = document.createElement('a');

            // Only use a URL already reconstructed from validated components.
            anchor.href = item.url;
            anchor.target = '_blank';
            anchor.rel = 'noopener noreferrer';
            const chars = Array.from(item.text);
            anchor.textContent = chars.length > 20
                ? chars.slice(0, 20).join('') + '…'
                : item.text;

            div.append('• ', anchor, ' (' + formatNoticeDate(item.datetime) + ')');
            fragment.append(div);
        }
        notice.replaceChildren(fragment);
    }

    async function loadNotices() {
        const notice = document.getElementById('notice');
        if (!notice) return;
        try {
            const data = await fetchNoticePosts();
            renderNotices(data, notice);
        } catch {
            // Do not expose API response bodies or raw exception details.
            notice.textContent = 'Notices are temporarily unavailable.';
        }
    }

    if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', loadNotices, { once: true });
    } else {
        loadNotices();
    }
}());
```

## 5. Configuration and Input

| Setting | Default | Purpose |
| --- | --- | --- |
| `BSKY_NOTICE_HANDLE` | `example.bsky.social` | Locally configured public account. |
| `NOTICE_TAG` | `#notice` | Literal notice marker. |
| `MAX_ITEMS` | 3 | Maximum number of displayed notices. |
| `NOTICE_FETCH_LIMIT` | 50 | Requested number of feed entries. |
| `NOTICE_DAYS_RANGE` | 90 | Inclusive UTC calendar-date cutoff. |
| `MAX_RESPONSE_BYTES` | 4 MiB | Maximum decoded response bytes before JSON parsing. |
| `REQUEST_TIMEOUT_MS` | 15,000 | Request and response-reading deadline. |
| `DISPLAY_LOCALE` | `en-GB` | Date presentation locale. |
| `DISPLAY_TIME_ZONE` | `UTC` | Date presentation time zone. |

For Japanese presentation, the operator can use the marker `#お知らせ`, locale `ja-JP` and time zone `Asia/Tokyo`. Changing the display timezone does not change the UTC filtering rule. Use the same marker in both companion implementations when comparable results are needed.

## 6. Feed Retrieval

The fixed public API endpoint is:

```text
https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed
```

The GET query uses `actor` and `limit`, encoded via `URLSearchParams`. The example requests up to 50 feed entries, omits credentials and referrer information, rejects redirects and uses an abort timer. It reads the response stream with a 4 MiB byte limit before decoding and parsing JSON.

It relies on the service's CORS policy and public AppView availability. It does not follow a pagination cursor or refresh on a timer.

## 7. Notice Extraction and Data Structure

Both reference implementations inspect a single author-feed page in the order returned by the API. A notice must be authored by the configured handle, contain the configured literal text marker, have a valid timestamp within the selected UTC calendar-date window, and have a valid post record key. Duplicate reconstructed post URLs are omitted.

With a range of 90 days, the cutoff is midnight UTC on the date 90 days before the current UTC date (inclusive); timestamps later than the current instant are excluded. This is a calendar-date window, not exactly 90 rolling 24-hour periods.

The marker check is a case-sensitive substring search, not a semantic hashtag/facet parser. For example, a longer string containing the marker can also match. The author-feed endpoint can include reposts and other feed entries; the author check excludes posts by other accounts. It is a handle-based filter, not stable DID-based identity verification.

The intermediate structure is an array rather than a JSON file:

```json
[
  {
    "text": "#notice Scheduled maintenance",
    "url": "https://bsky.app/profile/example.bsky.social/post/3abcdefghijkl",
    "datetime": "2026-11-28T08:30:00Z"
  }
]
```

This structure is internal to the viewer and is not persisted.

## 8. HTML Rendering

The reference implementation inserts a compact line per notice into the element with ID `notice`. It constructs links using `document.createElement()` and inserts untrusted text using `textContent` and text nodes. It does not interpret post text as HTML.

Source URLs are reconstructed from validated handles and record keys, on the fixed HTTPS origin `bsky.app`. Links open in a new tab with `noopener noreferrer`.

The first 20 Unicode code points of a notice are displayed, followed by an ellipsis when necessary. This is not grapheme-cluster segmentation; combined characters may still be split. Dates are displayed using the configured locale and time zone. Rendering replaces the container's children to avoid duplicates.

## 9. Function Reference

| Function | Responsibility |
| --- | --- |
| `validHandle()` | Check a basic DNS-style handle format. |
| `isWithinNoticeDateRange()` | Check timestamp syntax, UTC cutoff and future dates. |
| `createPostUrl()` | Validate the post record key and construct a fixed-origin HTTPS link. |
| `collectNotices()` | Filter feed entries, deduplicate and limit results. |
| `readJsonLimited()` | Bound response bytes before JSON parsing. |
| `fetchNoticePosts()` | Retrieve the public feed with a timeout. |
| `formatNoticeDate()` | Format the creation timestamp for presentation. |
| `renderNotices()` | Build and replace safe DOM nodes. |
| `loadNotices()` | Coordinate retrieval and display, with isolated error handling. |

## 10. Integration with a Static Website

Example layout:

```text
website/
├── index.html
├── css/
│   └── notice.css
└── js/
    └── notice.js
```

Example HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="referrer" content="no-referrer">
    <title>Notices</title>
    <link rel="stylesheet" href="./css/notice.css">
    <script src="./js/notice.js" defer></script>
</head>
<body>
    <section aria-label="Notices">
        <div id="notice" aria-live="polite"></div>
    </section>
</body>
</html>
```

Example CSS (`css/notice.css`):

```css
.notice-item {
    font-size: 0.8em;
    margin-block: 0.25em;
    overflow-wrap: anywhere;
}
```

Set the target handle and marker before deployment. Serve over HTTPS. The reference implementation uses a dedicated notice container; do not place unrelated static content inside that container because rendering replaces its children.

## 11. Error Handling and Logging

Invalid configuration, request failures, timeouts, oversized or malformed JSON, and unexpected feed structures produce a generic unavailable message. If the notice container does not exist, the script returns without making a request. A successful response with no matching notices leaves the container empty.

The viewer does not log post bodies or raw exception details and does not automatically retry. Other page functionality is independent of the notice request.

## 12. Security and Operational Considerations

- No credentials or session tokens are needed. Never put an app password in browser-delivered JavaScript.
- Treat feed data as untrusted. Avoid `innerHTML`, dynamic script loading and arbitrary external-link interpolation. The reference constructs source links from validated path components on a fixed HTTPS origin.
- Author filtering reduces accidental repost attribution. It does not authenticate a handle's ownership independently of the service.
- Fetch uses a fixed public endpoint, `credentials: 'omit'`, `redirect: 'error'` and `referrerPolicy: 'no-referrer'`. Direct requests still disclose ordinary network metadata to the external service.
- Timeout and byte limits reduce resource use, but cannot eliminate all browser-level resource risks. No remote media is loaded by this example.
- Consider a narrowly scoped Content Security Policy for the actual hosting page. For the standalone HTML example, an illustrative response header is:

```text
Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; connect-src https://public.api.bsky.app; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
```

This policy is a starting point for the isolated example only; sites with other scripts, media or APIs require a reviewed deployment-specific policy. The example also includes a no-referrer meta policy. No live hosting configuration is changed by this document.
- A valid Bluesky link does not prove the content is trustworthy. Consider moderation, attribution, privacy and deletion requirements before reusing public posts.

## 13. Comparison with the Python Implementation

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

Further improvements include optional cursor pagination, stable DID-based filtering, caching or server-side aggregation for high traffic, and browser compatibility and integration tests. The original implementation used the visitor's local calendar for filtering, displayed dates in Japan Standard Time, and logged raw error details. The reference adopts UTC filtering for consistency with Python and uses configurable display settings and generic errors instead.

## 15. Troubleshooting

| Symptom | Checks |
| --- | --- |
| Notices do not appear | Confirm the container ID, script URL, configured handle and marker. |
| Unavailable message | Check API availability, CORS, timeout, response size and browser network/CSP diagnostics. |
| Missing older notices | Only the first author-feed page is inspected. |
| Missing notices from other accounts | Author filtering deliberately excludes them. |
| Unexpected date format | Check the display locale and time zone; filtering remains UTC. |

## 16. Dependencies

- Modern browser with Fetch, AbortController, URLSearchParams, ReadableStream, TextDecoder, Intl and standard DOM APIs.
- Public Bluesky AppView endpoint.
- No external JavaScript package or runtime authentication dependency.

## 17. References

- [AT Protocol documentation](https://atproto.com/)
- [Bluesky: app.bsky.feed.getAuthorFeed](https://docs.bsky.app/docs/api/app-bsky-feed-get-author-feed)
- [AT URI scheme](https://atproto.com/specs/at-uri-scheme)
- [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [MDN: Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
- [Companion Python documentation](bluesky_at_protocol_notice_collector.md)

---
- Created: 2026-11-29
- Updated: 2026-11-29
