# Architecture

*(Diagram placeholder — clients, Go backend, data stores, and Python worker. Add the rendered diagram here.)*

The Go backend holds the business logic (API, RBAC, sync — see ADR-0001, ADR-0002, ADR-0003, ADR-0004, ADR-0016). Postgres, Redis, and Spaces are the data stores (ADR-0008). A separate Python worker only renders PDFs and processes images (ADR-0004), communicating with the backend over Redis Streams.
