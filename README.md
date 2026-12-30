# bloodbank 🩸

A tiny TUI database browser written in [Blood](https://github.com/anomalyco/blood).

**DBeaver's download is 137 MB. Bloodbank is 5.9 MB. Both browse your databases.**

No Electron. No JVM. Not even shelling out to `sqlite3` — the SQLite engine is
`bsqlite`, written in pure Blood, linked into one native binary.

## Install

Needs the Blood toolchain (Linux x86-64, glibc 2.27+, Clang 16+):

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

git clone https://github.com/0xAlok/bloodbank && cd bloodbank   # build inside the repo!
blood build --release --opt=z --lto=thin -o bloodbank   # 5.9 MB with Postgres included
install -Dm755 bloodbank ~/.local/bin/bloodbank
```

> **Installer trouble?** If `install.sh` dies with
> `blood-install: failed to unpack archive`, don't re-run it — install the
> release archive manually (verified on this machine, 2026-12-30):
>
> ```sh
> mkdir -p ~/.blood/toolchains/v0.0.28 ~/.blood/bin /tmp/blood-dl
> cd /tmp/blood-dl
> gh release download v0.0.28 -R anomalyco/blood \
>   -p blood-0.0.28-linux-x86_64.tar.gz -p SHA256SUMS.txt --clobber
> sha256sum -c SHA256SUMS.txt --ignore-missing   # or check the one line for your archive
> tar xzf blood-0.0.28-linux-x86_64.tar.gz -C ~/.blood/toolchains/v0.0.28
> ln -sfn toolchains/v0.0.28 ~/.blood/default
> ln -sfn ../default/blood ~/.blood/bin/blood
> blood --version   # blood 0.0.28
> ```
>
> (`sha256sum -c` on the whole file will complain about the other platforms'
> missing files; check just the linux-x86_64 line.)

## Use

```sh
bloodbank                       # in-memory demo database (users + orders)
bloodbank myapp.db              # any SQLite file, read/write
bloodbank postgres://alice:s3cret@db.example.com:5544/shop?sslmode=disable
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
- ✅ PostgreSQL via `sql.pg` (DSN argument; `?sslmode=` passed through)
- ✅ Table browser, SQL query box, CSV export
- ⏳ Cell editing, column sorting in the grid UI

> Postgres note: the PG layer is provided with Blood's pure-Blood
> `crypto.Unaudited` / `tls.Unaudited` providers, so treat TLS to remote
> servers as best-effort until the AWS-LC providers are wired in. Plaintext
> local/LAN connections (`?sslmode=disable`) don't touch the TLS path.

## Development

```sh
blood check && blood test && blood lint   # TUI is tested headless via tui.TestApp
blood build --release --opt=z --lto=thin -o bloodbank
```

Blood is early pre-alpha (0.0.28): no backward compatibility before 1.0.
One layout quirk worth knowing: nested `.Fill` heights don't propagate in
`pkg/tui` 0.1.0, so `draw` computes the body height from `View.height()`.

MIT licensed.
