# Bootstrap (Local Setup)

## Build and Run with Local Binaries

```bash
# Build stacks-core
cd /home/simone-stacks/Desktop/GitHub/stacks-core
cargo build --features monitoring_prom,slog_json --bin stacks-node --bin stacks-signer

# Copy binaries to hacknet
cd /home/simone-stacks/Documents/GitHub/hacknet
make copy-local-binaries STACKS_CORE_PATH=/home/simone-stacks/Desktop/GitHub/stacks-core

# Build and start hacknet
make down-force || true
USE_LOCAL_BINARIES=true make build-no-cache
USE_LOCAL_BINARIES=true make genesis

# Wait and verify
sleep 45
curl -s http://localhost:20443/v2/info | jq -r '.server_version'
```

## Run Schemathesis
Schemathesis is an open source API testing tool that generates tests from OpenAPI and GraphQL schemas.

```bash
# One-time setup
python -m venv ~/venvs/schemathesis
source ~/venvs/schemathesis/bin/activate
pip install uv
uv pip install schemathesis

# Run from the specs directory (important for resolving $ref)
cd /home/simone-stacks/Desktop/GitHub/stacks-core/docs/rpc
uvx schemathesis run openapi.yaml --url http://127.0.0.1:20443/
```

Or run with a specific seed for reproducibility:

```bash
uvx schemathesis run /home/simone-stacks/Desktop/GitHub/stacks-core/docs/rpc/openapi.yaml \
  --url http://127.0.0.1:20443/ \
  --seed 7541026758596192631813321665027092353
```

## Shutdown

```bash
make down
```

## Useful Commands

```bash
# Check node version
curl -s http://localhost:20443/v2/info | jq -r '.server_version'

# View miner logs
docker logs stacks-miner-1 -f

# Check all containers
docker ps

# Test 405 response
curl -X TRACE http://localhost:20443/v2/info -i | head
```
