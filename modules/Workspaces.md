# Workspaces

Shows all current Sway workspaces. Clicking a workspace changes focus to it.

![Screenshot]()

## Configuration

> Type: `workspaces`

| Name       | Type                  | Default | Description                                                                                                          |
|------------|-----------------------|---------|----------------------------------------------------------------------------------------------------------------------|
| `name_map` | `Map<string, string>` | `{}`    | A map of actual workspace names to their display labels. Workspaces use their actual name if not present in the map. |

<details>
<summary>JSON</summary>

```json
{
  "right": [
    {
      "type": "workspaces",
      "name_map": {
        "1": "",
        "2": "",
        "3": ""
      }
    }
  ]
}
```

</details>

<details>
<summary>TOML</summary>

```toml
[[right]]
type = "workspaces"

[[right.name_map]]
1 = ""
2 = ""
3 = ""
```

</details>

<details>
<summary>YAML</summary>

```yaml
right:
  - type: "workspaces"
    name_map:
      1: ""
      2: ""
      3: ""
```

</details>

<details>
<summary>Corn</summary>

```
{
  right = [
    {
      type = "script"
      path = "/home/jake/.local/bin/phone-battery"
      interval = 5000
    }
  ]
}
```

</details>

## Styling

| Selector                    | Description                          |
|-----------------------------|--------------------------------------|
| `#workspaces`               | Workspaces widget box                |
| `#workspaces .item`         | Workspace button                     |
| `#workspaces .item.focused` | Workspace button (workspace focused) |