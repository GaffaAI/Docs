---
description: >-
  Install the Gaffa community node for n8n, connect your API key, and run Gaffa
  browser requests from your workflows.
---

# n8n

The Gaffa node for [n8n](https://n8n.io/) runs Gaffa browser requests from inside a workflow. Use it to turn a page into Markdown, extract structured JSON from a page, or send any Gaffa request body you already have. It loads pages in a browser, so it works on JavaScript-heavy sites, and it waits for each request to finish before passing the result to the next node. The node is a verified community node, published on npm as [`@gaffa-dev/n8n-nodes-gaffa`](https://www.npmjs.com/package/@gaffa-dev/n8n-nodes-gaffa). The source is on [GitHub](https://github.com/GaffaAI/n8n-nodes-gaffa).

<figure><img src="../.gitbook/assets/n8n-gaffa-node-canvas.png" alt=""><figcaption></figcaption></figure>

### Install the node

Whether you use n8n Cloud or self-hosted n8n, you can install the Gaffa node from the nodes panel because it is a verified community node.

{% hint style="info" %}
**Note:** Only an instance owner or admin can install community nodes on n8n Cloud and self-hosted n8n. If you are a member, ask your admin to install it. Once it is installed, every member can use it.
{% endhint %}

1. Open a workflow and click **+** to open the nodes panel.
2. Search for **Gaffa**. It appears under **More from the community**.
3. Select **Gaffa** and click **Install node**.

<figure><img src="../.gitbook/assets/n8n-gaffa-nodes-arrows11 (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/n8n-gaffa-install-node-arrow (1).png" alt=""><figcaption></figcaption></figure>

#### Other options for self-hosted n8n

On a self-hosted instance, you can also install by package name. Go to **Settings > Community Nodes**, click **Install**, enter `@gaffa-dev/n8n-nodes-gaffa`, and confirm.

<figure><img src="../.gitbook/assets/Screenshot 2026-10-30 at 1.39.14 PM.png" alt=""><figcaption></figcaption></figure>

If you can run commands on the machine that hosts n8n, you can install with npm instead. Stop n8n, then run:

<pre class="language-bash"><code class="lang-bash"><strong>mkdir -p ~/.n8n/nodes
</strong><strong>cd ~/.n8n/nodes
</strong>npm install @gaffa-dev/n8n-nodes-gaffa
</code></pre>

Start n8n again and search for **Gaffa** in the nodes panel.

**Installing with npm in Docker**

If you run self-hosted n8n in Docker, the `.n8n` folder is inside the container at `/home/node/.n8n`, not on your computer, so `cd ~/.n8n/nodes` on your machine won't find it. Leave n8n running and install inside the container instead. Replace `n8n` with your container's name if it is different:

```bash
docker exec -it n8n sh -c "mkdir -p /home/node/.n8n/nodes && cd /home/node/.n8n/nodes && npm install @gaffa-dev/n8n-nodes-gaffa"
docker restart n8n
```

Keep your `.n8n` data on a Docker volume, as n8n's install instructions recommend. Otherwise, the node is removed whenever you recreate the container.

### Connect your API key

1. Create an API key in your Gaffa dashboard. See [API Authentication](../api-reference/api-authentication.md) for how.
2. In n8n, add a Gaffa node, open **Credentials to connect with**, and choose **Create new credential**.
3. Paste your key into **API Key** and click **Save**. n8n tests the key and shows a success message.

The node sends the key as the `X-API-Key` header on every request.

### Operations

The node has three operations. Choose one in the **Operation** field.

#### 1. Convert to Markdown

Enter a URL and get the page back as Markdown. The node builds a [Generate Markdown](../features/browser-requests/actions/generate-markdown.md) action with inline output, so the Markdown comes back in the response, not as a file link.

**Example:** set **URL** to `https://example.com` and run the node. To keep only part of the page, set **CSS Selector** to an element such as `main` or `article`.

#### 2. Extract to JSON

Enter a URL and the fields you want, and get them back as JSON. The node builds a [Parse JSON](../features/browser-requests/actions/parse-json.md) action with an inline schema. Each field has a name, a type, and a description. Add an **Extraction Instruction** to guide the extraction.

**Example:** set **URL** to `https://example.com` and add two fields:

| Name          | Type   | Description                      |
| ------------- | ------ | -------------------------------- |
| `title`       | String | The main heading of the page     |
| `description` | String | The first paragraph of body text |

The extracted data is in `actions[0].output` of the result, for example `{"title": "Example Domain", "description": "..."}`.

<figure><picture><source srcset="../.gitbook/assets/n8n-extract-to-json-settings-output (1).png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/n8n-extract-to-json-light.png" alt=""></picture><figcaption></figcaption></figure>

#### 3. Send Request

Paste a full Gaffa request body as JSON. The body goes straight to [`POST /v1/browser/requests`](../api-reference/post-v1-browser-requests.md), so you can use any [action](../features/browser-requests/actions/) and [setting](../features/browser-requests/settings.md) Gaffa supports. Use it for anything the other two operations don't cover, such as multi-step actions, tables, or PDFs.

**Example:** turn a table into rows:

```json
{
  "url": "https://example.com/prices",
  "max_cache_age": 0,
  "settings": {
    "time_limit": 60000,
    "actions": [
      { "type": "parse_table", "selector": "table" }
    ]
  }
}
```

#### Use Gaffa in an AI Agent

The node is also available as a **Gaffa Tool**. Connect it to an n8n AI Agent node, and the agent can call Gaffa to read or extract from web pages while it works. It has the same three operations.

### Waiting for completion

Gaffa requests run asynchronously. By default, the node submits the request, checks its status until it finishes, and then returns the result. Two settings under **Options** control this:

<table><thead><tr><th width="186.7371826171875">Option</th><th width="182.29052734375">Default</th><th>What it does</th></tr></thead><tbody><tr><td>Poll Interval</td><td>2000 ms</td><td>Time between status checks</td></tr><tr><td>Poll Timeout</td><td>120000 ms</td><td>How long the node waits before it stops and reports a timeout. If you raise Time Limit, raise this too</td></tr></tbody></table>

To return immediately instead, turn off **Wait for Completion**. The node then returns the request with its `id` and a `pending` or `running` state.

The Gaffa node has no operation for checking a request later. To get the result, add an **HTTP Request** node:

* **Method:** `GET`
* **URL:** `https://api.gaffa.dev/v1/browser/requests/{{ $json.id }}`
* **Send Headers:** on, with a header named `X-API-Key` set to your Gaffa API key

Check the `state` field in the response. When it is no longer pending or running, the request has finished. See [Get a browser request](../api-reference/get-v1-browser-requests-id.md) for the full response.

### Credits and limits

* **Extract to JSON is token-priced.** Its cost depends on how much content the model reads, so it changes from call to call. See [Credits and Pricing](../credits-and-pricing.md).
* **Time Limit** defaults to 60000 ms (60 seconds). It can't be higher than your plan's maximum, or the request fails. For Convert to Markdown and Extract to JSON, set it under **Options**. For Send Request, set `settings.time_limit` in the request body.
* **Max Cache Age** defaults to `0`. Every call fetches the page fresh. Increase it (in seconds) to reuse a recent copy of the page.
* **Proxy Location** and **Record Request** are under **Options** for Convert to Markdown and Extract to JSON. For Send Request, set them in the body. Record Request doubles the time-based credit cost, and Proxy Location adds a charge for proxy bandwidth.

### Example workflows

These templates are published in the n8n template library. Each one puts the Gaffa node to work on a real job, alongside standard n8n nodes. Open a template and click **Use for free** to import it into your instance. You need the Gaffa node installed and a Gaffa API credential first.

#### Leads and sales

**Qualify inbound website leads from forms using Gaffa and HubSpot**

<figure><img src="../.gitbook/assets/n8n-template-lead-to-hubspot.png" alt=""><figcaption></figcaption></figure>

When someone submits an n8n Form, the workflow skips leads already in HubSpot, then reads the company's website. It extracts the company name, industry, what the company sells, and whether it fits your ideal customer. It creates or updates the HubSpot contact as OPEN or UNQUALIFIED and adds a follow-up task for OPEN leads. If the website can't be read, it saves the lead as NEW with a review task. It uses the Extract to JSON operation.

[View the template](https://n8n.io/workflows/20831)

**Track and update company job openings in Airtable with Gaffa**

<figure><img src="../.gitbook/assets/n8n-template-jobs-to-airtable.png" alt=""><figcaption></figcaption></figure>

Every Monday, the workflow reads each company's careers page from Airtable and extracts the open roles with title, team, location, and link. It adds new roles to a Jobs table, marks roles that have disappeared as closed, and updates each company's open and new role counts. It uses the Send Request operation with a Parse JSON action.

[View the template](https://n8n.io/workflows/21054-track-and-update-company-job-openings-in-airtable-with-gaffa/)

#### Monitoring pages

**Track web page table changes with Google Sheets and Gaffa**

<figure><img src="../.gitbook/assets/n8n-template-table-to-sheets.png" alt=""><figcaption></figcaption></figure>

Every morning, the workflow reads a table from a web page and compares it with a Google Sheet by a key column. It adds new rows, updates changed rows, marks removed rows, and logs every change with before and after values on a Changes tab. It uses the Send Request operation with a Parse Table action.

[View the template](https://n8n.io/workflows/21055-track-web-page-table-changes-with-google-sheets-and-gaffa/)

**Archive changed web pages as PDFs in Google Drive with Google Sheets and Gaffa**

<figure><img src="../.gitbook/assets/n8n-template-page-to-pdf.png" alt=""><figcaption></figcaption></figure>

Every morning, the workflow checks each page listed in a Google Sheet. When a page's content has changed since the last run, it saves a dated PDF of the page to Google Drive and records the change in the sheet. Unchanged pages are only marked as checked. It uses the Send Request operation, with Generate Markdown and Print actions in one request.

[View the template](https://n8n.io/workflows/21056-archive-changed-web-pages-as-pdfs-in-google-drive-with-google-sheets-and-gaffa/)

**Email article digests from any web page with Gaffa and Resend**

<figure><img src="../.gitbook/assets/n8n-template-article-digest.png" alt=""><figcaption></figcaption></figure>

Every hour, the workflow reads the article list on a page you choose and extracts each article's title, link, and date. It remembers which articles it has already seen and emails only the new ones as a single digest. It works on sites that have no RSS feed. It uses the Send Request operation with a Parse JSON action.

[View the template](https://n8n.io/workflows/19418)

#### Content and data

**Convert URLs from Google Sheets to Google Drive markdown files with Gaffa**

<figure><img src="../.gitbook/assets/n8n-template-urls-to-markdown.png" alt=""><figcaption></figcaption></figure>

On a schedule, the workflow reads URLs from a Google Sheet, converts each page to clean markdown, and saves it as a file in Google Drive. It marks each row as done, so you can keep adding URLs and later runs pick up only the new ones. It uses the Convert to Markdown operation.

[View the template](https://n8n.io/workflows/18782)

**Extract structured JSON from web pages via a webhook API using Gaffa**

<figure><img src="../.gitbook/assets/n8n-template-webhook-to-json.png" alt=""><figcaption></figcaption></figure>

Turns n8n into a small extraction API. Other apps POST a batch of URLs and the fields they want, and get a job ID back straight away. The workflow extracts the fields from each page, retries rate limits and timeouts, then posts the results to the caller's callback URL with a signature. A second endpoint returns a job's status and results. Both endpoints use header authentication. It uses the Send Request operation with a Parse JSON action.

[View the template](https://n8n.io/workflows/21057)

See [all Gaffa templates](https://n8n.io/workflows/?q=gaffa) in the n8n library.
