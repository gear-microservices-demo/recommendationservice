# recommendationservice

## Protos (shared dependency)

This service uses the shared gRPC definitions from the separate `protos` repository.
Check it out as a sibling directory so it is available at `../protos`:

```
parent/
├── protos/      # shared protos repo (demo.proto, grpc/health)
└── <this repo>/ # this service
```

Pre-generated gRPC stubs are already committed here, so the `protos` repo is only
needed when regenerating them via `./genproto.sh`.
