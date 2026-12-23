# AI Chat 1.3.2

- Verify compatibility with the official Kujo 1.11.0 release.
- Drain streams after shutdown checkpoint failures, wait for socket capacity and avoid loading attachment contents for metadata requests. Upgrade parse5 to 8.1.1 and refresh semver, the HTTP parser and free-model catalog.

Use npm ci and point AI_SDK_PATH to the src directory from AI SDK 1.3.0. The bridge fixture runs offline. Deployed acceptance and live provider qualification remain separate.
