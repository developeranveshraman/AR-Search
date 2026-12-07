<p align="center">
  <img src="./banner.svg" width="100%" alt="AR Search">
</p>

<p align="center">
  <b>One API for web, images, videos, news, research papers and code.</b><br>
  Send a search. Get back clean, ranked, de-duplicated results as JSON.
</p>

<p align="center">
  <a href="#get-an-api-key">Get a key</a> ·
  <a href="#make-your-first-request">First request</a> ·
  <a href="#code-examples">Code examples</a> ·
  <a href="#api-reference">API reference</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

---

## What it does

AR Search takes one search request and asks several independent sources at once. It merges the answers into a single ranked list, removes duplicates and returns JSON that is easy to use in your own app, script or research tool.

- **Six search modes:** `web`, `images`, `videos`, `news`, `research` and `code`.
- **One key, one endpoint:** `POST https://arsearch.us.ci/v1/search`.
- **Built for programs:** plain JSON, numbered plain-text context for pasting into other tools, and paging for up to 100 results per request.
- **Honest about gaps:** every response says which sources answered and whether any were unavailable.

| | |
| --- | --- |
| **Base URL** | `https://arsearch.us.ci` |
| **Endpoint** | `POST /v1/search` |
| **Authentication** | An API key in the `Authorization: Bearer` header |
| **Format** | JSON in, JSON out |
| **Limits** | 30 requests per key per minute, 2,000 searches per day across all keys |
| **Access** | By invitation. Request a key with the [form](https://arsearch.us.ci/request). |

> [!NOTE]
> AR Search is a **private, invitation-only service**. You need a personal API key to use it. There are no accounts to create and no website to log in to. Your key is all you need.

---

## Get an API key

1. **Open the request form:** <https://arsearch.us.ci/request>
2. **Fill it in.** Enter your name, your email address and a short description of what you want to use AR Search for (10 to 500 characters). Tick the box that agrees to your details being stored so the owner can review your request, then send it.
3. **Wait for a reply.** The owner reviews each request by hand. If it is approved, your key is sent to the email address you gave. Approval is at the owner’s discretion and there is no guaranteed response time.
4. **Save your key straight away.** Put it in a password manager or a secret store. A key looks like this, `ar_live_` followed by 64 letters and numbers:

   ```
   ar_live_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
   ```

   That one is only an example and will not work.

> [!IMPORTANT]
> The owner cannot read your key back to you, because only a scrambled version is stored. If you lose it, ask for a new one. If it leaks, tell the owner so it can be revoked.

**Good to know**

- You will only be told about a decision by email if the owner chooses to reply. A declined request is not always answered.
- Sending the same request twice does not help. A waiting request from the same email address is only kept once.
- One key per person or application is normal. Ask for separate keys if you run separate projects.

---

## Make your first request

Set your key as an environment variable so it is never typed into a command that gets saved in your history.

**macOS, Linux and Windows (Git Bash or WSL):**

```bash
read -rs -p 'AR Search key: ' AR_SEARCH_KEY
echo
export AR_SEARCH_KEY

curl --silent --show-error --fail-with-body \
  'https://arsearch.us.ci/v1/search' \
  -H "Authorization: Bearer $AR_SEARCH_KEY" \
  -H 'Content-Type: application/json' \
  --data '{"q":"solar energy in India","mode":"research","limit":5}'
```

<details>
<summary><b>Windows PowerShell 7.1 or newer</b></summary>

```powershell
$key  = Read-Host "AR Search key" -MaskInput
$body = @{ q = "solar energy in India"; mode = "research"; limit = 5 } | ConvertTo-Json

Invoke-RestMethod -Uri "https://arsearch.us.ci/v1/search" `
  -Method Post -ContentType "application/json" `
  -Headers @{ Authorization = "Bearer $key" } -Body $body
```

</details>

If it works you get JSON back. The values below are illustrative:

```json
{
  "query": "solar energy in India",
  "mode": "research",
  "time": "any",
  "retrieved_at": "2026-12-06T10:15:00.000Z",
  "elapsed_ms": 912,
  "partial": false,
  "sources": [{ "name": "Crossref", "status": "ok", "matches": 100 }],
  "count": 5,
  "results": [
    {
      "id": 1,
      "title": "An example paper title",
      "url": "https://doi.org/10.0000/example",
      "domain": "doi.org",
      "snippet": "Journal name · Publisher · 2024",
      "source": "Crossref",
      "sources": ["Crossref"],
      "published_at": "2024-03-01T00:00:00.000Z",
      "indexed_at": null
    }
  ],
  "next_cursor": { "Crossref": [0, 5] },
  "context": "[1] An example paper title\nJournal name · Publisher · 2024\nhttps://doi.org/10.0000/example"
}
```

Something went wrong? See [Troubleshooting](#troubleshooting).

---

## Code examples

Run these on a server or on your own computer. Never put a key in website code or a mobile app, because anyone can read it there.

### Python

Install the HTTP library once with `python3 -m pip install requests`, and set `AR_SEARCH_KEY` as shown above.

This example also shows **paging**. It collects up to 500 unique links across several requests.

```python
import os
import requests

ENDPOINT = "https://arsearch.us.ci/v1/search"
headers = {"Authorization": "Bearer " + os.environ["AR_SEARCH_KEY"]}
body = {"q": "moon landing", "mode": "images", "limit": 100}
seen = set()

for batch in range(10):
    response = requests.post(ENDPOINT, headers=headers, json=body,
                             timeout=30, allow_redirects=False)
    if response.status_code != 200:
        raise RuntimeError(f"AR Search returned HTTP {response.status_code}")
    data = response.json()
    for hit in data["results"]:
        if hit["url"] not in seen:
            seen.add(hit["url"])
            print(hit["title"], hit["url"], hit.get("thumbnail"))
        if len(seen) >= 500:
            break
    cursor = data.get("next_cursor")
    if not cursor or len(seen) >= 500:
        break
    body["cursor"] = cursor   # pass it back unchanged to get the next batch
```

### JavaScript (Node.js 22 or newer)

```js
const ENDPOINT = "https://arsearch.us.ci/v1/search";

async function search() {
  const key = process.env.AR_SEARCH_KEY;
  if (!key) throw new Error("Set AR_SEARCH_KEY first");

  const response = await fetch(ENDPOINT, {
    method: "POST",
    redirect: "error",
    signal: AbortSignal.timeout(30000),
    headers: {
      "Authorization": "Bearer " + key,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({ q: "optical fiber", mode: "videos", limit: 10 })
  });

  if (!response.ok) throw new Error("HTTP " + response.status);
  for (const hit of (await response.json()).results) {
    console.log(hit.title, hit.url);
  }
}

search().catch(error => { console.error(error.message); process.exitCode = 1; });
```

### Any other language

You only need to send an HTTPS `POST` with a JSON body and two headers: `Content-Type: application/json` and `Authorization: Bearer <your key>`. Instead of `Authorization`, you may send the key in an `X-API-Key` header.

---

## API reference

### Request

`POST https://arsearch.us.ci/v1/search` with a JSON body of at most 8 KiB.

| Field | Required | Accepted value |
| --- | --- | --- |
| `q` | yes | The search text, 1 to 400 characters after trimming. |
| `mode` | no | `web` (default), `images`, `videos`, `news`, `research` or `code`. |
| `time` | no | `any` (default), `day`, `week`, `month` or `year`. How much dated data exists varies by source. |
| `limit` | no | 1 to 100 results per request. Default 100. |
| `cursor` | no | Leave out for the first request. For the next batch, send the previous `next_cursor` object unchanged. |

Unknown fields are rejected with a `400` error.

> [!TIP]
> Use `POST`. A `GET` request with the same fields as query parameters also works for a quick one-off search, but it puts your search text in the URL, where it can be logged, and it cannot continue to a second page.

### Search modes and sources

Each mode asks a different set of independent sources. Which ones answer can change from request to request, and a few sources are skipped when you set a `time` filter, so always check `sources` and `partial` in the response.

| Mode | Sources it draws on |
| --- | --- |
| `web` | DuckDuckGo, Mwmbl, Wikipedia, GDELT, Hacker News and Crossref |
| `news` | GDELT and Hacker News |
| `research` | Crossref |
| `code` | GitHub and Stack Overflow |
| `images` | Wikimedia Commons and NASA |
| `videos` | Wikimedia Commons and NASA |

### Response

| Field | Meaning |
| --- | --- |
| `query`, `mode`, `time` | What you asked for, echoed back. |
| `retrieved_at` | When the results were gathered, in UTC. |
| `elapsed_ms` | How long the search took on the server. |
| `partial` | `true` if at least one source was unavailable, so the list may be incomplete. |
| `sources` | One entry per source: its `name`, a `status` of `ok` or `unavailable`, and either `matches` or a `reason`. |
| `count` | How many results are in `results`. |
| `results` | The ranked list. See below. |
| `next_cursor` | Pass this back as `cursor` to get more results. `null` means there are no more. |
| `context` | The same results as numbered plain text, ready to paste into a document or a prompt. |

**Each item in `results`**

| Field | Meaning |
| --- | --- |
| `id` | Position in this response, starting at 1. It matches the number in `context`. |
| `title`, `url`, `domain` | The page title, its address and its host name. |
| `snippet` | A short plain-text summary. It can be empty. |
| `source` | The source that gave the best match. |
| `sources` | Every source that returned this link. |
| `published_at`, `indexed_at` | Dates in ISO 8601, or `null` when a source does not provide them. |

**Extra fields for `images` and `videos`:** `kind`, `thumbnail`, `playback` (a direct video address, or `null`), `duration`, `width` and `height`. Some videos can only be played on their source page. Check the source page for credits and reuse terms before you reuse any media.

### Paging

A response holds at most 100 results. To get more:

1. Keep `q`, `mode` and `time` exactly the same.
2. Add `"cursor": <the previous next_cursor>` and send the request again.
3. Stop when `next_cursor` is `null`.

Results can overlap or shift between batches because the sources change. Remove duplicate links on your side, as the Python example does.

### Errors

Errors return JSON in this shape:

```json
{ "error": { "code": "invalid_key", "message": "Supply an active AR Search key for this instance." } }
```

| HTTP status | `code` | What it means and what to do |
| --- | --- | --- |
| 400 | `invalid_request` | Something in the request is wrong. Check the JSON, the `Content-Type` header, the field names and values, the cursor and the 8 KiB size limit. |
| 401 | `invalid_key` | The key is missing, mistyped or has been revoked. Check it, or ask for a new one. |
| 401 | none (plain text: “Owner sign-in required”) | You called an address other than `/v1/search`. Every other address is for the owner only. |
| 405 | `method` | Use `POST`. The `Allow` header lists what is accepted. |
| 429 | `rate_limit` | More than 30 requests in a minute with this key. Wait for the time in the `Retry-After` header. |
| 429 | `daily_limit` | The shared daily budget of 2,000 searches is used up. Try again after midnight UTC. |
| 500 | `internal` | A fault on the server. Try again later. |
| 503 | `sources_unavailable` | Every source failed. Retry shortly, or try another mode. The body still lists each source’s status. |

### Limits at a glance

| Limit | Value |
| --- | --- |
| Requests per key | 30 per minute |
| Searches per day, all keys together | 2,000, resetting at midnight UTC |
| Results per request | 100 |
| Query length | 400 characters |
| Request body | 8 KiB |

Successful responses include an `X-RateLimit-Remaining` header. Rate-limit and availability errors include a `Retry-After` header, in seconds. Quotas may change over time.

---

## Keep your key safe

Your key acts as you. Anyone who has it can use your allowance.

- **Keep it on a server or your own computer.** Never put it in browser code, a mobile app, a public repository, a screenshot or a log file.
- **Use an environment variable or a secret manager,** not a value written inside your code.
- **Never put it in a URL,** such as `?key=...`. URLs end up in logs and browser history. Send it in a header.
- **Do not follow redirects with it.** A real answer comes straight from `https://arsearch.us.ci`. The examples above refuse redirects on purpose.
- **If it leaks,** tell the owner at once so it can be revoked, then update your application with the new key.
- **Remove it from your terminal** when you are done with `unset AR_SEARCH_KEY`.

**Treat results as untrusted.** Links, titles and snippets come from third parties. Do not run, render or trust them blindly. Check original sources before relying on anything, because results can be incomplete, out of date or wrong.

---

## Troubleshooting

| What you see | Likely cause and fix |
| --- | --- |
| `401` and `invalid_key` | The key is wrong, has a space or line break in it, or has been revoked. Copy it again. Make sure it starts with `ar_live_`. |
| “Owner sign-in required”, or a browser login box, instead of JSON | You called the wrong address, such as the home page. Use exactly `https://arsearch.us.ci/v1/search`. |
| `400` and `invalid_request` | Check that the header is `Content-Type: application/json`, that the body is valid JSON, that `mode` is one of the six listed values and that `limit` is between 1 and 100. |
| `429` | Slow down. Wait for the number of seconds in `Retry-After`, then try again. Do not retry in a tight loop. |
| `503`, or `"partial": true` | Some or all sources were unavailable. Wait a few seconds and retry, or switch mode. |
| A timeout | A search can take a few seconds because it asks several sources. Use a timeout of 30 seconds or more. |
| `curl: (6)` or `Could not resolve host` | A network or DNS problem on your side, or a typo in the address. |
| Your key request never got an answer | Requests are reviewed by hand. If you have heard nothing for a long time, contact the person who told you about AR Search. |

---

## FAQ

**Do I need to create an account?**
No. A request for a key is the only step. A key lets you call the API. It does not give you a login.

**Can I use AR Search in a browser?**
Not directly. The website is a private dashboard for the owner. Everyone else uses the API with a key. If you build a web page that needs search, call the API from your own server and send the results to the page.

**Is it free?**
The licence carries no licence fee. Quotas apply and may change.

**Can I use it in a commercial product?**
The licence allows lawful personal, educational and business use under the [Terms and Conditions](TERMS.md). You may not resell access, run an unrestricted proxy, or offer a hosted copy to others.

**Is it open source?**
No. AR Search is proprietary software. See [License and terms](#license-and-terms).

**Where can’t it be used?**
The licence excludes use, operation and deployment in Pakistan, North Korea and China, regardless of nationality.

**Can I run my own copy?**
Only with written permission from the copyright holder. See [Running your own copy](#running-your-own-copy).

---

## Privacy

This is a short summary. It is not a replacement for the [Terms and Conditions](TERMS.md).

- **The request form** stores your name, email address, message, the time and the owner’s decision. They are used only to review and answer your request, and can be deleted if you ask.
- **Your searches** are processed by the service and sent to the sources behind the mode you chose, which apply their own privacy policies. The service keeps no search history on its server.
- **Your key** is stored only as a scrambled value, with a label, a short starting fragment, the creation date, a call counter and the time of last use.
- **Network data.** Hosting services can process IP addresses and logs. Rate limits group network addresses into shared buckets rather than storing them.
- **Avoid sensitive searches.** Do not put passwords, private documents or personal information in a query.

---

## Running your own copy

AR Search runs on Cloudflare Workers with a D1 database. The step-by-step setup is in [DEPLOYMENT.md](DEPLOYMENT.md).

> [!WARNING]
> The software is proprietary. You may only install and run your own copy if the copyright holder has given you the source code **and written permission** to run it. Otherwise use the hosted service through an API key. See [LICENSE.md](LICENSE.md).

---

## License and terms

© 2026 Anvesh Raman. All rights reserved except as stated in the licence.

**You may**

- Use the service for lawful personal, educational and business purposes under the [Terms and Conditions](TERMS.md).
- Adapt and distribute the API client examples in this README inside your own applications.

**You may not, without prior written permission**

- Publish, share, sell, sublicense or distribute the software or changes to it.
- Offer a hosted copy to other people, or resell access to the service.
- Use the AR Search name or branding to suggest an endorsement.
- Use, run or deploy it in Pakistan, North Korea or China, or help others to.

Read the full texts: [LICENSE.md](LICENSE.md) and [TERMS.md](TERMS.md). This summary is for convenience and the licence documents are what apply.

---

## Support

- **Access, keys and quotas:** contact the person or channel that gave you access. Include the key’s label and the time of the problem. **Never send the key itself.**
- **A mistake in this documentation:** open an issue on this repository. Do not paste keys, passwords or private data into an issue.
- **A security problem:** do not post it publicly. Report it privately to the owner through the channel that gave you access.
