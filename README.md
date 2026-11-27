# ktema-hub

The files Ktema Systems publishes, and nothing else.

This repository holds no source. A build deposits what it produced, and a reader
reaches a file through the index the corpus hub states:

    https://raw.githubusercontent.com/ktema-systems/corpus-board/main/index.json

Each row names the file, where it is published, the size, and the SHA-256 to
check it against. A bundle states the member its Ed25519 signature sits in, and
the fingerprint of the key is `SIGNING-KEY` inside that bundle; the other files
carry a digest, which establishes the file is the one stated.

A copy is published as a release asset. The repository holds no artifact in its
tree, because a git repository that carried 90 MB of video and logs would make
every clone pay for what only one reader wants.
