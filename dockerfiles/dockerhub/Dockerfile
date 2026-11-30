# Docker's official Docker Hub MCP server (mcp/dockerhub, stdio,
# node:alpine based), bridged to streamable HTTP via supergateway. The
# upstream image already switches to a non-root "appuser" - switch back to
# root to install supergateway, then fix ownership for this chart's forced
# runAsUser 10001 (not appuser's own uid).
#
# supergateway's default "stateless" stdio<->streamableHttp mode spawns a
# brand-new stdio child for every request and never reaps it, so the pod
# OOMKills against its 512Mi limit (supercorp-ai/supergateway#108, fixed
# by #187 in the 4.x line only). Pinned to 4 with --stateful: one child per
# session instead of per request. sessionTimeout is 5min (as opnsense), not
# upstream's 30min, so idle sessions' children are reaped quickly.
FROM mcp/dockerhub:latest

USER root
RUN npm install -g supergateway@4 && npm cache clean --force
RUN chown -R 10001:10001 /app

EXPOSE 8080
# Upstream's own ENTRYPOINT (node dist/index.js) must be cleared, or this
# CMD becomes its arguments instead of replacing it.
ENTRYPOINT []
CMD ["supergateway", \
     "--stdio", "node dist/index.js", \
     "--outputTransport", "streamableHttp", \
     "--stateful", \
     "--sessionTimeout", "300000", \
     "--port", "8080", \
     "--healthEndpoint", "/healthz"]
