---
description: >-
  How many browser requests you can run at once, how the async queue works, and
  the errors you see when you hit a limit.
---

# Concurrency and Queueing

Your plan sets how many browser requests you can run at the same time. This is your **concurrency limit**. This page explains how synchronous and asynchronous requests use it, what happens to async requests that have to wait, and the errors you'll see when you hit a limit.

### How concurrency works

Your concurrency limit is the number of browser requests you can have running at the same time. For example, with a limit of 3, you can run 3 requests at once. A 4th request has to wait until one finishes.

* Synchronous and asynchronous requests count towards the same limit. A running sync request takes up space an async request could use, and vice versa.
* A request counts towards your limit until it completes, fails, or times out.
* A request served from the [cache](parameters.md#caching) doesn't count towards your limit.

Your current limit is returned in the `X-Concurrency-Limit` header whenever you hit it.

{% hint style="info" %}
This page covers browser requests (`POST /v1/browser/requests`). For how long a request is allowed to run, see [Synchronous & Asynchronous Requests](parameters.md#synchronous-and-asynchronous-requests) and [Time Limit](settings.md#time-limit).
{% endhint %}

### Limits by plan

<table><thead><tr><th width="145.21807861328125">Plan</th><th width="189">Maximum requests that can run at once (concurrency limit)</th><th width="211">Longest time a request can run (maximum runtime)</th><th>Maximum requests that can wait in the queue (queue size)</th></tr></thead><tbody><tr><td>Pay As You Go</td><td>1</td><td>60 seconds</td><td>10</td></tr><tr><td>Starter</td><td>1</td><td>60 seconds</td><td>10</td></tr><tr><td>Startup</td><td>3</td><td>2 minutes</td><td>15</td></tr><tr><td>Growth</td><td>10</td><td>5 minutes for async requests, 2 minutes for sync requests</td><td>20</td></tr></tbody></table>

{% hint style="info" %}
To see how the queue size is calculated, read [How many requests can wait in the queue](concurrency-and-queueing.md#how-many-requests-can-wait-in-the-queue).
{% endhint %}

If you're on a custom plan, your limits may be different. The headers on a `429` response show your actual limits (see [Response headers](concurrency-and-queueing.md#response-headers)).

### Synchronous requests

If you send a synchronous request (`async: false`) when you've already reached your concurrency limit, it's rejected straight away. It isn't queued.

**Response:** `429 Too Many Requests`

```json
{
  "error": {
    "type": "browser_request",
    "code": "concurrency_limit_exceeded",
    "message": "You have 1 active requests. Your plan allows 1 concurrent requests."
  }
}
```

**What to do:** wait a few seconds (the `Retry-After` header says how long) and send it again. If you want to send lots of requests at once, use async requests instead, so they wait in the queue rather than being rejected.

### Asynchronous requests

If you send an asynchronous request (`async: true`) when you've already reached your concurrency limit, it's accepted and put in a queue. The response comes back straight away with `state: "queued"`:

```json
{
  "data": {
    "id": "brq_...",
    "url": "https://demo.gaffa.dev/simulate/table?loadTime=1&rowCount=3",
    "state": "queued",
    "credit_usage": 0,
    "from_cache": false
  }
}
```

Queued requests start in the order you sent them, as soon as one of your running requests finishes. Poll [`GET /v1/browser/requests/{id}`](https://gaffa.dev/docs/api-reference/get-v1-browser-requests-id) to follow the request from `queued` to `pending` to `completed`.

#### The 10-minute start limit

An async request must **start within 10 minutes of being sent**. Time spent waiting in the queue counts towards the 10 minutes.

If a request hasn't started after 10 minutes, it fails without running and doesn't use any credits. You can send it again. When you poll it, you'll see:

```json
{
  "data": {
    "id": "brq_...",
    "url": "https://demo.gaffa.dev/simulate/table?loadTime=1&rowCount=3",
    "state": "failed",
    "credit_usage": 0,
    "error": "timed_out",
    "error_reason": "Not started within 10 minutes of being created",
    "from_cache": false
  }
}
```

{% hint style="warning" %}
A request can also fail before it starts if it reaches its own timeout first. When that happens, `error_reason` is `"Not started before its timeout"`.
{% endhint %}

#### How many requests can wait in the queue?

Because every queued request has to start within 10 minutes, your queue only holds as many requests as your plan can be sure to start in that time.

Take the Startup plan. It runs 3 requests at once, and each one can take up to 2 minutes. In 10 minutes, it can work through 5 rounds of 3 requests, so it can be sure to start 15 queued requests. A 16th might not start in time, so it isn't accepted.

That's where the queue sizes in [Limits by plan](concurrency-and-queueing.md#limits-by-plan) come from:

```
requests that can wait = requests running at once × (10 minutes ÷ longest an async request can run)
```

The queue size depends on your plan's longest async runtime, not on the `time_limit` you set on each request.

If you send an async request when the queue is already full, it's rejected straight away.

**Response:** `429 Too Many Requests`

```json
{
  "error": {
    "type": "browser_request",
    "code": "queue_depth_exceeded",
    "message": "Queue full (10/10): your plan can start 10 queued requests within 10 minutes"
  }
}
```

**What to do:** send requests in batches no bigger than your queue size, and send the next batch as earlier requests finish. If you send more than your queue can hold, the extra requests are rejected straight away rather than being accepted and then failing later because they couldn't start in time.

### Errors at a glance

<table><thead><tr><th>Situation</th><th width="124.4296875">Status</th><th>Error code</th><th>When you see it</th></tr></thead><tbody><tr><td>Sync request, concurrency limit reached</td><td><code>429</code></td><td><code>concurrency_limit_exceeded</code></td><td>When you send the request</td></tr><tr><td>Async request, queue full</td><td><code>429</code></td><td><code>queue_depth_exceeded</code></td><td>When you send the request</td></tr><tr><td>Async request, not started within 10 minutes</td><td>Request fails (<code>failed</code>)</td><td><code>timed_out</code></td><td>When you poll the request</td></tr></tbody></table>

A request rejected with a `429` is still saved to your account as a failed request, with the reason above, so it shows up when you [list your requests](../../api-reference/get-v1-browser-requests.md) with `status=failed`. Rejected requests don't use any credits.

#### Response headers

Both `429` responses include headers you can use in your retry logic:

<table><thead><tr><th width="206.9857177734375">Header</th><th width="251.64990234375">When you get it</th><th>What it tells you</th></tr></thead><tbody><tr><td><code>Retry-After</code></td><td>On both errors</td><td>How many seconds to wait before trying again.</td></tr><tr><td><code>X-Concurrency-Limit</code></td><td>On both errors</td><td>How many requests your plan can run at once.</td></tr><tr><td><code>X-Concurrency-Current</code></td><td>When a sync request is rejected</td><td>How many of your requests are running right now.</td></tr><tr><td><code>X-Queue-Depth</code></td><td>When the queue is full</td><td>How many of your requests are in the queue now.</td></tr><tr><td><code>X-Queue-Depth-Cap</code></td><td>When the queue is full</td><td>How many requests your queue can hold.</td></tr></tbody></table>

### FAQs

#### Do synchronous and asynchronous requests have separate limits?

No. They share the same concurrency limit, so a running sync request takes up room an async request could have used, and the other way round.

#### Why was my synchronous request rejected instead of queued?

Only async requests are queued. A sync request sent when you've reached your concurrency limit gets a `429` with `concurrency_limit_exceeded`. Wait for the `Retry-After` period and try again, or send it as an async request.

#### How many async requests can I queue?

It depends on your plan: 10 on Pay As You Go and Starter, 15 on Startup and 20 on Growth. The `X-Queue-Depth-Cap` header on a `queue_depth_exceeded` error tells you your exact limit.

#### Do rejected requests cost credits?

No. A request rejected with a `429`, or one that fails because it didn't start within 10 minutes, doesn't use any credits.

#### Do cached responses count towards my limit?

No. A request served from the cache returns straight away and doesn't count towards your concurrency limit.
