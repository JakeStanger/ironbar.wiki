# Configuration guide

By default, you get a single bar at the bottom of all your screens.
To change that, you'll unsurprisingly need a config file.

## 1. Create config file

The config file lives inside the `ironbar` directory in your XDG_CONFIG_DIR, which is usually `~/.config/ironbar`.

Ironbar supports a range of configuration formats, so you can pick your favourite:

- `config.json`
- `config.toml`
- `config.yaml`
- `config.corn` (Experimental, includes variable support for re-using blocks.
  See [here](https://github.com/jakestanger/corn) for info)

You can also override the default config path using the `IRONBAR_CONFIG` environment variable.

## 2. Pick your use-case

Ironbar gives you a few ways to configure the bar to suit your needs.
This allows you to keep your config simple and relatively flat if your use-case is simple,
and make it more complex if required.

### a) I want the same bar across all monitors

Place the bar config inside the top-level object. This is automatically applied to each of your monitors.

<details>
<summary>JSON</summary>

```json
{
  "position": "bottom",
  "height": 42,
  "left": [],
  "center": [],
  "right": []
}
```

</details>

<details>
<summary>TOML</summary>

```toml
position = "bottom"
height = 42
left = []
center = []
right = []
```

</details>

<details>
<summary>YAML</summary>

```yaml
position: "bottom"
height: 42
left: [ ]
center: [ ]
right: [ ]
```

</details>

<details>
<summary>Corn</summary>

```
{
  position = "bottom"
  height = 42
  left = []
  center = []
  right = []
}
```

</details>

### b) I want my config to differ across one or more monitors

Create a map/object called `monitors` inside the top-level object.
Each of the map's keys should be an output name,
and each value should be an object containing the bar config.

To find your output names, run `swaymsg -t get_outputs | grep name`.

<details>
<summary>JSON</summary>

```json
{
  "monitors": {
    "DP-1": {
      "left": []
    },
    "DP-2": {
      "position": "bottom",
      "height": 30,
      "left": []
    }
  }
}
```

</details>

<details>
<summary>TOML</summary>

```toml
[monitors]

[monitors.DP-1]
left = []

[monitors.DP-2]
position = "bottom"
height = 30
left = []
```

</details>

<details>
<summary>YAML</summary>

```yaml
monitors:
  DP-1:
    left: [ ]
  DP-2:
    position: "bottom"
    height: 30
    left: [ ]
```

</details>

<details>
<summary>Corn</summary>

> ⚠️ Corn does not yet support hyphens in keys. You might not be able to use this feature.

```
{
  monitors.DP-1.left = []
  monitors.DP-2 = {
    position = "bottom"
    height = 30
    left = []
  }
}
```

</details>

### c) I want one or more monitors to have multiple bars

Create a map/object called `monitors` inside the top-level object.
Each of the map's keys should be an output name.
If you want the screen to have multiple bars, use an array of bar config objects.
If you want the screen to have a single bar, use an object.

To find your output names, run `swaymsg -t get_outputs | grep name`.

<details>
<summary>JSON</summary>

```json
{
  "monitors": {
    "DP-1": [
      {
        "left": []
      },
      {
        "position": "top",
        "left": []
      }
    ],
    "DP-2": {
      "position": "bottom",
      "height": 30,
      "left": []
    }
  }
}
```

</details>

<details>
<summary>TOML</summary>

```toml
[monitors]

[[monitors.DP-1]]
left = []

[[monitors.DP-2]]
position = "top"
left = []

[monitors.DP-2]
position = "bottom"
height = 30
left = []
```

</details>

<details>
<summary>YAML</summary>

```yaml
monitors:
  DP-1:
    - left: [ ]
    - position: "top"
      left: [ ]
  DP-2:
    position: "bottom"
    height: 30
    left: [ ]
```

</details>

<details>
<summary>Corn</summary>

> ⚠️ Corn does not yet support hyphens in keys. You might not be able to use this feature.

```
{
  monitors.DP-1 = [
    { "left" = [] }
    { position = "top" left = [] }
  ]
  monitors.DP-2 = {
    position = "bottom"
    height = 30
    left = []
  }
}
```

</details>

## 3. Write your bar config(s)

Once you have the basic config structure set up, it's time to actually configure your bar(s).

The following table describes each of the top-level bar config options. 
For details on available modules and each of their config options, check the sidebar.

| Name       | Type                              | Default   | Description                                                                 |
|------------|-----------------------------------|-----------|-----------------------------------------------------------------------------|
| `position` | `top` or `bottom`                 | `bottom`  | The bar's position on screen.                                               |
| `height`   | `integer`                         | `42`      | The bar's height in pixels.                                                 |
| `left`     | `Module[]`                        | `[]`      | Array of left modules.                                                      |
| `center`   | `Module[]`                        | `[]`      | Array of center modules.                                                    |
| `right`    | `Module[]`                        | `[]`      | Array of right modules.                                                     |

Check [here](config) for an example config file for a fully configured bar in each format.