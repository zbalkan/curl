---
c: Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
SPDX-License-Identifier: curl
Title: CURLOPT_SSL_FALSESTART
Section: 3
Source: libcurl
See-also:
  - CURLOPT_TCP_FASTOPEN (3)
Protocol:
  - TLS
TLS-backend:
  - none
Added-in: 7.42.0
---

# NAME

CURLOPT_SSL_FALSESTART - TLS false start

# SYNOPSIS

~~~c
#include <curl/curl.h>

CURLcode curl_easy_setopt(CURL *handle, CURLOPT_SSL_FALSESTART, long enable);
~~~

# DESCRIPTION

Deprecated option. No TLS backend supports this feature anymore.

# DEFAULT

0

# %PROTOCOLS%

# DEPRECATED

Deprecated since 8.15.0.

# %AVAILABILITY%

# RETURN VALUE

With TLS support, this option returns CURLE_NOT_BUILT_IN.
