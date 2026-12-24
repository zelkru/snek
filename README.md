# snek

Terminal snake game in Go, built with [termbox-go](https://github.com/nsf/termbox-go).

## Run

Needs Go 1.27 or newer.

```bash
go run .
go build      # produces the snek binary
```

## Controls

| Key | Action |
|---|---|
| `w` `a` `s` `d` / arrow keys | move |
| `m` | toggle wrapping through the walls (off by default) |
| `o` | toggle obstacles (off by default) |
| `r` | restart after game over |
| `q` / `Esc` | quit |

The board is 40x20. Speed increases with every piece of food.

## High score

Saved to `snakr/highscore.json` in the user config directory (`%AppData%` on Windows,
`~/.config` on Linux, `~/Library/Application Support` on macOS). The folder keeps the game's
former name so existing scores still load.

## License

[MIT](LICENSE)
