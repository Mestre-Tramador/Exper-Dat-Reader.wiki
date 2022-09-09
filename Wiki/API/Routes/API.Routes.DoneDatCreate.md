# Create Done Dat `POST`

`/dump`

Get all undumped `.dat` files and summarize their data in a `.done.dat` file.

## Response

## 201

```json
{
  "name": "9.done.dat",
  "data": {
    "customers_quantity": 41,
    "sellers_quantity": 20,
    "most_expensive_sale_id": 638,
    "worst_seller": "Jaqueline Garcia"
  }
}
```

The `data` is the same of the [Read] route, which requires the ID (number) on the
`name` returned.

## 202

```json
{
  "message": "No newer Dat files"
}
```

If there is no unread `.dat` files on the database, then this message is returned
as no dump is made.

[Read]: https://github.com/Mestre-Tramador/Exper-Dat-Reader/wiki/API.Routes.DoneDatRead
