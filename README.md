# ai-api-testing

API regression tests for the public [Swagger Petstore](https://petstore3.swagger.io/) (OpenAPI 3.0).

- API base URL: `https://petstore3.swagger.io/api/v3`
- OpenAPI document: <https://petstore3.swagger.io/api/v3/openapi.json>

## What is in the collection

`collections/petstore-collection.json` is a Postman collection (format v2.1) that checks the pet lifecycle:

1. **Create pet** (`POST /pet`)
2. **Get pet (after create)** (`GET /pet/{petId}`)
3. **Update pet** (`PUT /pet`)
4. **Get pet (after update)** (`GET /pet/{petId}`)
5. **Delete pet (cleanup)** (`DELETE /pet/{petId}`)
6. **Verify deletion** (`GET /pet/{petId}` must return `404`)

Design:

- `baseUrl` is a collection variable. Override it to point the same tests at another environment.
- `petId` and all other test data (name, category, photo URL, tag) are generated in the pre-request script of step 1, so every run uses its own unique pet and nothing is hard-coded.
- Every request checks the status code documented in the OpenAPI document, the response against the `Pet` schema, and data consistency (what was created or updated is what comes back).
- The collection removes the pet it created (step 5) and confirms it is gone (step 6).
- A collection-level test also checks that no response is a 5xx and that each response takes under 5 seconds.

## Requirements

- [Node.js](https://nodejs.org/) 18 or newer
- [Newman](https://www.npmjs.com/package/newman), the Postman CLI runner:

```bash
npm install -g newman
```

Alternatively, import the collection into the Postman app (File > Import) and run it with the Collection Runner.

## Run

From the project root:

```bash
newman run collections/petstore-collection.json
```

Save a JSON run result into the prepared folder:

```bash
newman run collections/petstore-collection.json \
  --reporters cli,json \
  --reporter-json-export results/petstore-run.json
```

Run against another server:

```bash
newman run collections/petstore-collection.json --env-var "baseUrl=http://localhost:8080/api/v3"
```

Notes:

- Do not run with `--bail`: it stops on the first failure and the cleanup step (5) would be skipped, leaving the pet in the store.
- The public Petstore is a shared demo service. It may be slow, reset data without notice, or be unavailable, which will show up as failed tests.

## Folders

| Path | Purpose |
| --- | --- |
| `collections/` | Postman collections |
| `results/` | Raw run output (ignored by git, folder kept with `.gitkeep`) |
| `reports/` | Generated reports (ignored by git, folder kept with `.gitkeep`) |
