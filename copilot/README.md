# Arca Research for Microsoft 365 Copilot

The sample app sends no credentials. You can list datasets and read a known record. For searches, [connect in Copilot Studio](https://www.arca.inc/mcp) with OAuth and sign in to Arca Platform. New Search connector accounts get $5 once. When that credit runs out, add prepaid credit in [Platform Billing](https://platform.arca.inc/billing#search-credit) to continue at $12 per 1,000 searches. Listing datasets and reading records are free.

These files build on the v1.0.2 demo package tested in Copilot on November 13, 2026. The agent explicitly shows the returned Arca continuation link. Version 1.0.4 adds Microsoft certification corrections: setup and scope in the description, complete tool descriptions, a white transparent outline icon and explicit clickable source links. A sideloaded app is not a Marketplace listing. This repository does not establish that Microsoft has approved the package.

## Build

With Python 3, from the repository root:

```sh
python3 copilot/package.py /tmp/Arca-Research-Copilot.zip
```

The script checks the file references, tool names, no-auth public endpoint and referral-link output fields before building the ZIP. It does not replace Microsoft's schema validation or a test in Copilot.

Run the regression tests with the development dependencies installed:

```sh
python3 -m pip install -r copilot/requirements-dev.txt
python3 -m unittest discover -s copilot -p 'test_*.py'
```

## Install for personal testing

1. Sign in to Teams with your Microsoft 365 work account.
2. Open Apps, then Manage your apps, then Upload an app.
3. Choose Upload a custom app and select the built ZIP without unpacking it.
4. Add Arca Research for personal use.
5. Open Microsoft 365 Copilot with the same account. Under Agents, open Arca Research.
6. Ask Arca Research to list available datasets.

Custom app upload and Copilot access depend on your Microsoft license and organization policy. If upload is unavailable, your administrator must enable it.

## Check results and the Arca link

With an authenticated connection, try FDA warning letters, PubMed literature and clinical-trial searches. Check that source links open the original records. Search results also include `continueInArca`, which opens the same question in [Arca's research chat](https://www.arca.inc/research). Check that Copilot offers this link and that it opens the intended question. Do not invent a referral URL when a search fails.

The tool descriptions in `mcp-tools.json` are a fixed snapshot, not a live download. Revalidate and retest the package when changing them.

## Support

See [MCP setup and data coverage](https://www.arca.inc/mcp), [support](https://www.arca.inc/support), [privacy](https://www.arca.inc/legal/privacy-policy) and [terms](https://www.arca.inc/legal/terms-of-service).
