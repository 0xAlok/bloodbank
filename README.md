# bloodbank 🩸

A tiny TUI database browser written in [Blood](https://github.com/anomalyco/blood).

**DBeaver's download is 137 MB. Bloodbank is 5.2 MB. Both browse your databases.**

No Electron. No JVM. Not even shelling out to `sqlite3` — the SQLite engine is
`bsqlite`, written in pure Blood, linked into one native binary.

## Install

Needs the Blood toolchain (Linux x86-64, glibc 2.27+, Clang 16+):

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood build --release --opt=z --lto=thin -o bloodbank   # 5.2 MB (7.2 MB without size opts)
install -Dm755 bloodbank ~/.local/bin/bloodbank
```

## Use

```sh
bloodbank                       # in-memory demo database (users + orders)
bloodbank myapp.db              # any SQLite file, read/write
```

| Keys | Action |
| --- | --- |
| `Tab` / `/` | switch between table list and SQL query box |
| `j` / `k` / ↑ / ↓ | move through tables (loads data) |
| `Enter` (in query box) | run SQL — `SELECT` shows a grid, anything else executes and refreshes |
| `e` | export the current grid to `<table>.csv` |
| `r` | refresh the table list |
| `Esc` | leave the query box |
| `q` | quit (table mode) |

Grids are capped at 1000 rows (`LIMIT 1000`); the status line says so.

## Status / roadmap

- ✅ SQLite files + in-memory demo, pure-Blood `bsqlite`
- ✅ Table browser, SQL query box, CSV export
- ⏳ PostgreSQL via the `sql.pg` layer (same `sql.Db` interface — the TUI doesn't care)
- ⏳ Cell editing, column sorting, attached databases

## Development

```sh
blood check && blood test && blood lint   # TUI is tested headless via tui.TestApp
blood build --release --opt=z --lto=thin -o bloodbank
```

Blood is early pre-alpha (0.0.28): no backward compatibility before 1.0.
One layout quirk worth knowing: nested `.Fill` heights don't propagate in
`pkg/tui` 0.1.0, so `draw` computes the body height from `View.height()`.

MIT licensed.
