# PayPal MCP server (@paypal/mcp) bridged to streamable HTTP via supergateway.
# Read-only tool subset: no create/send/pay/refund/cancel/update tools are exposed
# through LiteLLM. Widen --tools deliberately (accepted IDs: see @paypal/mcp
# dist/index.js ACCEPTED_TOOLS).
# Requires env at runtime: PAYPAL_ACCESS_TOKEN, PAYPAL_ENVIRONMENT (SANDBOX|PRODUCTION)
#
# supergateway's default "stateless" stdio<->streamableHttp mode spawns a
# brand-new stdio child for every request and never reaps it, so the pod
# OOMKills against its 512Mi limit (supercorp-ai/supergateway#108, fixed
# by #187 in the 4.x line only). Pinned to 4 with --stateful: one child per
# session instead of per request. sessionTimeout is 5min (as opnsense), not
# upstream's 30min, so idle sessions' children are reaped quickly.
FROM node:22-alpine

RUN npm install --global supergateway@4 @paypal/mcp@1.8.1 \
    && npm cache clean --force

RUN addgroup -S mcp && adduser -S -u 10001 -G mcp mcp
USER mcp
WORKDIR /home/mcp

EXPOSE 8080
CMD ["supergateway", \
     "--stdio", "mcp --tools=invoices.list,invoices.get,orders.get,disputes.list,disputes.get,shipment.get,products.list,products.show,subscriptionPlans.list,subscriptionPlans.show,subscriptions.show,transactions.list,payments.getRefunds", \
     "--outputTransport", "streamableHttp", \
     "--stateful", \
     "--sessionTimeout", "300000", \
     "--port", "8080", \
     "--healthEndpoint", "/healthz"]
