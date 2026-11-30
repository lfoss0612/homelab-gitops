# Official MCP fetch server (mcp-server-fetch, modelcontextprotocol/servers;
# stdio only) bridged to streamable HTTP via supergateway. By default it
# refuses private, loopback and link-local addresses (incl. cloud metadata),
# which keeps it from being used to reach in-cluster or LAN services. Do NOT
# add --allow-private-ips.
#
# supergateway's default "stateless" stdio<->streamableHttp mode spawns a
# brand-new stdio child for every request and never reaps it, so the pod
# OOMKills against its 512Mi limit (supercorp-ai/supergateway#108, fixed
# by #187 in the 4.x line only). Pinned to 4 with --stateful: one child per
# session instead of per request. sessionTimeout is 5min (as opnsense), not
# upstream's 30min, so idle sessions' children are reaped quickly.
FROM node:22-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends python3 python3-venv \
    && rm -rf /var/lib/apt/lists/* \
    && python3 -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir mcp-server-fetch==2026.11.11 \
    && npm install --global supergateway@4 \
    && npm cache clean --force

ENV PATH=/opt/venv/bin:$PATH

RUN useradd --system --uid 10001 --create-home mcp
USER mcp
WORKDIR /home/mcp

EXPOSE 8080
CMD ["supergateway", \
     "--stdio", "mcp-server-fetch", \
     "--outputTransport", "streamableHttp", \
     "--stateful", \
     "--sessionTimeout", "300000", \
     "--port", "8080", \
     "--healthEndpoint", "/healthz"]
