# coolify-deploy-test

A deliberately minimal containerized web app used to test a Coolify deployment
behind Traefik and Cloudflare. Single file, plain Node.js `http`, zero npm
dependencies, no build step.

## Behaviour

- Binds to `0.0.0.0` (not `localhost`) so the reverse proxy can reach it inside
  the container.
- Reads the port from `PORT`, defaulting to `3000`.

## Routes

| Route     | Response                                                     |
| --------- | ------------------------------------------------------------ |
| `GET /`       | HTML page showing hostname, bound port, and current time |
| `GET /health` | `200` with JSON `{"status":"ok"}`                        |

## Run locally

With Node directly:

```sh
node server.js
# or: PORT=8080 node server.js
```

With Docker:

```sh
docker build -t coolify-deploy-test .
docker run --rm -p 3000:3000 coolify-deploy-test
```

Then:

```sh
curl http://localhost:3000/
curl http://localhost:3000/health
```

## Coolify

Deploy as a Dockerfile-based application. Coolify picks up the port from
`EXPOSE 3000`; set `PORT` as an environment variable if you need a different one.
