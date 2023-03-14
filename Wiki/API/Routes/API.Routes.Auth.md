# Verify Authentication `GET`

`/auth`

Verify User authentication by the given token.

## URL Params

| Param      | Value    | Description                                   |
|------------|----------|-----------------------------------------------|
| **token**  | `string` | The JWT token generated on login.             |

## Response

### 204

If the token is valid and authenticated, no content is given, only the default
response headers.

### 401

```json
{
  "error": "Unauthorized"
}
```

If the token was revoked or expired, then this error occurs.
