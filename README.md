# HTTP QUERY Security Research Lab

A small, containerised lab to observe the  behaviour of the HTTP `QUERY` method ([RFC 10008](https://www.rfc-editor.org/rfc/rfc10008.html)) and potential security implications.

Built in a minimal FastAPI service with a mock dataset of two users and their bank accounts including:
- **Authentication:** bearer tokens in the `Authorization` header, mapped to two test users
- **Authorisation:** object-level ownership enforcement on all three routes
- **Reverse proxy:** Nginx, forwarding requests unchanged and writing a standard access log
- **Cache:** Varnish, configured to cache `QUERY` responses with a key using the request body, method, content type and caller identity
- **Request fixtures:** reusable JSON bodies for repeatable `POST`/`QUERY` requests

## Running it

```bash
docker compose up --build
```

### Sending requests

Test credentials, request fixtures and ready-to-use commands for all three methods are in [`requests/README.md`](requests/README.md).

### Viewing logs

```bash
docker compose logs nginx
docker compose logs app
```

## Experiments
All experiments ran are documented in [`research/notes.md`](research/notes.md).