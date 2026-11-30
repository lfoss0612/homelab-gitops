# ClickUp MCP server (@nazruden/clickup-server, MIT, free - not the
# taazkareem package, which went proprietary/paid behind a license key)
# bridged to streamable HTTP via supergateway.
# Requires env at runtime: CLICKUP_PERSONAL_TOKEN
#
# supergateway's default "stateless" stdio<->streamableHttp mode spawns a
# brand-new stdio child for every request and never reaps it, so the pod
# OOMKills against its 512Mi limit (supercorp-ai/supergateway#108, fixed
# by #187 in the 4.x line only). Pinned to 4 with --stateful: one child per
# session instead of per request. sessionTimeout is 5min (as opnsense), not
# upstream's 30min, so idle sessions' children are reaped quickly.
FROM node:22-alpine

RUN npm install --global supergateway@4 @nazruden/clickup-server@1.1.5 \
    && npm cache clean --force

RUN addgroup -S mcp && adduser -S -u 10001 -G mcp mcp
USER mcp
WORKDIR /home/mcp

EXPOSE 8080
CMD ["supergateway", \
     "--stdio", "clickup-server", \
     "--outputTransport", "streamableHttp", \
     "--stateful", \
     "--sessionTimeout", "300000", \
     "--port", "8080", \
     "--healthEndpoint", "/healthz"]
