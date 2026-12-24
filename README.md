# fopedaz

fopedaz is a small command-line program. Think of it as the friend who walks through the house after a move and tells you which doors no longer open onto a room. You give it a folder, it wanders through everything inside, and it comes back with a short list of the things that lead nowhere. It won't rearrange your stuff. It only looks and tells.

You'd be surprised how often this comes up. Somebody tidies a server, somebody else restores a backup to a new spot, and a week later an app grumbles that it can't find a thing that was definitely there before. Tracing that by hand is no fun at all, especially when the folders are deep and the names all look alike. Let's save you the trip. Below you'll see how to set it up, try it, tune it a little and hook it into your scripts, so the next broken shortcut gets caught long before anyone trips over it.

## What you're getting

fopedaz is a symlink checker written in Rust. It finds dangling and circular links, and its handiest feature is a tidy exit code that your scripts can act on.

## Getting it

Copy the single file `fopedaz` into a folder on your path and switch on its execute permission. Or build from source and use the binary you get.

## Give it a spin

```bash
fopedaz ~/dotfiles
```

Want machine-friendly lines to feed into another command?

```bash
fopedaz ~/dotfiles --plain | xargs -n1 ls -l
```

## Little adjustments

Save favourites in `.fopedazrc`.

| Switch | What changes |
|---|---|
| `--plain` | prints bare paths, one per line |
| `--ignore` | skips paths that match a pattern |
| `--batch-size` | links handled per round, 250 items at the most |
| `--timeout` | seconds before stopping, 120 to begin with |
| `--port` | the local port, 46319 to begin with |

## Exit codes

- **0**, ok, every shortcut lands somewhere
- **1**, problems found
- **5**, bad input, like a folder name with a typo

## A peek

```
~/dotfiles/.vimrc     => old-setup/vimrc     nowhere
~/dotfiles/bin/sync   => ../tools/sync.sh    nowhere
~/dotfiles/theme      => theme               points at itself
3 to fix
```

Two of these are leftovers from a renamed folder. Recreate the links with the new path and run it again.

## Good to know

It can't read minds. A shortcut that reaches a real but outdated copy counts as fine, so glance at targets when versions matter.

It also won't fix anything. That's on purpose, since guessing a new destination could quietly aim your app at the wrong data. Folders you aren't allowed to open may produce odd results, and an unplugged drive will make everything on it look lost. Plug it in before you panic.

Try it on your own home folder first. It's a gentle way to learn what the output means, and you'll probably discover a relic or two from a tool you removed ages ago. Once you trust it, add the line to your deploy script and let it stand guard. Huge folders take a few rounds, so be patient with those.

And here's a tiny habit worth stealing. Whenever you rename a big folder, run the check before and after, then compare the two lists side by side. Anything new in the second one is yours to fix, right now, while you still remember what you moved and why. It takes a minute or two. Future you won't have to dig through a pile of puzzled error messages to work out which afternoon the trouble started. If a teammate shares the machine, give them a heads-up too.

Pass it on to a teammate once it has earned your trust, along with your ignore list.

If a line puzzles you, ask around before deleting the link. Somebody may rely on it in a way that isn't obvious from its name.

Little checks like this add up.
