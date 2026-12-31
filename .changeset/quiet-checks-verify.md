---
'@1001-digital/layers.evm': patch
---

Keep the optional IPFS gateway in Nuxt’s inferred app config so apps without a gateway can typecheck the wagmi plugin. An empty value still leaves the gateway unset.

Serve extracted CSS in EVM apps to prevent Nuxt 4.7 from rendering a client-only component placeholder as a head style during production SSR.
