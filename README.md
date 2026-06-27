# dotfiles

Moje konfiguracje dla Ubuntu (sway + foot + tmux + Neovim + Starship), zarządzane przez [GNU Stow](https://www.gnu.org/software/stow/).

## Zawartość

| Pakiet | Co zawiera | Ląduje w |
|--------|-----------|----------|
| `tmux` | `.tmux.conf` (Ctrl-a, hjkl, truecolor, status bar) | `~/.tmux.conf` |
| `foot` | `foot.ini` + motyw `base24-gruvbox-dark.ini` (self-contained) | `~/.config/foot/` |
| `starship` | `starship.toml` (branch, liczniki gita, glify Nerd Font) | `~/.config/starship.toml` |
| `nvim` | konfiguracja Neovim (LazyVim) | `~/.config/nvim/` |
| `bash` | `.bashrc` (init Starship) | `~/.bashrc` |

## Instalacja na nowej maszynie

```bash
sudo apt install stow
git clone <repo-url> ~/code/dotfiles
cd ~/code/dotfiles
stow -t ~ tmux foot starship nvim bash
```

> Ważne: zawsze używaj `-t ~` (target = katalog domowy), bo repo leży w `~/code/dotfiles`,
> a domyślny target Stow to katalog nadrzędny repo (`~/code`).

### Konflikt `.bashrc` (i innych istniejących plików)

Świeże Ubuntu ma już własny `~/.bashrc`, więc Stow odmówi nadpisania go
(`stow: WARNING! ... existing target is not owned by stow`). Dwie opcje:

**Opcja A — wciągnij istniejący plik do repo (bezpieczne):**
```bash
stow --adopt -t ~ bash     # przenosi obecny ~/.bashrc DO repo i tworzy symlink
git diff                   # zobacz, czy domyślny Ubuntu nadpisał Twoją wersję
git checkout bash/.bashrc  # jeśli tak — przywróć swoją wersję z repo
```

**Opcja B — usuń domyślny i podlinkuj swój:**
```bash
rm ~/.bashrc
stow -t ~ bash
```

To samo dotyczy innych już istniejących configów (np. `~/.config/nvim`
z wcześniejszej instalacji) — najpierw je usuń/zrób backup, potem `stow`.

## Wymagania

- `stow`, `foot`, `tmux`, `starship`, `neovim`
- czcionka **0xProto Nerd Font** (lub inny Nerd Font) w terminalu — dla ikon w prompcie

## Usunięcie symlinków

```bash
cd ~/code/dotfiles
stow -D -t ~ tmux foot starship nvim bash
```
