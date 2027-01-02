# Credits and Pricing

## Plans
| Feature | Starter | Startup | Growth |
| --- | --- | --- | --- |
| Price | $29/month | $99/month | $249/month |
| Browser Request API | ✓ | ✓ | ✓ |
| Credits | 9,000 | 35,000 | 100,000 |
| Concurrent Requests | 1 | 3 | 10 |
| Max. Request Runtime | 1 minute | 2 minutes | 5 minutes |
| Data Retention | 7 days | 30 days | 3 months |
| Residential Proxies | ✓ | ✓ | ✓ |

## Plan Descriptions
- Starter: For small and personal projects.
- Startup: Power your startup with automated web data access.
- Growth: For projects ready to scale.

## Pay-as-you-go Credits
| Option | Price |
| --- | --- |
| 5,000 credits | $20 |

Credits can be purchased standalone or added to an existing plan. They come with the same allowances as the Starter plan.

## Browser Requests

Browser requests are charged in terms of credits based on the following factors:

* **Request length:** Billed at 1 credit per 30 seconds, the request takes to run on the browser.
  * If screen recording is enabled, this is doubled to 2 credits per 30 seconds.
* **Proxy bandwidth usage:** All requests that use a `proxy_location` parameter use our network of residential proxies and are billed at 750 credits per 1GB of bandwidth used.
* **Paid Actions:** Some actions will incur additional costs for their usage in a browser request. These are:
  * [JSON Parsing](features/browser-requests/actions/parse-json.md)

Each successful request will deduct the corresponding number of credits from your monthly allowance. Be sure to use as many of your monthly credits as you want, as they don't roll over month to month.

## Mapping Requests

Mapping requests are charged in credits based on how the map is produced:

* 2 credits when Gaffa builds the map.
* 1 credit when it returns a cached map ranked by `search_query`.
* 0 credits when it returns a cached map without `search_query`, or when the request partially fails.
