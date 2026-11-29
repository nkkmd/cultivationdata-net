# Bluesky Thread Fetcher (JavaScript): Web Viewer

## 1. Overview

The Bluesky Thread Fetcher and Web Viewer is a client-side JavaScript application designed to retrieve public threads from Bluesky and display their contents on a web page.

It is a browser-oriented adaptation of the Python-based Bluesky Thread Fetcher described in [Bluesky Thread Fetcher (Python): JSON Exporter](bluesky_thread_fetcher.md). While the Python implementation retrieves thread data and saves it as a structured JSON file, the JavaScript implementation retrieves the data directly from the public Bluesky API, converts it into an intermediate JavaScript object, and dynamically renders it as HTML.

The viewer is suitable for static websites that present Bluesky posts as articles, activity records, field notes, or other chronological or conversational records. No application-specific backend or Bluesky login is required for the public API requests used by this implementation.

The implementation described here is referred to as `bsky-to-web.js`. Website-specific handles, page names, and branding are generalized in the examples. Section 4 provides a security-conscious adaptation of the inspected source rather than a verbatim copy of the deployed script. It preserves the core retrieval and display model while changing input validation, DOM rendering, link generation and video loading.

## 2. Key Features

- Retrieval of publicly accessible Bluesky threads through the AppView API.
- Thread selection through a URL query parameter.
- Optional inclusion of replies by users other than the configured author.
- Recursive traversal of the returned reply tree, including replies beneath excluded posts.
- Extraction of post text, author handles, timestamps, reply counts, and post relationships.
- Display of attached images, HLS videos, and embedded external links.
- Dynamic generation of page titles, source links, breadcrumbs, and thread summaries.
- Responsive presentation using an external stylesheet.
- Safe DOM construction, validated HTTPS URLs, bounded traversal, and browser-based error reporting.

## 3. System Architecture

The viewer runs in a web browser using standard JavaScript APIs and an optional third-party video playback library.

```text
Web page URL with query parameters
                |
                v
        bsky-to-web.js
                |
                v
       Bluesky public AppView API
                |
                v
       JSON thread response
                |
                v
       Recursive reply traversal
                |
                v
       Structured JavaScript object
                |
                v
       HTML generation and DOM rendering
                |
                v
       Text, images, videos, and links
```

The website server delivers the HTML page and JavaScript file. The browser communicates directly with the Bluesky API and requests remote media resources as needed. The API response is not saved to a local JSON file by this script.

Because the contents are retrieved at page load, the displayed thread may change as the original posts are edited, deleted, or supplemented with replies. The viewer does not constitute a permanent archive.

## 4. Source Code

Save the following complete listing as `bsky-to-web.js`. Set the target handle and site labels before use. Compared with the inspected implementation, this example avoids HTML string interpolation, validates links and media destinations, does not dynamically load remote executable code, and makes video loading optional. See Section 11 for the HTML and CSS files.

```javascript
// Configure a public target account and a fixed API endpoint.
const BSKY_HANDLE = 'example.bsky.social';
const API = 'https://public.api.bsky.app/xrpc/app.bsky.feed.getPostThread';
const IMAGE_HOSTS = new Set(['cdn.bsky.app']);
const VIDEO_HOSTS = new Set(['video.bsky.app']);
const MAX_NODES = 1000;
const MAX_DEPTH = 100;
const HLS_VERSION = '1.7.4';
let hlsLoadPromise;

// Treat all response fields and query parameters as untrusted.
function validHandle(value) {
    return typeof value === 'string' && value.length <= 253 &&
        /^(?:[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?\.)+[a-zA-Z][a-zA-Z0-9-]{0,62}$/.test(value);
}
function validKey(value) {
    return typeof value === 'string' && /^[A-Za-z0-9._~:-]{1,512}$/.test(value) &&
        value !== '.' && value !== '..';
}
function safeHttps(value, hosts = null) {
    if (typeof value !== 'string') return null;
    try {
        const url = new URL(value);
        if (url.protocol !== 'https:' || url.username || url.password) return null;
        if (hosts && (!hosts.has(url.hostname) || url.port)) return null;
        return url.href;
    } catch {
        return null;
    }
}
function getThreadKeyFromParams() {
    const key = new URLSearchParams(location.search).get('rkey');
    if (!validKey(key)) throw new Error('Invalid record key');
    return key;
}
function getAllParamFromUrl() {
    return new URLSearchParams(location.search).get('all')?.toLowerCase() === 'true';
}
function postKey(uri) {
    if (typeof uri !== 'string') return null;
    const match = /^at:\/\/[^/]+\/app\.bsky\.feed\.post\/([^/]+)$/.exec(uri);
    return match && validKey(match[1]) ? match[1] : null;
}
function postUrl(handle, key) {
    if (!validHandle(handle) || !validKey(key)) return null;
    return 'https://bsky.app/profile/' + encodeURIComponent(handle) +
        '/post/' + encodeURIComponent(key);
}
function formatDateTime(value) {
    const date = new Date(value);
    return Number.isFinite(date.getTime()) ? date.toLocaleString('ja-JP') : 'Unknown time';
}

// Extract supported view embeds, including nested media.
function collectMedia(embed) {
    const images = [], video = [], external = [];
    for (let item = embed, depth = 0; item && depth < 4; item = item.media, depth++) {
        if (Array.isArray(item.images)) {
            for (const image of item.images.slice(0, 4)) {
                const fullsize = safeHttps(image?.fullsize, IMAGE_HOSTS) ||
                    safeHttps(image?.thumb, IMAGE_HOSTS);
                if (fullsize) images.push({ fullsize, alt: String(image.alt || '') });
            }
        }
        const playlist = safeHttps(item.playlist, VIDEO_HOSTS);
        if (playlist) video.push({ playlist, alt: String(item.alt || '') });
        const uri = safeHttps(item.external?.uri);
        if (uri) external.push({ uri, title: String(item.external.title || uri) });
    }
    return { images, video, external };
}
function extractThreadContent(thread, handle, showAll) {
    const data = {};
    let visited = 0, count = 0;
    function visit(node, depth) {
        if (!node || depth > MAX_DEPTH || visited >= MAX_NODES) return;
        visited++;
        const post = node.post;
        const record = post?.record;
        const key = postKey(post?.uri);
        if (key && validHandle(post.author?.handle) &&
            (showAll || post.author.handle === handle) &&
            typeof record?.text === 'string' && record.text.length) {
            const content = {
                text: record.text, handle: post.author.handle,
                datetime: record.createdAt || record.created_at || '',
                reply_count: Number.isSafeInteger(post.replyCount ?? post.reply_count)
                    ? (post.replyCount ?? post.reply_count) : 0,
                uri: post.uri,
                parent_uri: record.reply?.parent?.uri || null,
                root_uri: record.reply?.root?.uri || null
            };
            for (const [field, values] of Object.entries(collectMedia(post.embed))) {
                if (values.length) content[field] = values;
            }
            data[String(count++)] = content;
        }
        if (Array.isArray(node.replies)) {
            for (const reply of node.replies) {
                if (visited >= MAX_NODES) break;
                visit(reply, depth + 1);
            }
        }
    }
    visit(thread, 0);
    return data;
}
async function fetchBlueskyThread(rkey, showAll) {
    if (!validHandle(BSKY_HANDLE) || !validKey(rkey)) throw new Error('Invalid input');
    const uri = 'at://' + BSKY_HANDLE + '/app.bsky.feed.post/' + rkey;
    const params = new URLSearchParams({ uri, depth: '100', parentHeight: '0' });
    const controller = new AbortController();
    const timeout = setTimeout(() => controller.abort(), 20000);
    try {
        const response = await fetch(API + '?' + params, {
            signal: controller.signal, credentials: 'omit',
            redirect: 'error', referrerPolicy: 'no-referrer'
        });
        if (!response.ok) throw new Error('Bluesky API status: ' + response.status);
        const data = await response.json();
        return extractThreadContent(data.thread, BSKY_HANDLE, showAll);
    } finally {
        clearTimeout(timeout);
    }
}

// Build DOM nodes; do not concatenate remote content into HTML.
function element(tag, className = '', text = '') {
    const node = document.createElement(tag);
    if (className) node.className = className;
    node.textContent = text;
    return node;
}
function link(label, url) {
    const href = safeHttps(url);
    if (!href) return element('span', '', label);
    const a = element('a', '', label);
    a.href = href;
    a.target = '_blank';
    a.rel = 'noopener noreferrer';
    return a;
}
function renderImage(image) {
    const url = safeHttps(image.fullsize, IMAGE_HOSTS);
    if (!url) return null;
    const box = element('div', 'image-container');
    const img = element('img');
    img.alt = image.alt;
    img.loading = 'lazy';
    img.referrerPolicy = 'no-referrer';
    img.src = url;
    box.append(img);
    if (image.alt) box.append(element('div', 'image-alt', image.alt));
    return box;
}
// Load only the pinned, locally provisioned library and only on demand.
function loadHls() {
    if (hlsLoadPromise) return hlsLoadPromise;
    hlsLoadPromise = new Promise((resolve, reject) => {
        const script = document.createElement('script');
        script.src = './js/vendor/hls.min.js?v=' + HLS_VERSION;
        const timeout = setTimeout(() => {
            script.remove();
            reject(new Error('HLS library timeout'));
        }, 10000);
        script.onload = () => {
            clearTimeout(timeout);
            if (typeof Hls !== 'undefined' && Hls.version === HLS_VERSION) resolve(Hls);
            else reject(new Error('HLS version mismatch'));
        };
        script.onerror = () => {
            clearTimeout(timeout);
            script.remove();
            reject(new Error('HLS library unavailable'));
        };
        document.head.append(script);
    }).catch(error => { hlsLoadPromise = undefined; throw error; });
    return hlsLoadPromise;
}

function renderVideo(media) {
    const url = safeHttps(media.playlist, VIDEO_HOSTS);
    if (!url) return null;
    const box = element('div', 'video-container');
    const button = element('button', '', 'Load video');
    button.type = 'button';
    const player = element('video');
    player.controls = true;
    player.playsInline = true;
    player.preload = 'none';
    const status = element('div');
    status.setAttribute('role', 'status');
    box.append(button, player, status);
    if (media.alt) box.append(element('div', 'video-alt', media.alt));

    let hls = null;
    let active = false;
    let mode = '';
    function resetPlayer() {
        const previous = hls;
        hls = null;
        if (previous) previous.destroy();
        player.pause();
        player.removeAttribute('src');
        player.preload = 'none';
        player.load();
    }
    function fail(reason, detail) {
        if (!active) return;
        active = false;
        mode = '';
        console.warn('Video playback failed:', reason, detail);
        resetPlayer();
        status.textContent = 'Video unavailable. Please retry or check Bluesky.';
        button.textContent = 'Retry video';
        button.disabled = false;
    }
    player.addEventListener('error', () => {
        if (active && player.error) fail('media error', player.error.code);
    });
    player.addEventListener('loadedmetadata', () => {
        if (active) status.textContent = '';
    });

    // Prefer hls.js: a native "maybe" result does not guarantee playback.
    // No library or video requests until the visitor explicitly loads the video.
    button.addEventListener('click', async () => {
        if (active) return;
        active = true;
        button.disabled = true;
        status.textContent = 'Loading video…';
        player.preload = 'auto';
        try {
            let HlsLibrary;
            try {
                HlsLibrary = await loadHls();
            } catch {
                console.warn('HLS library unavailable or version check failed.');
            }
            if (!active) return;
            if (HlsLibrary && HlsLibrary.isSupported()) {
                mode = 'hls.js';
                // Keep per-request URL validation; do not fall back after a fatal HLS error.
                const instance = new HlsLibrary({ enableWorker: false, xhrSetup(xhr, requestUrl) {
                    if (!safeHttps(requestUrl, VIDEO_HOSTS)) throw new Error('Disallowed HLS URL');
                } });
                hls = instance;
                instance.on(HlsLibrary.Events.ERROR, (_, data) => {
                    if (!active || hls !== instance) return;
                    if (data.fatal) {
                        fail('hls.js fatal error', { type: data.type, details: data.details, status: data.response?.code });
                    }
                });
                instance.loadSource(url);
                if (active && hls === instance) instance.attachMedia(player);
            } else if (player.canPlayType('application/vnd.apple.mpegurl')) {
                mode = 'native';
                player.src = url;
                player.load();
            } else {
                fail('HLS unsupported');
            }
        } catch {
            fail('HLS initialization failed', mode);
        }
    });
    window.addEventListener('pagehide', event => {
        if (!event.persisted && active) {
            active = false;
            mode = '';
            resetPlayer();
        }
    });
    return box;
}
function renderPost(post, index) {
    const box = element('article', 'post');
    box.id = 'post-' + index;
    const key = postKey(post.uri);
    const header = element('div', 'post-header');
    header.append(link('@' + post.handle + ' | ' + formatDateTime(post.datetime) +
        ' | ID: ' + key + ' | Replies: ' + post.reply_count, postUrl(post.handle, key)));
    box.append(header);
    const parent = postKey(post.parent_uri);
    if (parent) box.append(element('div', 'reply-to', '> ' + parent));
    box.append(element('div', 'post-content', post.text));
    for (const image of post.images || []) {
        const node = renderImage(image);
        if (node) box.append(node);
    }
    for (const video of post.video || []) {
        const node = renderVideo(video);
        if (node) box.append(node);
    }
    for (const external of post.external || []) {
        const item = element('div', 'external-link');
        item.append(link(external.title, external.uri));
        box.append(item);
    }
    return box;
}
function renderPosts(data, content) {
    const container = element('div', 'thread-container');
    const posts = Object.values(data);
    posts.forEach((post, index) => container.append(renderPost(post, index)));
    const dated = posts.filter(p => p.datetime && Number.isFinite(Date.parse(p.datetime)))
        .sort((a, b) => Date.parse(a.datetime) - Date.parse(b.datetime));
    if (dated.length) {
        const first = dated[0], last = dated[dated.length - 1];
        const summary = element('div', 'thread-summary');
        summary.append(element('div', '', 'By @' + first.handle),
            element('div', '', 'Created: ' + formatDateTime(first.datetime)),
            element('div', '', 'Updated: ' + formatDateTime(last.datetime)));
        container.append(summary);
    }
    content.replaceChildren(container);
}
async function main() {
    const error = document.getElementById('error');
    const header = document.getElementById('header');
    const breadcrumbs = document.getElementById('breadcrumbs');
    const content = document.getElementById('content');
    if (!error || !header || !breadcrumbs || !content) return;
    try {
        const key = getThreadKeyFromParams();
        const data = await fetchBlueskyThread(key, getAllParamFromUrl());
        const first = Object.values(data)[0];
        if (!first) throw new Error('No eligible posts');
        const title = Array.from(first.text).slice(0, 30).join('') + '...';
        document.title = title + ' | Example Website';
        header.replaceChildren(document.createTextNode('This page displays a '),
            link('Bluesky thread', postUrl(BSKY_HANDLE, key)), document.createTextNode('.'));
        const home = element('a', '', 'Home');
        home.href = './';
        const threads = element('a', '', 'Threads');
        threads.href = './threads.html';
        breadcrumbs.replaceChildren(home, document.createTextNode(' > '), threads,
            document.createTextNode(' > ' + title));
        renderPosts(data, content);
    } catch {
        error.textContent = 'Failed to load thread data. Check the record key or try again later.';
    }
}
window.addEventListener('DOMContentLoaded', main);
```

## 5. Configuration and URL Parameters

Set `BSKY_HANDLE` to the intended public Bluesky account. The API endpoint remains the official public AppView endpoint. Image and video host allowlists are deliberately limited to the specified Bluesky media hosts; review and explicitly update them if the service changes.

| Parameter | Required | Description |
| --- | --- | --- |
| `rkey` | Yes | Post record key (1–512 characters in the permitted character set; dot segments rejected). |
| `all` | No | Include other authors when set to `true` (case-insensitive); otherwise filter by the configured handle. |

Example viewer URLs (placeholders):

```text
https://example.com/bsky-to-web.html?rkey=3abcdefghijkl
https://example.com/bsky-to-web.html?rkey=3abcdefghijkl&all=true
```


The record key identifies a post at `https://bsky.app/profile/example.bsky.social/post/3abcdefghijkl`. The account is configured locally, not accepted from an arbitrary query parameter.

## 6. Thread Retrieval

The viewer constructs a handle-based AT URI, for example `at://example.bsky.social/app.bsky.feed.post/3abcdefghijkl`, after validating the configured handle and record key. `URLSearchParams` encodes the parameters for the public XRPC endpoint.

| Parameter | Value | Purpose |
| --- | --- | --- |
| `uri` | Constructed AT URI | Starting post. |
| `depth` | 100 | Requested descendant depth. |
| `parentHeight` | 0 | No ancestor nodes requested because the viewer does not display them. |

The request omits credentials, rejects redirects, suppresses the referrer, and uses a 20-second abort timer for fetching and decoding. This is not a guarantee of complete retrieval. API limitations, moderation, availability and response size can affect the result. Use the root post's key to view a thread from its beginning.

## 7. Thread Extraction and Data Structure

### 7.1 Recursive traversal and author filtering

The API represents conversations as nested thread nodes. `extractThreadContent()` traverses the tree in depth-first, pre-order sequence, processing a post before its descendants.

Each eligible post is assigned a sequential numeric string key beginning with `"0"`. In the default mode, a post is included only when its author handle matches `BSKY_HANDLE`. In expanded mode, the author filter is disabled.

The traversal continues through descendants even if the current post is excluded by the author or text filter.

For example:

```text
A: Root post
├── A: Reply 1
└── B: Reply 2
    └── A: Reply 3
```

With the target handle set to A:

| Mode | Display order |
| --- | --- |
| Default (`all=false`) | Root post → Reply 1 → Reply 3 |
| Expanded (`all=true`) | Root post → Reply 1 → Reply 2 → Reply 3 |

The sequence follows the reply order provided by the API. It is not explicitly sorted by posting timestamp and does not necessarily represent a single linear chain of self-replies.

Nodes without a valid post URI or author handle and posts without non-empty string `record.text` are skipped. Traversal is bounded to 1,000 visited nodes and depth 100; the result can therefore be incomplete. Consequently, a media-only post with an empty text field is not displayed. Deleted or blocked posts represented by nodes without post data are not rendered as placeholders.

### 7.2 Intermediate data format

Each extracted post is stored as an object with the following fields.

| Field | Description |
| --- | --- |
| `text` | Original post text. |
| `handle` | Author handle returned by the API. |
| `datetime` | Record creation timestamp (`createdAt`, or fallback `created_at`). |
| `reply_count` | API-reported reply count (`replyCount`, or fallback `reply_count`; defaults to zero). |
| `uri` | AT URI of the post. |
| `parent_uri` | AT URI of the immediate parent, or `null`. |
| `root_uri` | AT URI of the conversation root, or `null`. |
| `images` | Optional array of image objects. |
| `video` | Optional array of HLS video objects. |
| `external` | Optional array of external-link objects. |

The reply count is taken from the API, not calculated from the posts actually displayed by the viewer.

The following JSON is an illustrative serialization of the intermediate JavaScript object. The viewer itself keeps this object in memory and does not create a JSON file.

```json
{
    "0": {
        "text": "First post in the thread.",
        "handle": "example.bsky.social",
        "datetime": "2026-01-01T09:00:00Z",
        "reply_count": 1,
        "uri": "at://example.bsky.social/app.bsky.feed.post/3abcdefghijkl",
        "parent_uri": null,
        "root_uri": null,
        "images": [
            {
                "alt": "Example image description",
                "fullsize": "https://cdn.bsky.app/example-image.jpg"
            }
        ]
    },
    "1": {
        "text": "A reply containing a video and an external link.",
        "handle": "example.bsky.social",
        "datetime": "2026-01-01T09:05:00Z",
        "reply_count": 0,
        "uri": "at://example.bsky.social/app.bsky.feed.post/3abcdefghijkm",
        "parent_uri": "at://example.bsky.social/app.bsky.feed.post/3abcdefghijkl",
        "root_uri": "at://example.bsky.social/app.bsky.feed.post/3abcdefghijkl",
        "video": [
            {
                "alt": "Example video description",
                "playlist": "https://video.bsky.app/example-video.m3u8"
            }
        ],
        "external": [
            {
                "title": "Related information",
                "uri": "https://example.com/reference.html"
            }
        ]
    }
}
```

The optional media arrays illustrate the intermediate object format, not a claim that a single ordinary Bluesky embed can contain both a video and an external card simultaneously. In live data, the populated arrays depend on the embed structure returned by the API.

## 8. Media Processing

### 8.1 Images

`collectMedia()` reads up to four image entries per inspected embed level, preferring an allowed full-size URL or thumbnail. Only HTTPS URLs on the configured image host allowlist are accepted. `renderImage()` validates again, uses a lazy-loaded image with alternative text and no referrer, and displays an optional caption.

### 8.2 Videos

HLS playlists must use an allowed HTTPS video host. `renderVideo()` provides a Load video button; it makes no playlist request until the visitor clicks it. The viewer first loads the pinned, locally provisioned hls.js library on demand and prefers it when `Hls.isSupported()` returns true. A native `canPlayType()` result of `maybe` does not guarantee playback. Native HLS is a fallback when the library cannot be loaded or is unsupported, not after a fatal hls.js playback error. The player switches from `preload = 'none'` to `auto` only on user interaction; native fallback explicitly calls `load()`. A failed load or playback resets the player and enables retry. Fatal errors are logged using bounded diagnostic fields, without logging full media URLs or API responses. Missing video support does not prevent text and image rendering. HLS playlists may reference additional resources, so deployment CSP must restrict subsequent requests as described in Section 13.

### 8.3 External links

`collectMedia()` accepts absolute HTTPS URLs without embedded credentials. `link()` revalidates the destination and opens it with `noopener noreferrer`. HTTPS does not establish trustworthiness; visitors should evaluate external links independently.

### 8.4 Other embeds

Nested media objects are inspected to a bounded depth. Quoted-post content and rich-text facets (mentions, hashtags and inline URLs) are not reconstructed. Media files are not saved locally.

## 9. HTML Rendering

Each post is rendered using DOM creation and `textContent`; no response fields are inserted through HTML string parsing. The original post link uses the individual post's handle and validated record key, including in expanded mode. Posts follow extraction order. Parent record keys are shown when available, but the reply tree is visually flattened.

Timestamps use the browser's local time zone and Japanese locale. Invalid dates are shown as unknown. The summary displays the author of the earliest displayed post and the earliest/latest valid creation timestamps; Updated does not represent a post edit timestamp or the latest activity across the entire conversation.

The first included post supplies a shortened page title. The header links to the selected Bluesky post and breadcrumbs use locally configured navigation. External CSS controls layout; see Section 11.

## 10. Function Reference

| Function | Responsibility |
| --- | --- |
| `validHandle()`, `validKey()`, `safeHttps()` | Validate input identities and URL destinations. |
| `getThreadKeyFromParams()`, `getAllParamFromUrl()` | Parse viewer parameters. |
| `postKey()`, `postUrl()` | Extract and validate record keys and construct source links. |
| `formatDateTime()` | Format valid timestamps. |
| `collectMedia()` | Extract bounded, validated image, video and external-link metadata. |
| `extractThreadContent()` | Filter posts and traverse replies within defined bounds. |
| `fetchBlueskyThread()` | Request and decode the public API response. |
| `element()`, `link()` | Build text nodes and validated external links. |
| `renderImage()`, `renderVideo()` | Display remote media; defer video loading until requested and allow retry on failure. |
| `loadHls()` | Load and verify the pinned local hls.js library on demand. |
| `renderPost()`, `renderPosts()` | Render posts and summary. |
| `main()` | Coordinate retrieval, metadata, navigation and errors. |

## 11. Integration with a Static Website

### 11.1 File layout

```text
website/
├── index.html
├── threads.html
├── bsky-to-web.html
├── css/bsky-to-web.css
└── js/
    ├── bsky-to-web.js
    └── vendor/hls.min.js (optional, locally provisioned)
```


### 11.2 HTML

Save as `bsky-to-web.html`. The four element IDs are required. The optional vendor script is intentionally commented out until a reviewed version has been provisioned. It must precede the viewer script if enabled.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="referrer" content="no-referrer">
    <title>Bluesky Thread Viewer</title>
    <link rel="stylesheet" href="./css/bsky-to-web.css">
    <!-- Optional: provision the reviewed local hls.js 1.7.4 build; the viewer loads it on demand. -->
    <script src="./js/bsky-to-web.js" defer></script>
</head>
<body>
    <nav id="breadcrumbs" aria-label="Breadcrumb"></nav>
    <header id="header"></header>
    <div id="error" role="alert"></div>
    <main id="content"></main>
</body>
</html>
```


### 11.3 CSS

Save as `css/bsky-to-web.css`:

```css
.thread-container { max-width: 600px; margin: auto; padding: 1rem; border: 1px solid #ccc; border-radius: 8px; }
.post { margin-bottom: 1.5rem; padding: .5rem; }
.post-header, .reply-to, .thread-summary { color: #405a70; font-size: .85rem; }
.post-content { white-space: pre-wrap; overflow-wrap: anywhere; margin: .75rem 0; }
.image-container, .video-container, .external-link { margin-top: .75rem; overflow-wrap: anywhere; }
.image-container img, .video-container video { max-width: 100%; border-radius: 8px; }
.image-alt, .video-alt { font-size: .85rem; }
.thread-summary { border-top: 1px solid #999; padding-top: .5rem; }
```


Serve over HTTPS, configure the handle and navigation, apply the policy in Section 13, and test public post retrieval, author filtering, links, media and error handling before deployment. No runtime download of executable code from a CDN is required.

## 12. Error Handling and Logging

Invalid input, HTTP failures, aborted requests, malformed JSON and empty extraction produce a generic page error. The viewer does not log raw API bodies or credentials, does not persist logs, and does not automatically retry. Video initialization failure, unsupported HLS or fatal playback errors display a local video error and allow retry without blocking the thread. Diagnostic messages are written to the browser console. The browser or optional media library may still emit its own diagnostics. Check network status and CSP violations during development without exposing sensitive data.

## 13. Security and Operational Considerations

- Treat API data as untrusted. Use `textContent`, validated URLs and fixed DOM element types; never interpolate remote strings into `innerHTML`, scripts or CSS.
- Permit only absolute HTTPS URLs without embedded credentials. Restrict remote image and playlist URLs to explicit host allowlists. External HTTPS links may still lead to phishing or other unsafe content.
- Open external links with `noopener noreferrer`. Do not embed credentials, tokens or app passwords in client-side code; public retrieval needs no authentication.
- Self-host a reviewed, pinned and maintained hls.js build if needed; verify its integrity against a trusted release and review dependency advisories. Do not use an unreviewed CDN version or disable browser protections to make playback work.
- Enforce Content Security Policy as an HTTP response header on the viewer page. The following is an illustrative starting policy for the listed files and hosts, not a universal configuration:

```text
Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; connect-src https://public.api.bsky.app https://video.bsky.app; img-src https://cdn.bsky.app; media-src https://video.bsky.app blob:; worker-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
X-Content-Type-Options: nosniff
```


The example disables hls.js workers and validates each hls.js XHR request URL against the video host allowlist; `blob:` is permitted for media source playback only. Native playback cannot use the XHR validation callback, so the deployment CSP remains important. HLS manifests can reference other origins or redirects, so CSP complements initial playlist validation; native media playback and each supported browser must be tested. If an unexpected media host is blocked, verify it independently before expanding the allowlist. Apply a separate policy if the host page requires additional trusted assets. Avoid broad wildcards and unsafe inline scripts.

- Request timeouts and traversal limits reduce resource consumption but do not cap the decoded API response size or guarantee protection against resource exhaustion. Review additional limits for larger deployments.
- Direct API and media requests disclose ordinary network metadata to external services. Images load remotely; video requests require an explicit visitor action. Respect moderation, labels, deletions, attribution, privacy and applicable rights; this viewer does not reproduce the full Bluesky moderation interface.

This is a security-conscious reference implementation, not a certification of the deployed application.

## 14. Comparison with the Python Implementation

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

- Only the selected node and descendant replies are traversed; ancestor nodes and independent pagination are not supported.
- API availability, depth, and the local traversal limit can truncate results. Ordering follows the API reply tree rather than global chronology.
- Empty-text posts are skipped. Author filtering uses handles rather than stable DIDs.
- Rich-text facets, quoted records and the full moderation interface are not reconstructed.
- Media host changes may require reviewed configuration changes. The viewer does not archive data.
- Additional production safeguards may include response byte limits, explicit truncation indicators, stable DID-based filtering, moderation UI, and more extensive browser and dependency testing.

## 16. Troubleshooting

| Problem | Checks and possible remedies |
| --- | --- |
| Failed to load thread data | Verify the record key, configured handle, API availability, response, and CSP. |
| Missing earlier posts | Use the root post record key; ancestors are not traversed. |
| Missing replies | Check `all=true`, availability, moderation, empty text, and traversal limits. |
| Image missing | Check the media host allowlist, CSP, and image availability. |
| Video unavailable | Click Load video; check the pinned library version, hls.js support, native fallback, console diagnostics, media host, CORS, and CSP. Retry after a failure. |
| Unexpected timestamps | Check creation timestamps and the browser time zone. |

## 17. Dependencies and References

### Browser APIs

- Fetch API, URLSearchParams, Promise and async/await.
- Modern JavaScript syntax, including optional chaining and nullish coalescing.
- DOM APIs, Date and locale formatting, and HTML media elements.
- Optional, locally hosted hls.js for browsers without native HLS support.

No Node.js runtime, Python environment, database, or authenticated Bluesky client is needed to run the browser viewer.

### References

- [Bluesky Thread Fetcher (Python): JSON Exporter](bluesky_thread_fetcher.md)
- [Bluesky HTTP API: app.bsky.feed.getPostThread](https://docs.bsky.app/docs/api/app-bsky-feed-get-post-thread)
- [AT Protocol: AT URI Scheme](https://atproto.com/specs/at-uri-scheme)
- [hls.js Documentation](https://github.com/video-dev/hls.js)
- [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [MDN: URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
- [MDN: Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)

---
- Created: 2026-11-29
- Updated: 2026-11-29
