FROM alpine:3.22
COPY config.yaml /probe/config.yaml
CMD ["sh", "-c", "set -eu; grep '^version:' /probe/config.yaml; echo 'UPDATE_PROBE_READY'; exec sleep infinity"]
