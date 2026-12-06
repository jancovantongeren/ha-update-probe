FROM alpine:3.22
COPY config.yaml /probe/config.yaml
CMD ["sh", "-c", "set -eu; trap 'echo UPDATE_PROBE_STOPPED; exit 0' TERM INT; grep '^version:' /probe/config.yaml; echo UPDATE_PROBE_READY; while :; do sleep 1 & wait $! || :; done"]
