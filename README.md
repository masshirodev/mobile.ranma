# mobile.ranma

A plugin for [ranma](https://github.com/masshirodev/ranma), the terminal tiling window manager: its view for a phone or a tablet that attaches over SSH (Termux, say). One pane at a time, a large bar, and a row of buttons big enough for a thumb, used by itself while the phone drives the screen.

## Install

**ranma brings it along.** Its default setup declares it for [hako](https://github.com/masshirodev/hako.ranma) with `install = true`, so a first start installs it without asking. That covers an `init.lua` that never calls `require("hako").setup` itself.

An `init.lua` that does call `setup` declares its own plugins, so add it there, or in `~/.config/ranma/lua/plugins/mobile.lua`:

```lua
return { "masshirodev/mobile.ranma", install = true }
```

Or by hand, as ranma loads any package under `pack/*/start/`:

```sh
git clone https://github.com/masshirodev/mobile.ranma ~/.config/ranma/pack/plugins/start/mobile.ranma
```

Needs ranma 0.3.0 or newer. The keyboard button needs the `keyboard` action (`ranma.has("action.keyboard")`); before it, that slot sends Esc. The ⇣ button needs a ranma whose latches go with a tap (`ranma.has("latch.tap")`), and is left out before it; what a tap on a path then offers is openpath.ranma's list, so the ranma the path is in needs openpath. The ⇡ button opens a file picker only where the phone's ranma has one (`paste.image_command`).

### Not wanted

Open hako's screen and press `x` on its row. The default setup installs it **once**: hako marks it in its store when the clone has landed, so a removed copy is not installed again on that machine. `i` puts it back.

To turn it off on every machine your config reaches, in `~/.config/ranma/lua/plugins/mobile.lua`:

```lua
return { "masshirodev/mobile.ranma", enabled = false }
```

hako merges that over the default, so it is neither installed nor loaded, and `clean` deletes a copy already there. To keep it installed and only stop the switching, turn `mobile.follow` off instead (below).

## The phone's side

Tell ranma the terminal is a phone. In Termux's `~/.ssh/config`:

```sshconfig
Host desk
  SetEnv RANMA_MOBILE=1
```

and on the far end, `AcceptEnv RANMA_*` in `sshd_config`. Or attach with `ranma attach --mobile`.

## What it does

```text
While a phone drives the screen (RANMA_MOBILE=1 on it, sent by SetEnv in
Termux's ~/.ssh/config with AcceptEnv RANMA_* in the far sshd, or
`ranma attach --mobile`), the "mobile" profile is in use:
  one pane at a time with the others as tabs (layout = "monocle");
  a three-row bar without the title (the tabs carry it) or the clock (the
  phone shows one);
  the "touch" toolbar along the bottom, three rows high, a thumb's height:
    ⇅ inner   where the buttons act: in the ranma inside the focused pane
              (the desk's, over SSH, when the phone runs its own) while
              that pane is focused, or "here" when tapped to stay on this
              one; tapped again, back to following (needs a ranma with
              `toolbar_target` on both; without it the button is not there)
    ≡ menu    the pane menu (there is no right click on a touch screen)
    + new     a new pane
    ◀ prev    focus the previous pane
    ▶ next    focus the next pane
    ◆ leader  the leader; tapped again, out of WM mode
    ⌨ keys    open the phone's keyboard, which a tap on a pane does not
              while ranma takes the mouse (`send esc` before ranma has the
              keyboard action)
    ⇡ send    pick a file on the phone (Android's picker) and upload it
              into the focused pane's ssh (`paste_image`; the phone's
              ranma needs `paste.image_command`, see ranma's CONFIG.md,
              "Picking a file on Android")
    ⇣ get     Ctrl for the next tap: tap a path and openpath lists what
              to do with it, "download to this desktop" among them
              (needs a ranma with `latch.tap`; without it the button is
              not there)
    ⊞ spaces  the workspace switcher
    ✕ close   close the pane
  Past what fits, the last button becomes ⋯ for the rest.
Inside another ranma (the phone runs one of its own, and this one is in
its pane over SSH), the "mobile_nested" profile instead: monocle only. The
outer ranma already draws the touch toolbar and this one's bar, so a
second toolbar would only stack under the first.
When the desk drives again, the profile the phone's replaced comes back
(yours, `profile = "main"`, not none; kept in ranma.store("mobile"), so a
reload meanwhile does not lose it), and only if the phone's is still one of
these two: a profile something else chose meanwhile (zen's) is left alone.
The store is one per machine, not per server: two servers handing the
screen to phones at the same moment can give each other's profile back.
```

What gives way as the phone's keyboard takes half the screen (the tab strip, then the bar's size, the border, the toolbar's size, the toolbar) is ranma's, not this plugin's: see ranma's `doc/CONFIG.md`, "A mobile view".

## Options

In ranma's settings panel under `mobile`, or with hako's `opts` (`{ "masshirodev/mobile.ranma", opts = { follow = false } }`), or `ranma.set { mobile = { ... } }`.

| Option | Default | |
| --- | --- | --- |
| `mobile.follow` | `true` | Use the mobile profile while a phone or tablet drives the screen, and leave it when the desk does. Off, nothing switches by itself. Read each time the driver changes, so a change applies at once. |

With `follow` off, the toolbar and the profile are still defined, for a bind of your own:

```lua
ranma.bind("P", "profile mobile")   -- `profile none` goes back
```

## Making it yours

A second `ranma.toolbar("touch", ...)` or `ranma.profile("mobile", ...)` replaces the first, so the buttons are yours to change by defining the toolbar again, whole, **after this plugin has loaded**. hako loads it when `require("hako").setup(...)` runs. In an `init.lua` that calls `setup` itself, that is anywhere after the call. In one that doesn't, ranma runs its default setup *after* `init.lua`, and this plugin's toolbar would replace yours. So call the same setup first:

```lua
require("hako").setup({
  "masshirodev/hako.ranma",
  { "masshirodev/mobile.ranma", install = true },
  { import = "plugins" },
})
```

Then the toolbar:

```lua
ranma.toolbar("touch", {
  position = "bottom", size = "large",
  buttons = {
    { "≡", "pane_menu", text = "menu" },
    { "⌃", "latch ctrl", text = "ctrl" },   -- a terminal without Termux's extra-keys row
    { "⎋", "send esc", text = "esc" },
    { "⊞", "workspace_switcher", text = "spaces" },
  },
})
```

A button is `{ label, action }`, with `text` shown beside the label where there is room; the action may be a Lua function, as in a bind. `position` is `top`, `bottom` or `beside` (the bar's rows, when it fits there), `size` is `normal` or `large`.

## How it works

Everything here is configuration ranma already takes: a `ranma.toolbar`, a `ranma.profile` and a `driver_change` hook. Laying the buttons out, answering taps, and what gives way on a short screen stay in ranma, which never runs Lua while it draws. It was ranma's default `init.lua` until 2026-10-15, when it moved here so a phone switches by itself without five lines pasted into every config, and so it can be turned off whole (ranma's `doc/DESIGN.md`, "The mobile view becomes a plugin ranma carries").

## License

MIT or Apache-2.0, as ranma.
