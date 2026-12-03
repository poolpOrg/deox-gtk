# deox-gtk

GTK 4 for [deoxlang](https://github.com/poolpOrg/deox): a safe layer
over `import "gtk/gtk.h"` for what a first program uses, an
application, a window, a box, a label, a button and an entry, with
signals as closures.

```
// deox.mod
module example.com/hello
require github.com/poolpOrg/deox-gtk https://github.com/poolpOrg/deox-gtk.git v0.2.0
```

```
import "github.com/poolpOrg/deox-gtk/gtk"

fn main() {
    discard gtk.app("org.example.Hello", fn(a: gtk.App) {
        let w = a.window("hello")
        let b = gtk.button("click")
        b.on_click(fn() { print("clicked") })
        w.set_child(b.widget())
        w.present()
    })
}
```

`deox get .` fetches the module, and `deox run .` opens the window. It
needs GTK 4's headers and pkg-config (`apt install libgtk-4-dev`,
`brew install gtk4`).

- **The main thread.** GTK is not thread-safe. `gtk.app` runs the
  interface on the process's first thread through
  `runtime.main_thread`, and every function here panics anywhere else.
- **Other tasks.** A task that has an answer for the interface posts it
  to a `gtk.Mailbox`. GTK's loop hands each post to the mailbox's
  closure on the main thread.
- **Callbacks.** A signal's closure is kept by an `ffi.Handle`, which
  GTK's destroy notify releases with the widget.

The sample, a counter and a URL fetched in a task, is
[`examples/gtk/`](https://github.com/poolpOrg/deox/tree/main/examples/gtk)
in deox. deox's CI builds it against this module and drives it under
Xvfb. The design is
[docs/gui.md](https://github.com/poolpOrg/deox/blob/main/docs/gui.md).

ISC license, as deox's: see LICENSE.
