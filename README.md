# Sykp-Clone

A Java Swing desktop chat prototype with separate chat, voice, and video components. The NetBeans Ant project is under [`chat/`](chat/); its configured main class is `chat.HeadlessChatServer`.

> **Security warning:** This repository is a learning/prototype project, not a production-ready messaging service. The reviewed server code has no visible authentication or TLS. It accepts raw TCP connections on ports **1201** (chat), **1202** (video), and **1203** (voice), and `new ServerSocket(port)` can listen on all local interfaces. Do not expose it to the public Internet or send sensitive data.

## What is present

- A headless Java server for chat, video, and voice connections. The server limits each of those connection groups to two clients.
- Java Swing client and media components in `chat/src/`, with webcam support provided by the checked-in libraries in `chat/lib/`.
- Chat file transfer that stores received files in `received_files/` and forwards them to the other chat client.
- A legacy `chat_server.java` implementation marked deprecated in its source; the current project entry point is `HeadlessChatServer`.

This description reflects the source reviewed in this repository. It does not imply that every client/media workflow has been validated end to end.

## Requirements and build

The project is configured for Java source and bytecode level 1.8 and uses the NetBeans Ant project files under `chat/`. The third-party JAR references in `chat/nbproject/project.properties` are relative to the checked-in `chat/lib/` directory.

With a JDK and Apache Ant installed, build the JAR from the repository root without starting the network server:

```sh
ant -f chat/build.xml jar
```

The configured project main class is `chat.HeadlessChatServer`. Running the project starts TCP listeners on ports 1201–1203; only do so in an isolated, trusted test environment with appropriate firewall rules. The Ant `jar` target succeeded in the review environment using temporary output directories, and the generated archive contains the configured main class; the server itself was not run. No automated test suite was found during this review.

## Security and operational limitations

- The reviewed server/client code does not show authentication or TLS. Treat all traffic as untrusted and unencrypted.
- The chat server converts the incoming file size to an `int` and allocates the byte array before enforcing a size limit. A malicious or malformed size can exhaust memory. Received file names and write behavior also need further hardening before use with untrusted clients.
- The video path uses Java `ObjectInputStream`; no deserialization filter was found in the reviewed code. Do not accept connections from untrusted peers.
- The server's configured maximum is two clients per chat, video, and voice listener. There is no evidence in the reviewed code of account management or production deployment support.

These risks are documented rather than silently changing the wire protocol or server behavior. The application should remain limited to local, controlled experimentation until the networking and file-handling paths are hardened and tested.
