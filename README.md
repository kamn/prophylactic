# prophylactic

Protection for when you run code you don't fully trust. `prophylactic` has Blood layers that narrow `Fs`, `Env`, `Net`, `Dns`, `Unix` and `Process`, so
the code you call gets only what you allow. That code needs no change: it still asks for `needs { std.sys.Fs }`.

**Version 0.1, on a pre-alpha language.** Nobody but its author has reviewed it.

```blood
provide { prophylactic.Folder("/work"), prophylactic.Vars(["HOME"]), prophylactic.Sites([prophylactic.site("api.github.com", 443)]) } {
    plugin.run()?
}
```

Or take away all but reading files:

```blood
provide { prophylactic.Locked } { plugin.run()? }
```

| Layer | Allows |
|---|---|
| `Folder(root)` | files in `root`, not through `..` or links that lead out |
| `ReadOnly` | reading files, changing none |
| `Vars(names)` | these environment variables, and the arguments |
| `Sites(sites)` | connections to these hosts and ports, none from outside |
| `Programs(programs, env)` | these programs, each with exactly these variables |
| `NoEnv`, `NoNet`, `NoUnix`, `NoPrograms` | nothing |
| `Locked` | a bundle: `ReadOnly` and all four `No…` |

They stack: `provide { prophylactic.Folder("/work"), prophylactic.ReadOnly }` reads one folder. A refusal is an `IoError` of kind `Denied`.
A name that `Sites` doesn't have is a `DnsError.NotFound`, and a hidden variable looks unset.

No layer ends in `..`, which would let through each operation that it forgot.

## Install

```sh
blood pkg add github:kamn/prophylactic@v0.1.0 --caps Fs,Net,Process,Env
```

The layers of a service need its capability, also when you don't use them all.

## What they don't stop

Checked with Blood 0.0.28, by trying it:

| Code you call | Can it provide the real disk itself? |
|---|---|
| Package from Git | No, Blood refuses to compile it |
| Package in your workspace with `caps: []` | No, Blood refuses to compile it |
| Package in your workspace without a `caps` line | **Yes. Write `caps: []` in it.** |

- **C code.** A package with `allow_ffi` can do anything.
- **Services not in the table.** If the code needs `std.sys.Tty` or `std.sys.Signals`, for example, it gets what you have.
- **Races.** `Folder` checks a path and then uses it. Another process can swap a folder for a link in between.
- **Allowed programs.** `Programs(["/bin/sh"], [])` allows everything. The files and network of a program are not limited.
- **Descriptors** that you opened before and pass on.

For hostile programs, use a sandbox of the operating system as well.

## Develop

```sh
blood check && blood test && blood lint
```

Tested on macOS. Not yet on Linux, and on Windows neither: its special paths deserve a look first.

## Others

`ReadOnly` follows the layers inside [bloodlet](https://github.com/codeatspeed/bloodlet) and
[Norma](https://github.com/veritaswiki/Norma). [uq](https://github.com/kaumnen/uq) has a folder jail without the race, for reading.
[blood-fault](https://github.com/ibraschwan/blood-fault) wraps `Fs` to make it fail in tests.
Blood may get a folder handle of its own: [#13121](https://github.com/anomalyco/blood/issues/13121).
