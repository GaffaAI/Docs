# Settings

The `settings` object in your browser request allows you to configure various aspects of how your automation behaves. Below are all the available settings parameters you can use.

***

## Screen Recording

**Parameter:** `record_request` (boolean)

By specifying `record_request`, you can ask Gaffa to screen record your automation and return a video in the response, allowing you to view the magic happening or to debug your automation.

Recording doubles the cost of browser time, from 1 credit to 2 credits per 30 seconds. See [Credits and Pricing](../../credits-and-pricing.md). The video is hosted by Gaffa and kept for your plan's [data retention](../data-retention.md) period. After that, its link stops working, so download any recording you want to keep before then.

**Example:**

```json
{
  "url": "https://example.com",
  "settings": {
    "record_request": true,
    "actions": [...]
  }
}
```

***

## Max Media Bandwidth

**Parameter:** `max_media_bandwidth` (integer or null)

If you're using Gaffa on a site with lots of images and videos but are more interested in the text data on the page, you can cap how much media content a page loads using the `max_media_bandwidth` setting. This makes your automation faster and prevents spending credits on data you aren't interested in.

### Setting Options

You can set `max_media_bandwidth` in three ways:

* `"max_media_bandwidth": 0` — Block all images and videos completely
* `"max_media_bandwidth": 5` — Cap media downloads at 5MB (or any number you specify)
* `"max_media_bandwidth": null` — No limit (default)

### How It Works

When the `max_media_bandwidth` value is set, Gaffa monitors the data being downloaded by the page. When the downloaded media exceeds the specified MB limit, any further downloads of images or videos will be cancelled.

{% hint style="info" %}
**Important:** When enabled, only image and video downloads are blocked. HTML, CSS, JavaScript, and other essential page resources load normally, preserving functionality.
{% endhint %}

### Common Use Cases

This setting is particularly useful for:

* **Scraping product pages for text only** — Extract names, prices and descriptions without downloading product photos
* **E-commerce price monitoring** — Track product prices and descriptions without loading product images
* **Extracting reviews and text content** — Capture customer reviews without profile pictures
* **SEO and content analysis** — Analyze page structure, headings, and text without media files

{% hint style="success" %}
**Performance Benefits:** Testing on image-heavy sites showed up to **43% token savings** with no loss of text data. Sites with more media content see even greater savings in both cost and request speed.
{% endhint %}

{% hint style="warning" %}
**When NOT to Use: Not recommended for capturing screenshots, verifying images, or analysing visual content.**
{% endhint %}

### Getting Started

Start with `max_media_bandwidth: 0` for maximum savings, then adjust upward only if you encounter issues with specific sites. Setting a value of `0` will cause no images to load, which works well on most sites, but on some could lead to the site thinking you are using an ad blocker.

**Example:**

```json
{
  "url": "https://www.bbc.com/",
  "settings": {
    "max_media_bandwidth": 0,
    "actions": [
      {
        "type": "generate_markdown"
      }
    ]
  }
}
```

**Learn more:** See our detailed [guide](https://gaffa.dev/blog/how-to-slash-your-gaffa-credit-costs-by-40-percent) on optimizing browser requests with max\_media\_bandwidth, including real-world testing, use cases, and best practices.

***

## Time Limit

**Parameter:** `time_limit` (integer)

Using the `time_limit` setting caps the maximum running time of the request in milliseconds. If this time expires, all incomplete actions will be cancelled, and the request will return an error.

This value cannot exceed your plan's maximum request runtime. If omitted, it defaults to 60 seconds irrespective of your plan.

### Plan limits

<table data-header-hidden><thead><tr><th width="150.75994873046875"></th><th width="256.610107421875"></th><th width="268.5404052734375"></th></tr></thead><tbody><tr><td><strong>Plan</strong></td><td><strong>Sync: max <code>time_limit</code></strong> </td><td><strong>Async: max <code>time_limit</code></strong> </td></tr><tr><td>Pay As You Go</td><td>60,000 ms (60s)</td><td>60,000 ms (60s)</td></tr><tr><td>Starter</td><td>60,000 ms (60s)</td><td>60,000 ms (60s)</td></tr><tr><td>Startup</td><td>120,000 ms (2 min)</td><td>120,000 ms (2 min)</td></tr><tr><td>Growth</td><td>120,000 ms (2 min) </td><td>300,000 ms (5 min)</td></tr></tbody></table>

**Example:**

```json
{
  "url": "https://example.com",
  "settings": {
    "time_limit": 30000,
    "actions": [...]
  }
}
```

<details>

<summary><strong>Time limit edge cases with examples</strong></summary>

#### Scenario 1: a request hits \`time\_limit\` before finishing

If an action is still running when `time_limit` is reached, the request is cancelled where it stands rather than left to finish. This applies identically whether the request is sync or async — for async, you'll see it on your next poll; for sync, it's what comes back directly on the call.

Request:

```json
{
  "url": "https://demo.gaffa.dev/simulate/article?loadTime=1&paragraphs=5&images=1",
  "async": false,
  "max_cache_age": 0,
  "settings": {
    "time_limit": 60000,
    "actions": [
      { "type": "wait", "time": 90000 }
    ]
  }
}
```

Response:

```json
{
  "data": {
    "id": "brq_VwPVD9DXWJg6ogGFkK2mYmDJhhGrB9",
    "url": "https://demo.gaffa.dev/simulate/article?loadTime=1&paragraphs=5&images=1",
    "state": "completed",
    "credit_usage": 0,
    "error": "request_timeout",
    "error_reason": "The request hit the maximum allowed time and was cancelled.",
    "http_status_code": 200,
    "from_cache": false,
    "started_at": "2026-09-07T11:06:19.7474958Z",
    "completed_at": "2026-09-07T11:07:20.7592414Z",
    "running_time": "00:01:01.0117456",
    "page_load_time": "00:00:00.4019099",
    "actions": [
      { "id": "act_VwPVD4y9uUEFnDAh8RYf9RF7seMEUG", "type": "wait", "error": "action_cancelled" }
    ]
  }
}
```

`running_time` (61.01s) runs slightly past the declared `time_limit` (60s) before the cutoff registers. So, expect a small grace margin of roughly a second, not an exact-millisecond cutoff. A request cancelled this way isn't billed.

#### Scenario 2: an explicit `time_limit` above your plan's cap

Setting `time_limit` higher than your plan allows is rejected before the request runs at all. It returns a `400`, not a cancelled request later.

Request:

```json
{
  "url": "https://demo.gaffa.dev/simulate/table?loadTime=1&rowCount=20",
  "async": false,
  "max_cache_age": 0,
  "settings": {
    "time_limit": 130000,
    "actions": [
      { "type": "wait", "selector": "table", "timeout": 5000 }
    ]
  }
}
```

Response:

```json
{
  "error": {
    "type": "browser_request",
    "code": "time_limit_too_long",
    "message": "The maximum allowed time limit for a synchronous request with your plan is 120000ms, use an async request for time limits up to 300000ms"
  }
}
```

This example is from the Growth plan, where sync requests can run for up to 2 minutes and async requests for up to 5 minutes. If you go over your plan's overall limit instead, the `code` is the same, but the `message` gives that limit, for example `"The maximum time limit for your plan is 60000ms"`.

#### Scenario 3: no `time_limit` set

Omitting `time_limit` defaults to 60,000 ms (60 seconds) for both sync and async requests, regardless of your plan's actual maximum. You opt in to a longer run explicitly; you don't get it automatically.

</details>

***

## Ad Blocking

**Parameter:** `block_ads` (boolean)

{% hint style="danger" %}
Beta feature: Ad blocking is available to all users but is currently in beta. If you encounter ad networks that aren't being blocked, [get in touch](https://gaffa.dev/contact), and we'll add them.
{% endhint %}

If you are automating or scraping content on ad-heavy websites, third-party ad network requests can slow down your page load significantly, even though you don't need them. By enabling `block_ads` , Gaffa intercepts and immediately aborts requests to known ad-serving domains before they load, reducing page load times without affecting the core page content.

### Setting options

You can set `block_ads` in two ways:

* `"block_ads": false` — Ad blocking disabled (default)
* `"block_ads": true` — Ad blocking enabled

**Example:**

```json
{
  "url": "https://www.allrecipes.com",
  "settings": {
    "block_ads": true,
    "actions": [
      {
        "type": "capture_dom"
      }
    ]
  }
}
```

***

## Redirect Logging

**Parameter:** `log_redirects` (boolean)

If you're automating a flow that passes through one or more redirects before landing on a final page such as an affiliate link, a shortened URL, a tracking pixel, or a marketing campaign link, `log_redirects` captures every URL the browser was sent through along the way, not just the final destination.

By enabling `log_redirects`, Gaffa records each redirect hop encountered during the request, whether triggered by the initial page load or by an action such as a [`click`](actions/click.md), and returns them in the `redirects` field of the response.

### Setting options

* `"log_redirects": false` — Redirect logging disabled (default). The `redirects` field is omitted from the response entirely.
* `"log_redirects": true` — Redirect logging enabled. `redirects` is populated with every hop captured during the request.

**Example**

Tracking the redirect chain behind the marketing email link, from the shortened click-tracking URL through to the final landing page:

```json
{
  "url": "https://link.example-brand.com/e/click?upn=abc123-XYZ",
  "max_cache_age": 0,
  "settings": {
    "log_redirects": true,
    "actions": [
      { "type": "wait", "time": 3000 }
    ]
  }
}
```

The relevant part of the **response**:

```json
{
  "actual_url": "https://www.example-brand.com/products/new-arrivals?utm_source=email&utm_medium=campaign&utm_campaign=spring_launch&subscriber_id=987654",
  "redirects": [
    "https://click.example-esp.com/track/click?upn=abc123-XYZ&sub_id=987654",
    "https://link.example-brand.com/e/click?upn=abc123-XYZ",
    "https://www.example-brand.com/products/new-arrivals?utm_source=email&utm_medium=campaign&utm_campaign=spring_launch&subscriber_id=987654"
  ]
}
```

### Common use cases

* **Marketing campaign QA** — check that UTM parameters and click IDs on an email, ad, or social link survive the full redirect chain instead of getting dropped or overwritten partway through.
* **Affiliate and voucher link auditing** — confirm that a "get code" or "shop now" link actually routes through the correct affiliate network and arrives at the intended retailer page, with tracking parameters (like `utm_source`, click IDs) intact at each hop. Useful for verifying a partner integration is wired up correctly, or diagnosing why commission tracking isn't crediting properly.
* **Redirect chain / SEO auditing** — after a site migration or URL restructure, confirm old URLs resolve to the correct new destination in as few hops as possible. Long or looping redirect chains hurt both page speed and SEO.
* **Link safety verification** — see every intermediate domain a link passes through before landing on its final destination, useful for checking that shortened or obfuscated links (in emails, ads, QR codes) aren't routing through anything unexpected.
* **Debugging unexpected destinations** — when a request ends up somewhere you didn't expect (a geo-redirect, an A/B test split, a broken campaign link), the full chain shows exactly which hop diverged, rather than just the final URL.

***

## Non-Essential Asset Blocking

**Parameter:** `block_non_essential_assets` (boolean)

If you're extracting text or data from a page and don't need its web fonts or the stylesheets it pulls in from other sites, enable `block_non_essential_assets`. Gaffa then stops those files from loading, which saves bandwidth on every request that uses a proxy. The page's own CSS, its scripts, and its XHR and fetch calls still load as normal, so JavaScript single-page apps keep working.

### Setting options <a href="#user-content-setting-options" id="user-content-setting-options"></a>

You can set `block_non_essential_assets` in two ways:

* `"block_non_essential_assets": false` — Non-essential asset blocking disabled (default)
* `"block_non_essential_assets": true` — Non-essential asset blocking enabled

### What it blocks <a href="#user-content-what-it-blocks" id="user-content-what-it-blocks"></a>

When enabled, Gaffa blocks:

* **Every font file**, wherever it's hosted, including the page's own fonts.
* **Stylesheets from another site.** A stylesheet is treated as coming from another site when its host is different from the host of the page you requested. A subdomain or a parent domain of the page's host counts as the same site, so a stylesheet on `cdn.example.com` still loads on `example.com`.

{% hint style="warning" %}
When `block_non_essential_assets` is enabled, pages can look different, because text uses system fonts and styling from other sites won't load. Some pages even lose their styling completely. Don't use this setting for screenshots, PDFs, or anything that depends on layout.
{% endhint %}

### Common use cases <a href="#user-content-common-use-cases" id="user-content-common-use-cases"></a>

This setting is particularly useful for:

* **Extracting text and data** with actions such as <a href="actions/capture-dom.md" target="_blank">`capture_dom`</a>, [`generate_markdown`](actions/generate-markdown.md) or [`parse_json`](actions/parse-json.md), where how the page looks doesn't matter
* **Cutting proxy bandwidth** on high-volume scraping jobs, alongside `block_ads` and `max_media_bandwidth`

**Example:**

```json
{
  "url": "https://www.allrecipes.com",
  "proxy_location": "us",
  "settings": {
    "block_non_essential_assets": true,
    "actions": [
      {
        "type": "capture_dom"
      }
    ]
  }
}
```

***

## Actions

**Parameter:** `actions` (array)

The `actions` parameter defines the specific tasks you want Gaffa to perform on the page once it loads. Actions are executed in the order they appear in your array and can include tasks such as waiting for elements, capturing screenshots, generating Markdown, printing to PDF, and more.

We support different types of actions, each designed for specific automation needs. [Learn more about all available actions here](actions/).

**Example:**

```json
{
  "url": "https://example.com",
  "settings": {
    "actions": [
      {
        "type": "wait",
        "selector": "table"
      },
      {
        "type": "print",
        "size": "A4",
        "margin": 20,
        "orientation": "portrait"
      }
    ]
  }
}
```

***

## Complete Example

Here's a browser request using multiple settings parameters:

```json
{
  "url": "https://www.bbc.com/",
  "proxy_location": "us",
  "async": false,
  "max_cache_age": 0,
  "settings": {
    "record_request": false,
    "max_media_bandwidth": 0,
    "time_limit": 60000,
    "block_ads": true,
    "actions": [
      {
        "type": "wait",
        "selector": "table"
      },
      {
        "type": "print",
        "size": "A4",
        "margin": 20,
        "orientation": "portrait"
      }
    ]
  }
}
```
