---
'@tenphi/luna': patch
---

Pin `cross-spawn` 7.1.2, which the MCP SDK pulls in, in place of 7.0.6. Three advisories published for 7.0.x (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh and a third fixed in 7.1.1) cover command and argument injection when spawning on Windows. Luna runs only on macOS, but the production audit gate failed on them, and the shipped npm shrinkwrap now carries the patched version.
