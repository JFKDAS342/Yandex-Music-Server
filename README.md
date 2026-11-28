# Yandex Music Server

A local web application project that combines a **C++ HTTP server**, a **Python helper**, and a browser-based frontend to work with Yandex Music data.

## Overview

The project is designed around a local client-server workflow:

1. The user provides a Yandex Music token through the web interface.
2. The browser sends a request to the local C++ server.
3. The server invokes a Python helper that uses the `yandex_music` library.
4. The helper returns data in JSON format for the frontend.

The project has been developed as a learning exercise in integrating components written in different programming languages.

## Technology Stack

- **C++** — local HTTP server
- **Winsock** — Windows socket networking
- **Python** — data retrieval helper
- **yandex_music** — Python library for interacting with Yandex Music
- **HTML, CSS, JavaScript** — browser interface
- **JSON** — data exchange between components
- **Visual Studio** — Windows development environment

## Main Concepts

- Handling HTTP requests in a local server.
- Parsing query parameters.
- Launching an external Python process from C++.
- Capturing process output and returning JSON responses.
- Connecting a browser frontend to a local backend.

## Development Environment

The project targets Windows and uses the Visual Studio solution included in the repository. Python and the required Python package must be installed separately.

## Security Note

Treat your Yandex Music token as a password. Do not commit real tokens, credentials, or personal account data to the repository. Use test data in screenshots and demonstrations.

## Purpose

This project demonstrates cross-language integration, local HTTP server development, process management, and communication between a web frontend and a native backend.

## Author

[JFKDAS342](https://github.com/JFKDAS342)
