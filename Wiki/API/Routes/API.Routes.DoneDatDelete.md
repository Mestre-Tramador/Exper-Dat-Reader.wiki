# Delete Done Dat `DELETE`

`/dump/:id`

Delete a stored `.done.dat` file.

## URL Path

| Path    | Value    | Description                                       |
|---------|----------|---------------------------------------------------|
| **:id** | `number` | The numeric ID of the `.done.dat` file to delete. |

## Response

### 200

```json
{
  "deleted": "30.done.dat"
}
```

Everything went well and the file is deleted.

### 404

```json
{
  "error": "File not found"
}
```

If there is no file with the given ID, then this error is returned.
