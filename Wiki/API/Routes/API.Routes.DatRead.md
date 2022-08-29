# Read Dat `GET`

`/dat/:id`

Read a stored `.dat` file content.

## URL Path

| Path    | Value    | Description                                   |
|---------|----------|-----------------------------------------------|
| **:id** | `number` | The numeric ID of the `.dat` file being read. |

## Response

### 200

```json
{
  "sellers": [
    {
      "cpf": "525.446.820-35",
      "name": "Bianca Baum",
      "wage": 3200.0
    }
  ],
  "customers": [
    {
      "cnpj": "37.174.119/0001-90",
      "name": "Gilberto Tavares",
      "branch": "Agronomia"
    }
  ],
  "sales": [
    {
      "id": 831,
      "items": [
        {
          "id": 99432,
          "quantity": 12,
          "price": 5.90
        }
      ],
      "seller": "Bianca Baum"
    }
  ]
}
```

Following the model of a [Dat] file, it describes the lists of sellers, customer
and sales on the stored file.

### 404

```json
{
  "error": "File not found"
}
```

If there is no file with the given ID, then this error is returned.

[Dat]: https://github.com/Mestre-Tramador/Exper-Dat-Reader/wiki/Files.Dat
