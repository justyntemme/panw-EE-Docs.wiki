# Defender

## Host Defender

- Scans host / Great for non-container workloads ie databases

## Container Defender

- No podman support

### Kubernetes

- Deploys via a daemon set deploys a cluster container defender to scan nodes / pods

## Serverless defender

### AWS Lambda

- Implemented within the code of the function → Manual deployment / More involved
- AutoDefend for serverless
    - Serverless autodefend searches aws env for lambda functions. Does deployment of defender into functions

## App Embedded Defender

Implemented via dockerfile OR Fargate deployment type

- AWS fargate
- Google cloud run
- Azure container instances

### Fargate

Requires fargate task / provided to API from JSON → PC will generate a new task based on your task that will include TL defender image

- Twistcli
- CLI
- automation

## Registry scanning

- Use purpose built cluster dedicated to scanning registries while disabling for most other defender installs
