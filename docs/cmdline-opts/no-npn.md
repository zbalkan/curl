---
c: Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
SPDX-License-Identifier: curl
Long: no-npn
Tags: Versions HTTP/2
Protocols: HTTPS
Added: 7.36.0
Mutexed:
Requires: TLS
Help: Disable the NPN TLS extension
Category: deprecated
Multi: boolean
See-also:
  - no-alpn
  - http2
Example:
  - --no-npn $URL
---

# `--no-npn`

curl never uses NPN. This option has had no effect since 7.86.0.
