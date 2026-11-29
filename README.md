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

- Static file serving from a configurable `$root_folder` document root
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

1. **Download and set up NGINX** from the [official website](https://nginx.org).

2. **Clone the repository** inside your NGINX folder. `nginx.conf` expects the project directory to be named `nginx-Beginner-Project`, so clone it under that name (or update the paths in `nginx.conf`):

   ```bash
   git clone https://github.com/patricnilackshan/Nginx-Starter-Project.git nginx-Beginner-Project
   ```

3. **Set the document root.** Before starting NGINX, set `$root_folder` in `nginx-Beginner-Project/nginx.conf` to the directory that contains `nginx-Beginner-Project` (it currently points to a Windows path, `C:\Users/PATRIC/Downloads/nginx`). For example:

   ```nginx
   set $root_folder "/usr/share/nginx";
   ```

4. **Start NGINX with the custom configuration** (from the NGINX folder):

   ```bash
   ./nginx -c nginx-Beginner-Project/nginx.conf
   ```

5. **Reload NGINX after editing the configuration:**

   ```bash
   ./nginx -c nginx-Beginner-Project/nginx.conf -s reload
   ```

6. **Start the backend servers to test the load balancer:**

   ```bash
   cd nginx-Beginner-Project/server
   npm install
   npm run start      # runs index_1.js, index_2.js and index_3.js in parallel (ports 1111, 2222, 3333)
   ```

7. **Stop NGINX:**

   ```bash
   ./nginx -s stop
   ```

## Usage

The following routes are configured on `127.0.0.1:80`:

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
Nginx-Starter-Project/
├── nginx.conf          # commented NGINX config: upstream, locations, redirect, rewrite
├── index.html          # root page
├── vegetables/         # index.html for /vegetables/ and /carbs
├── fruits/             # fruits.html for /fruits/
├── colors/             # colors.html for /colors
└── server/             # three Express backends (index_1/2/3.js) for load balancing
    └── package.json    # start script runs all three with npm-run-all
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
