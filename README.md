# Word Visual & Layout QA Verifier: agent integration kit

Check AI-generated Word (`.docx`) documents for layout problems before sending them to a person. The checker reads the document structure, renders the document with LibreOffice Writer, and measures the rendered pages. It returns a JSON report with `status` of `pass`, `warn`, or `fail`, plus issue codes and the page or paragraph of each issue. It reports problems and does not edit the document.

- Apify Store listing (after publishing): https://apify.com/balmy_carving/docx-visual-layout-qa-verifier
- Actor: `balmy_carving/docx-visual-layout-qa-verifier`
- Pricing: https://apify.com/balmy_carving/docx-visual-layout-qa-verifier/pricing

This repository contains integration instructions and discovery files only. The checker itself runs on Apify.

## Office QA Suite

This checker is part of an Office QA Suite. Each checker takes one file per run, accepts a public HTTPS URL or base64, and returns a JSON `pass`, `warn`, or `fail` report.

| Format | Checker | Store listing | MCP endpoint |
| --- | --- | --- | --- |
| Spreadsheets and PDFs | Spreadsheet & PDF QA Verifier | https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier` |
| PowerPoint (`.pptx`) | PowerPoint Visual & Layout QA Verifier | https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier` |
| Word (`.docx`) | Word Visual & Layout QA Verifier | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |
| Charts (SVG, HTML, PNG) | Chart & SVG Visual Layout QA Checker ($0.04/chart) | https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier` |
| HTML email and newsletters | HTML Email & Newsletter Rendering QA Checker ($0.04/email) | https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier` |
| Contract bundles | Contract Bundle Consistency & Cross-Reference Auditor ($0.10/bundle, `contract-bundle` mode of the Word Actor) | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |

Chart & SVG Visual Layout QA Checker costs $0.04/chart, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/chart-svg-visual-layout-qa-verifier`. [Starter kit](https://github.com/jmeitz-claw/chart-svg-visual-layout-qa-verifier-mcp).

Contract Bundle Consistency & Cross-Reference Auditor costs $0.10/bundle, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/contract-bundle-consistency-auditor`. [Starter kit](https://github.com/jmeitz-claw/contract-bundle-consistency-auditor-mcp).

HTML Email & Newsletter Rendering QA Checker costs $0.04/email, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/html-email-visual-layout-qa-verifier`. [Starter kit](https://github.com/jmeitz-claw/html-email-visual-layout-qa-verifier-mcp).

## Price per check

Planned pricing is pay-per-event. Platform usage costs are included in these prices. Prices apply only after pricing is configured on the Actor; see the Pricing tab for current prices.

| Event | Price | When it is charged |
| --- | --- | --- |
| `docx-checked` | $0.03 | Once per checked `.docx` document, after the report is saved |
| `apify-actor-start` | $0.00005 | When the Actor starts (once for up to 1 GB of memory, then once per GB) |

There is no additional charge for writing the report to the dataset.

No `docx-checked` event is charged when the run input is invalid, when the URL is rejected or the download fails (for example HTTP 404), or when the file is rejected as an unsupported type (`INPUT_UNSUPPORTED_TYPE`) or as too large (`INPUT_TOO_LARGE`). The automatic start event is separate and can apply to failed runs.

A document that is checked and contains layout problems is charged. A file named `.docx` that cannot be read as a Word document (`DOCX_UNREADABLE`) also produces a charged report, as do reports for render failures and engine timeouts.

## Endpoint

The checker is exposed through Apify's hosted MCP server, scoped to this one Actor:

```
https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier
```

- Transport: Streamable HTTP.
- Tool name: `balmy_carving--docx-visual-layout-qa-verifier`. The server also adds `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` when an Actor tool that starts a run is loaded.
- Authentication is required to run the Actor. Use either:
  - Apify OAuth sign-in, if your MCP client supports OAuth, or
  - the header `Authorization: Bearer <APIFY_TOKEN>`, where the token is your Apify API token or a prepaid, spend-capped token that an agent buys from Apify AGI (agentic payments, minimum $1, experimental).

You can also call the default Apify MCP server at `https://mcp.apify.com` and run the Actor by name with `call-actor`.

## Cursor

Add to `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` globally:

```json
{
  "mcpServers": {
    "docx-visual-layout-qa": {
      "url": "https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Replace `<APIFY_TOKEN>` with your Apify API token, or omit the `headers` object to sign in with Apify OAuth. Do not commit a real token to a repository.

## Claude Desktop and claude.ai

Add a custom connector with the scoped URL:

1. Open **Customize**, then **Connectors** (in Claude Desktop: **Settings**, then **Connectors**).
2. Add a custom connector named `Word Layout QA` with the URL `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier`.
3. Under **Sign-in method**, choose **OAuth** to sign in to Apify, or **API key** with **Authorization: Bearer** and paste your Apify API token.

Claude connects to remote MCP servers from Anthropic's cloud, so the server must be reachable on public HTTPS port 443. `mcp.apify.com` is.

## LangChain (Python, `langchain-mcp-adapters`)

```python
import os
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient(
    {
        "docx_visual_layout_qa": {
            "transport": "http",
            "url": "https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier",
            "headers": {"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
        }
    }
)
tools = await client.get_tools()
```

## CrewAI

```python
import os
from crewai import Agent
from crewai.mcp import MCPServerHTTP

agent = Agent(
    role="Document QA reviewer",
    goal="Check generated Word documents before delivery",
    backstory="Reviews documents produced by other agents.",
    mcps=[
        MCPServerHTTP(
            url="https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier",
            headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
            streamable=True,
        )
    ],
)
```

## Direct REST call

`POST /v2/actors/:actorId/run-sync-get-dataset-items` runs the Actor and returns its dataset items in the HTTP response. The response is HTTP 408 if the run exceeds 300 seconds.

```bash
curl -X POST \
  "https://api.apify.com/v2/actors/balmy_carving~docx-visual-layout-qa-verifier/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"fileUrl": "https://example.com/docs/quarterly-report.docx"}'
```

`https://example.com/...` is a placeholder. Use a public HTTPS link to your own file.

## Direct MCP call

```bash
# Example tools/call body. Send it only after the MCP initialize handshake,
# and include the Mcp-Session-Id header if the server returned one.
curl -X POST \
  "https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "balmy_carving--docx-visual-layout-qa-verifier",
      "arguments": {"fileUrl": "https://example.com/docs/quarterly-report.docx"}
    }
  }'
```

The Actor tool returns the run's storage IDs, not the report itself. Read the report with `get-dataset-items` and the returned dataset ID, or with `get-key-value-store-record` for the `OUTPUT` key.

## Input

Provide exactly one of `fileUrl` or `fileBase64`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fileUrl` | string | — | Public HTTPS URL of one `.docx` file. |
| `fileBase64` | string | — | Base64-encoded `.docx` content. Use instead of `fileUrl`. Requires `fileName`. |
| `fileName` | string | — | Required with `fileBase64`, for example `report.docx`. Optional with `fileUrl`. |
| `checks` | array | all | Subset of `structure`, `layout`, `overlap`, `tables`, `images`, `placeholders`, `headings`, `toc`, `blank`, `revisions`, `fonts`, `contrast`. Omit to run all checks. |
| `minFontPt` | number | `8.0` | Rendered text smaller than this size (in points) is reported as `DOCX_FONT_TINY`. |
| `maxBytes` | integer | `20971520` | Maximum file size (default 20 MB). |
| `maxPages` | integer | `100` | Documents with more rendered pages than this limit are rejected with `INPUT_TOO_LARGE`. |
| `failOnWarnings` | boolean | `false` | If `true`, any warning makes the status `fail`. |

## Issue codes

| Code | Severity | `checks` value | Meaning |
| --- | --- | --- | --- |
| `DOCX_UNREADABLE` | error | Always checked | Corrupt zip or invalid `.docx` OOXML. |
| `DOCX_TEXT_CLIPPED_MARGIN` | error | `layout` | Rendered text leaves the page box or sits significantly past the printable margins. |
| `DOCX_TEXT_OVERLAP` | error | `overlap` | Rendered text from distinct blocks overlaps. |
| `DOCX_TABLE_OVERFLOW` | error | `tables` | A table is wider than the printable page, or rendered table content passes the right margin. |
| `DOCX_IMAGE_BROKEN` | error | `images` | A missing or unreadable embedded image, or a broken image relationship. |
| `DOCX_IMAGE_OFF_PAGE` | error | `images` | Drawing or image extents extend beyond the page. |
| `DOCX_PLACEHOLDER_LEFT` | error | `placeholders` | Leftover template placeholders or unfilled content controls. |
| `DOCX_HEADING_SKIP` | warning | `headings` | The heading outline skips a level. |
| `DOCX_TOC_STALE` | warning | `toc` | A table-of-contents field is empty, still says to update, or points at a missing bookmark. |
| `DOCX_BLANK_PAGE` | warning | `blank` | A rendered page has no text and no visual content. |
| `DOCX_TRACKED_CHANGES_LEFT` | warning | `revisions` | Unresolved insertions, deletions, or comment ranges. |
| `DOCX_FONT_TINY` | warning | `fonts` | Rendered font size is below `minFontPt` (default 8 pt). |
| `DOCX_LOW_CONTRAST` | warning | `contrast` | Text/background contrast is below WCAG AA. |
| `DOCX_RENDER_FAILED` | error | Always checked | LibreOffice could not render the document. |
| `INPUT_UNSUPPORTED_TYPE` | error | Always checked | The file is not a `.docx` file. |
| `INPUT_TOO_LARGE` | error | Always checked | The file exceeds `maxBytes` or the document exceeds `maxPages`. |
| `ENGINE_TIMEOUT` | error | Always checked | The check exceeded the overall time limit. |

## Output

One dataset item per checked file, also stored as the `OUTPUT` key-value record. Example from a clean 3-page Calibri document:

```json
{
  "schemaVersion": "1.0",
  "engineVersion": "0.1.0",
  "status": "pass",
  "file": {
    "name": "clean.docx",
    "bytes": 37327,
    "sha256": "f6bb800bfc229a333f9bef2f7744cd290f8581dd80fbbb952e5925044830c786"
  },
  "summary": {
    "pagesChecked": 3,
    "errorCount": 0,
    "warningCount": 0,
    "infoCount": 0,
    "issueCount": 0
  },
  "fonts": {
    "used": [
      "Calibri",
      "Carlito-Bold",
      "Carlito-Regular",
      "Courier"
    ],
    "substituted": [
      {
        "declared": "Calibri",
        "resolved": "Carlito"
      }
    ]
  },
  "issues": [],
  "runId": "<actor run id>"
}
```

A failed verification (`status: "fail"`) is still a successful run when the report was produced. Read `status` in the report. `warn` means the report contains only warnings. With `failOnWarnings: true`, warnings make the status `fail`.

## Discovery files

- [`llms.txt`](llms.txt): short guide for AI agents.
- [`.well-known/agent-card.json`](.well-known/agent-card.json): A2A Agent Card describing this service, its access endpoints, prices, and input/output schema. [`.well-known/agent.json`](.well-known/agent.json) is the same file under the older name. These files are useful only when hosted at a domain you control.
- [`server.json`](server.json): metadata for the official MCP Registry, describing the remote Apify MCP endpoint above.

## Limits and notes

- Only `.docx` files are supported.
- Rendering uses LibreOffice and can differ from Microsoft Word. Calibri, Cambria, Arial, Times New Roman, and Courier New are mapped to Carlito, Caladea, Liberation Sans, Liberation Serif, and Liberation Mono when the original font is not installed. Substitutions are recorded in `fonts.substituted`.
- Layout checks are heuristics and can miss issues or raise false alarms on complex documents.
- Not checked: writing quality, factual accuracy, and design or brand compliance. No OCR is performed on images.
- `fileUrl` must be public HTTPS. Private, loopback, and link-local hosts are rejected, including after redirects. Use `fileBase64` if you do not want the file downloaded from a URL.
- Do not send files containing secrets or personal data you are not allowed to share with a third-party service.

## License

MIT. See [LICENSE](LICENSE).
