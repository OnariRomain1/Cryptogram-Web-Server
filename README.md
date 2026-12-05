# Cryptogram Web Server

A C-based systems programming project that combines a lightweight HTTP server with a cryptogram puzzle game. The project explores low-level networking, multithreading, dynamic memory management, file I/O, and character substitution without relying on a web framework.

## Features

- TCP server using POSIX sockets on port `8000`.
- Thread-based handling of incoming client requests using POSIX threads.
- Basic HTTP GET request parsing and static file serving.
- Quote loading from a text file into a dynamically allocated linked list.
- Random quote selection and experimental substitution-based puzzle generation.
- Player letter mappings and preliminary puzzle-solving logic.

## Technologies

| Technology | Purpose |
| --- | --- |
| C | Core application and game logic |
| POSIX sockets | TCP networking and client connections |
| POSIX threads (pthreads) | Concurrent request handling |
| POSIX file I/O | Reading and serving static files |
| GCC | Compiling and linking the application |

## Architecture

The application consists of two main components:

**HTTP server:** Creates a listening socket, accepts incoming connections, starts request-handling threads, extracts requested paths, and sends file contents in HTTP responses.

**Cryptogram engine:** Reads quotes and authors from a local text file, stores them in a linked list, selects a puzzle, and contains routines for generating letter substitutions and tracking player guesses.

## Getting Started

### Prerequisites

- Linux or Windows Subsystem for Linux (WSL)
- GCC with POSIX thread support
- A `quotes.txt` file in the working directory
- A directory containing the static files to serve

### Compile

Save the supplied C source as `main.c`, then compile it from the project directory:

```bash
gcc -pthread main.c -o main
```

### Run

This is a development prototype. Use only in an isolated local development environment with non-sensitive sample files; do not expose the server to external networks.

The program expects a static-file directory as its first command-line argument. Stop it with `Ctrl+C` when finished.

### Quote File Format

The quote loader expects each quote to be followed by an author line beginning with `--`, with entries separated by blank lines. For example:

```text
The journey of a thousand miles begins with a single step.
-- Lao Tzu

Well done is better than well said.
-- Benjamin Franklin
```

## Core Functions

| Function | Responsibility |
| --- | --- |
| `server()` | Creates and binds a TCP listening socket. |
| `parseGet()` | Extracts a requested path from an HTTP request. |
| `response()` | Constructs an HTTP response and sends file contents. |
| `LoadPuzzles()` | Loads quotes and authors into a linked list. |
| `getPuzzle()` | Selects a quote from the puzzle collection. |
| `shuffle()` | Attempts to randomize a substitution key. |
| `initialization()` | Prepares puzzle and player state. |
| `populatePlayerKey()` | Records a player's letter mapping. |
| `handleGame()` | Contains preliminary puzzle interaction logic. |
| `isGameOver()` | Contains preliminary puzzle completion checks. |

## Project Status

This project is an educational prototype. The HTTP file-serving path is connected to the server loop, while cryptogram request routing and complete gameplay are still under development. The supplied source has not been validated as a fully functional or production-ready server.

### Future Improvements

- Complete the substitution cipher and puzzle validation logic.
- Connect game request handlers to HTTP routing.
- Improve input validation, memory safety, and resource cleanup.
- Isolate each player's game state and improve thread safety.
- Add a browser-based game interface and automated tests.
- Harden HTTP handling before considering network deployment.

## Learning Objectives

This project demonstrates hands-on exploration of network programming, operating system interfaces, pointers, linked lists, concurrency, and the relationship between HTTP requests and server-side application logic.

## Author

**Onari Romain**

[GitHub](https://github.com/OnariRomain1)
