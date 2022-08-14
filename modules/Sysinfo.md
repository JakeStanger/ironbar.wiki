# Sysinfo

Displays one or more labels containing system information. 

Separating information across several labels allows for styling each one independently.

![Screenshot showing sysinfo widget with cpu and memory percentages, both using custom icons.](https://user-images.githubusercontent.com/5057870/184540105-d3a89f32-46a5-4968-916f-a7968de86bc5.png)

## Configuration

> Type: `sys-info`

| Name       | Type       | Default | Description                                                                   |
|------------|------------|---------|-------------------------------------------------------------------------------|
| `format`   | `string[]` | `null`  | Array of strings including formatting tokens. For available tokens see below. |

<details>
<summary>JSON</summary>

```json
{
  "right": [
    {
      "type": "sys-info",
      "format": ["{cpu-percent}% ", "{memory-percent}% "]
    }
  ]
}
```

</details>

<details>
<summary>TOML</summary>

```toml
[[right]]
type = "sys-info"
format = ["{cpu-percent}% ", "{memory-percent}% "]
```

</details>

<details>
<summary>YAML</summary>

```yaml
right:
  - type: "sys-info"
    format: ["{cpu-percent}% ", "{memory-percent}% "]
```

</details>

<details>
<summary>Corn</summary>

```
{
  right = [
    {
      type = "sys-info"
      format = ["{cpu-percent}% " "{memory-percent}% "]
    }
  ]
}
```

</details>

### Formatting Tokens

The following tokens can be used in the `format` configuration option:

| Token              | Description                      |
|--------------------|----------------------------------|
| `{cpu-percent}`    | Total CPU utilisation percentage |
| `{memory-percent}` | Memory utilisation percentage    |

## Styling

| Selector         | Description                  |
|------------------|------------------------------|
| `#sysinfo`       | Sysinfo widget box           |
| `#sysinfo #item` | Individual information label |