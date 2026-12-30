# Image Hosting

EasyAdmin uploads screenshots to an image host so it can share a link in webhooks and chat. Without a host, the screenshot is still shown to the admin, but there is no link to share.

## What the Host Needs to Do

The host must accept a JSON POST with the screenshot as a base64 data URI, and reply with a JSON response that contains a `url` field:

```json
{
  "url": "https://example.com/abc123.jpg"
}
```

EasyAdmin also accepts a plain text reply that contains the URL.

## Recommended Host

[**Blumlaut/imagehosting**](https://github.com/Blumlaut/imagehosting) is a small Cloudflare Worker built for EasyAdmin screenshots. Images expire after 24 hours. It also supports burn-after-reading, where an image is deleted after the first view.

Follow the setup steps in that repository's README. You will need a Cloudflare account.

## Configure EasyAdmin

Point EasyAdmin at the host's upload endpoint:

```
set ea_screenshoturl "https://your-worker.your-account.workers.dev/upload"
```

Or with a custom domain:

```
set ea_screenshoturl "https://img.example.com/upload"
```

The field name for the data URI defaults to `files[]`. Change it with `ea_screenshotfield` if your host uses a different name. See [Webhooks](../webhooks) for the full screenshot settings.

## Other Hosts

Any service that accepts the JSON format above will work. The service must accept a data URI, not a file upload, because EasyAdmin sends JSON.
