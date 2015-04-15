Test:

```http
GET /1.x/authorization/providers?platform=android&territory=gb HTTP/1.1
Host: api.moo.com
```

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.foo.authproviders+json

{
  "type": "authproviders",
  "items": [
    {
      "type": "authprovider",
      "id": "google"
    },
    {
      "type": "authprovider",
      "id": "facebook"
    },
    {
      "type": "authprovider",
      "id": "live"
    }
  ]
}
```
