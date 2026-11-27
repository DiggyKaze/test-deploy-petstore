# fly-petstore

Swagger Petstore deployed to Fly.io: https://diggykaze-petstore.fly.dev

## Files

- `Dockerfile` uses the official `swaggerapi/petstore3` image, pinned by sha256
- `fly.toml` holds the Fly settings: one 512 MB machine in Stockholm (arn) with auto-stop

## Deploy by hand

    fly deploy --ha=false
