# Tray

Displays a fully interactive icon tray using the KDE `libappindicator` protocol. 

![Screenshot]()

## Configuration

> Type: `tray`

***This module provides no configuration options.***

<details>
<summary>JSON</summary>

```json
{
  "right": [
    {
      "type": "tray"
    }
  ]
}
```

</details>

<details>
<summary>TOML</summary>

```toml
[[right]]
type = "tray"
```

</details>

<details>
<summary>YAML</summary>

```yaml
right:
  - type: "tray"
```

</details>

<details>
<summary>Corn</summary>

```
{
  right = [
    { type = "tray" }
  ]
}
```

</details>

## Styling

| Selector     | Description      |
|--------------|------------------|
| `#tray`      | Tray widget box  |
| `#tray .item` | Tray icon button |
