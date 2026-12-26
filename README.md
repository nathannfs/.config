# .config

My [fish](https://fishshell.com) shell setup on macOS, plus three small commands that keep [Claude Code](https://claude.com/claude-code) sessions open in several projects, so I can continue them from my phone.

It is a personal setup with my own folder names in it. Take the parts you like instead of installing the whole thing.

## The three commands

| Command | What it does |
| --- | --- |
| `cc-up` | Starts one Remote Control server per project, all in a single tmux session, and resumes the last conversation of each |
| `cc-links` | Prints the link of each project, to open on another device |
| `cc-down` | Shuts everything down |

```mermaid
flowchart LR
    A[cc-up] --> M{25% of memory<br/>free?}
    M -- no --> S["Stops and says so<br/>(-f goes ahead)"]
    M -- yes --> T["tmux session 'cc'<br/>one window per project"]
    T --> K["Mac stays awake<br/>while it runs"]
    T --> L["cc-links<br/>shows the addresses"]
    T --> D["cc-down<br/>closes in order"]
```

- **`cc-up -n`** does not resume the last conversations, which saves memory.
- **It checks the memory first.** Several sessions at once can bring a small laptop to a halt.
- **`cc-down` waits for each server to exit.** Killing them at once leaves them registered for about two minutes, and the next `cc-up` fails.

## The shell

[`fish/config.fish`](fish/config.fish) sets up:

- [Starship](https://starship.rs) for the prompt
- [zoxide](https://github.com/ajeetdsouza/zoxide) in place of `cd`, and [eza](https://github.com/eza-community/eza) in place of `ls`
- [fzf](https://github.com/junegunn/fzf) with file previews from [bat](https://github.com/sharkdp/bat)

## Try it

```sh
brew install fish starship zoxide eza fzf bat tmux
git clone https://github.com/nathannfs/.config.git nathannfs-config
cp nathannfs-config/fish/functions/cc-*.fish ~/.config/fish/functions/
```

Then change `base` and `projetos` at the top of [`cc-up.fish`](fish/functions/cc-up.fish) to your own folders. The commands print their messages in Portuguese.

Keys and tokens live in a file that Git ignores (`fish/conf.d/secrets.fish`), and fish loads it on its own.

## License

[MIT](LICENSE).
