# Launcher

Windows-style taskbar that displays running windows, grouped by program.
Hovering over a program with multiple windows open shows a popup with each window.
Clicking an icon/popup item focuses or launches the program.
Optionally displays a launchable set of favourites.

![Screenshot]()

## Configuration

> Type: `launcher`

|              | Type       | Default | Description                                                                                         |
|--------------|------------|---------|-----------------------------------------------------------------------------------------------------|
| `favorites`  | `string[]` | `[]`    | List of app IDs (or classes) to always show at the start of the launcher                            |
| `show_names` | `boolean`  | `false` | Whether to show app names on the button label. Names will still show on tooltips when set to false. |
| `show_icons` | `boolean`  | `true`  | Whether to show app icons on the button.                                                            |
| `icon_theme` | `string`   | `null`  | GTK icon theme to use.                                                                              |

<details>
<summary>JSON</summary>

```json
{
  "left": [
    {
      "type": "launcher",
      "favourites": [
        "firefox",
        "discord"
      ],
      "show_names": false,
      "show_icons": true,
      "icon_theme": "Paper"
    }
  ]
}


```

</details>

<details>
<summary>TOML</summary>

```toml
[[left]]
type = "launcher"
favorites = ["firefox", "discord"]
show_names = false
show_icons = true
icon_theme = "Paper"
```

</details>

<details>
<summary>YAML</summary>

```yaml
left:
  - type: "launcher"
    favorites:
      - firefox
      - discord
    show_names: false
    show_icons: true
    icon_theme: "Paper"
```

</details>

<details>
<summary>Corn</summary>

```
{
  left = [
    {
      type = "launcher"
      favorites = ["firefox" "discord"]
      show_names = false
      show_icons = true
      icon_theme = "Paper"

    }
  ]
}
```

</details>

## Styling

| Selector                  | Description              |
|---------------------------|--------------------------|
| `#launcher`               | Launcher widget box      |
| `#launcher .item`         | App button               |
| `#launcher .item.open`    | App button (open app)    |
| `#launcher .item.focused` | App button (focused app) |
| `#launcher .item.urgent`  | App button (urgent app)  |