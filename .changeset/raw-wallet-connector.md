---
'@1001-digital/components.evm': patch
---

Preserve the original wallet connector when connecting while Wagmi is restoring a session. This prevents a stack overflow when a user connects immediately after opening the site.
