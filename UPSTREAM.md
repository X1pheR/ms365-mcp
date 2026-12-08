# Upstream MS365 MCP

The distribution installs the exact upstream `@softeria/ms-365-mcp-server` 0.200.0 package. No upstream source is patched.

The existing attachment extension supplies `save-mail-attachment`, `promote-mail-attachment` and `cleanup-mail-attachment`. It keeps binary payloads server-side and returns metadata and SHA-256. It preserves the configured tool allowlist, file and size checks, temporary TTL, and explicit promotion into existing document owners.

<!-- SDLC-UPSTREAM-REGISTER:1 -->
```json
{
  "schema_version": 1,
  "upstream": "Softeria/ms-365-mcp-server",
  "baseline": "@softeria/ms-365-mcp-server 0.200.0",
  "patches": [
    {
      "id": "MS365-D01",
      "kind": "divergence",
      "scope": "Retain the existing bounded Outlook attachment save, promote and cleanup extension",
      "local_commits": ["fbdf600", "e9d6fd8", "5d5a0e1", "0f06abb"],
      "checked_on": "2026-12-07",
      "adr": "knowledge/products/ms365-mcp/adr/retain-bounded-outlook-attachments.md",
      "approval_ref": "ms365-d01-operator-decision-2026-12-07"
    }
  ]
}
```
