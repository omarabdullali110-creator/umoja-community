# umoja-community

The core API of the Umoja community platform, built with NestJS.

Week 1: the design document (`docs/design.md`) and a Communities module that stores communities in memory.

## Run it

```bash
npm install
npm run start:dev
```

The API runs at http://localhost:3000/api. Communities are kept in memory, so they disappear when the server restarts.

## Endpoints

| Method | Endpoint | Notes |
|--------|----------|-------|
| GET | `/api/communities` | Optional `?search=` filters by name, ignoring case |
| GET | `/api/communities/:id` | 404 if the community doesn't exist |
| POST | `/api/communities` | Body: `{ "name": "...", "description": "...", "type": "public" \| "private" }`. Only `name` is required |

Try them with curl:

```bash
curl -X POST http://localhost:3000/api/communities \
  -H "Content-Type: application/json" \
  -d '{"name":"Nairobi Devs","description":"JS developers in Nairobi","type":"private"}'

curl http://localhost:3000/api/communities
curl "http://localhost:3000/api/communities?search=nairobi"
curl http://localhost:3000/api/communities/<id-from-the-create-response>
curl -i http://localhost:3000/api/communities/does-not-exist   # 404
```

## Tests

```bash
npm test           # unit tests for the service and controller
npm run test:e2e   # end-to-end tests of the HTTP endpoints
npm run build
```
