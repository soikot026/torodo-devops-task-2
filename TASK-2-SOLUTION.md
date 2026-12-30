# Task 2: Reproducible Release Build

## Commands and results

Compared the two uploads by unpacking them and running diff. Many text files differ, and upload-1 has an extra config/local-overrides.json with "debug": true. BUILD-INFO.json in upload-1 says builder lipsa@LAPTOP-K7Q2M, upload-2 says ci@build-runner-02.

Checked fingerprints: prod BUILD-INFO.json hash 06c0233484db09a96a31999e8597e46c67a5065b43f7c5a85ee6d931e2373aae matches upload-2 exactly. Upload-1 BUILD-INFO.json hash is 580a6af5cf0f0374da6f5aca26c476f73dadaa12d5641912833f285d45c97ffe.

Built twice with python build.py: first sha256 47f2ecaf..., second feccbbd9... — different.

## Change in build.py

Removed built_at (current time) and build_id (random uuid) from BUILD-INFO.json, because they change on every build. After the change, BUILD-INFO.json is identical across two builds (diff shows no difference).

## Explanation (write in your own words before submitting)

Upload-2, the CI build, is live in production. I know this because the SHA-256 fingerprints from prod-api-01 match upload-2's files exactly, for example BUILD-INFO.json, while upload-1's hashes are different. Upload-1 was built on a laptop and even contains a local debug config, which explains why staging showed debug true. Two builds of the same code should be exactly the same so that a checksum proves what is running in production really came from the source code. If every build gives a different hash, nobody can verify the release or audit it. Reproducible builds also make debugging easier because the file you test is the file you ship.
