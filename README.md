# Stream Check

A one-page browser test that shows how well someone's internet reaches a home media server,
measured the way a video player sees it: one connection, second by second, plus a comparison
download from Cloudflare's public test server.

The server is passed in the link, not stored here:

    https://atvriders.github.io/stream-check/#t=<speed-test host>&m=<media server host>

The speed-test host must serve an OpenSpeedTest-style `/downloading` file and `/upload` endpoint
with permissive CORS. After the test, the page builds a results link (results are encoded in the
URL fragment, which is never sent to any server) that renders the same charts for whoever opens it.
