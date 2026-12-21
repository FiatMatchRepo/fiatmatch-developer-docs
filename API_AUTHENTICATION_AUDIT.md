# Merchant API authentication

Authenticate merchant API requests with your FiatMatch secret key in the `x-api-key` header.

```http
x-api-key: YOUR_FIATMATCH_SECRET_KEY
```

## API environments

| Environment | Base URL |
|---|---|
| Sandbox | `https://business-sandbox-api.fiatmatch.com` |
| Live | `https://business-api.fiatmatch.com` |

Use the secret key issued for the environment you are calling. Keep it in server-side configuration and do not expose it in browser code or public repositories.

## Example request

```bash
curl "$FIATMATCH_BASE_URL/api/v1/wallets" \
  -H "x-api-key: $FIATMATCH_SECRET_KEY" \
  -H "Accept: application/json"
```

Set `FIATMATCH_BASE_URL` to one of the environment URLs above and store the secret key in a protected environment variable.

A missing or invalid secret key returns an authentication error. Other access restrictions may return a permission error; see the response body for the endpoint-specific message.

See [API endpoint inventory](API_ENDPOINT_INVENTORY.md) for the merchant routes covered by these docs.
