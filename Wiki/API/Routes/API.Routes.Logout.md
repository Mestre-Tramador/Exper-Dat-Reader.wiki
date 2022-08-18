# Logout `POST`

`/logout`

Logout from the system and revoke the current token.

## Headers

| Name              | Value               | Description                                      |
|-------------------|---------------------|--------------------------------------------------|
| **Authorization** | `Bearer YOUR_TOKEN` | The JSON Web Token (JWT) you got on the [login]. |

## Response

### 302

A redirection to the home page.

[login]: https://github.com/Mestre-Tramador/Exper-Dat-Reader/wiki/API.Routes.Login
