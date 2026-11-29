<div align="center">

# Nginx Starter Project

A hands-on NGINX configuration for learning static file serving, location matching, redirects, rewrites and round-robin load balancing across three Express servers.

![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

This project sets up and configures NGINX as both a web server and a load balancer. A single, fully commented `nginx.conf` serves small static HTML pages through different `location` styles (exact, prefix, regex, `alias`, `try_files`), demonstrates a `307` redirect and a `rewrite` rule, and proxies `/proxy/` to an upstream group of three Node.js/Express backends running on ports 1111, 2222 and 3333.

## Features

- Portable static file serving: every path is relative to the `-p` prefix, so the config runs unchanged on macOS, Linux and Windows
- Exact (`=`), prefix and case-insensitive regex (`~*`) location matching
- `alias` vs `root` comparison (`/carbs` serves the `vegetables` folder)
- `try_files` with custom index files (`/colors`, `/counter/<digits>`)
- Temporary redirect (`/carbss` returns `307` to `/vegetables/`)
- URL rewriting (`/numbers/<word>` is rewritten to `/counter/<word>`)
- Load balancing (default round robin) via an `upstream` block across three Express servers started in parallel with `npm-run-all`

## Tech Stack

| Layer | Technology |
|-------|------------|
| Web server / load balancer | NGINX |
| Backend servers | Node.js, Express 4 |
| Process runner | npm-run-all |
| Static content | HTML |

## Getting Started

### Prerequisites
- [NGINX](https://nginx.org) (latest stable)
- Node.js 18+ and npm (for the load-balancing backends)

### Installation & Run

1. **Install NGINX** (e.g. `brew install nginx`, `sudo apt install nginx`, or the [official download](https://nginx.org)).

2. **Clone the repository:**

   ```bash
   git clone https://github.com/patricnilackshan/nginx-starter.git
   cd nginx-starter
   ```

3. **Start NGINX with the project config.** All paths in `nginx.conf` are relative to the `-p` prefix, so it works from any location and OS, with no edits needed. It listens on port `8080` and writes logs to `logs/`:

   ```bash
   nginx -p "$(pwd)" -c nginx.conf
   ```

   Then open http://localhost:8080.

4. **Reload after editing the configuration:**

   ```bash
   nginx -p "$(pwd)" -c nginx.conf -s reload
   ```

5. **Start the backend servers to test the load balancer** (in a second terminal):

   ```bash
   cd server
   npm install
   npm run start      # runs index_1.js, index_2.js and index_3.js in parallel (ports 1111, 2222, 3333)
   ```

   Refresh http://localhost:8080/proxy/ to see requests rotate across the three backends.

6. **Stop NGINX:**

   ```bash
   nginx -p "$(pwd)" -c nginx.conf -s stop
   ```

## Usage

The following routes are configured on `127.0.0.1:8080`:

| Route | Behavior |
|-------|----------|
| `/` | Serves the root `index.html` |
| `/proxy/` | Load-balanced proxy to the upstream servers on ports 1111 / 2222 / 3333 |
| `/vegetables/` | Serves `vegetables/index.html` |
| `/carbs` | `alias` to the `vegetables` folder |
| `/carbss` | `307` redirect to `/vegetables/` |
| `/fruits/` | Serves `fruits/fruits.html` as the index |
| `/colors` | Serves `colors/colors.html` via `try_files` |
| `/counter/[0-9]+` | Serves the root `index.html` via `try_files` |
| `/numbers/<word>` | Rewritten to `/counter/<word>` |

Refreshing `/proxy/` cycles through the responses `I am an endpoint 1111`, `2222` and `3333`.

## Project Structure

```
nginx-starter/
├── nginx.conf          # commented NGINX config: upstream, locations, redirect, rewrite
├── index.html          # root page
├── vegetables/         # index.html for /vegetables/ and /carbs
├── fruits/             # fruits.html for /fruits/
├── colors/             # colors.html for /colors
├── logs/               # access/error logs and pid (contents gitignored)
└── server/             # three Express backends (index_1/2/3.js) for load balancing
    └── package.json    # start script runs all three with npm-run-all
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
