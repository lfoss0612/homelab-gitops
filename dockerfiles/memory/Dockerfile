# Reference knowledge-graph memory server (mcp/memory, stdio), bridged to
# streamable HTTP via supergateway. Base image already has node+npm, so
# supergateway installs straight on top - no cross-base node copy needed.
#
# supergateway's default "stateless" stdio<->streamableHttp mode spawns a
# brand-new stdio child for every request and never reaps it, so the pod
# OOMKills against its 512Mi limit (supercorp-ai/supergateway#108, fixed
# by #187 in the 4.x line only). Pinned to 4 with --stateful: one child per
# session instead of per request. sessionTimeout is 5min (as opnsense), not
# upstream's 30min, so idle sessions' children are reaped quickly.
FROM mcp/memory:latest

RUN npm install -g supergateway@4 && npm cache clean --force

# Chart forces runAsUser/runAsGroup 10001 regardless of this image's own
# user, so files just need to be owned by that uid, not any named user.
RUN chown -R 10001:10001 /app

EXPOSE 8080
# Upstream's own ENTRYPOINT (node dist/index.js) must be cleared, or this
# CMD becomes its arguments instead of replacing it - confirmed live: the
# pod ran the memory server directly on stdio with no supergateway at all.
ENTRYPOINT []
CMD ["supergateway", \
     "--stdio", "node dist/index.js", \
     "--outputTransport", "streamableHttp", \
     "--stateful", \
     "--sessionTimeout", "300000", \
     "--port", "8080", \
     "--healthEndpoint", "/healthz"]
