<img src="docs/logo.svg" width="96" alt="">

# prophylactic

Protection for when you run code you don't fully trust. `prophylactic` has Blood layers that narrow `Fs`, `Env`, `Net`, `Dns`, `Unix` and `Process`, so
the code you call gets only what you allow. That code needs no change: it still asks for `needs { std.sys.Fs }`.

> **Want this in Blood itself?** So do I. I hope that this can be merged into the language one day. Until then it is a separate library.
> If you want it too, please upvote these tickets, and comment if you have a use for it:
>
> - [#4311](https://github.com/anomalyco/blood/issues/4311): layers that limit files to a list, and the web client to listed hosts
> - [#13121](https://github.com/anomalyco/blood/issues/13121): file access that is limited to one folder
> - [#6741](https://github.com/anomalyco/blood/issues/6741): safe opening inside a folder, which would close the race in `Folder`
> - [#4859](https://github.com/anomalyco/blood/issues/4859): a workspace package without `caps` gets everything

Say `plugin` is code that someone else wrote. It reads the file that you name:

```blood
// Without protection
plugin("/work/notes.txt")         // buy milk
plugin("/home/key")               // secret
plugin("/work/../home/key")       // secret
plugin("/work/innocent.txt")      // secret (it's a link to /home/key)

// With it
provide { prophylactic.Folder("/work") } {
    plugin("/work/notes.txt")     // buy milk
    plugin("/home/key")           // refused: Permission denied
    plugin("/work/../home/key")   // refused: Permission denied
    plugin("/work/innocent.txt")  // refused: Permission denied
}
```

[More examples](https://kamn.github.io/prophylactic/): files, variables, sites, programs and your own effects, each with and without protection.

> **Warning: there are ways around it.**
>
> - **C code.** Code that calls C (`allow_ffi`) doesn't go through effects, so no layer here sees it. Don't allow it for code that you don't trust.
> - **Redirects.** An allowed site can send a web client on to another site. `Sites` stops that only if the client is set up *inside* it. A client that you
>   made before goes wherever it is sent. And an allowed site can always pass on what it gets.
>
> [The full list](#what-they-dont-stop)

## The layers

| Layer | Allows |
|---|---|
| `Folder(root)` | files in `root`, not through `..` or links that lead out |
| `Files(rules)` | what the rules name: `reads(path)` or `writes(path)`, for files and folders |
| `ReadOnly` | reading files, changing none |
| `Vars(names)` | these environment variables, and the arguments |
| `Sites(sites)` | connections to these hosts and ports, none from outside |
| `Programs(programs, env)` | these programs, each with exactly these variables |
| `NoEnv`, `NoNet`, `NoUnix`, `NoPrograms` | nothing |
| `Locked` | a bundle: `ReadOnly` and all four `No…` |

They stack: `provide { prophylactic.Folder("/work"), prophylactic.ReadOnly }` reads one folder. A refusal is an `IoError` of kind `Denied`.
A name that `Sites` doesn't have is a `DnsError.NotFound`, and a hidden variable looks unset.

No layer ends in `..`, which would let through each operation that it forgot.

## Your own effects

Put `@derive(prophylactic.Wrap)` on a service of yours, and each call asks a guard first:

```blood
provide { Bank, prophylactic.Only(["Payments.balance"]), Payments.Guarded } { plugin.run() }
```

[How to wrap an effect](WRAPPING.md) has the rest: guards of your own, layers by hand, and what to test. It is written so that you can give it to an agent.

## Install

```sh
blood pkg add github:kamn/prophylactic@v0.0.2 --caps Fs,Net,Process,Env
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
- **A web client from outside.** `Sites` limits connections. Write it before the client, in the same `provide`:

  ```blood
  provide { prophylactic.Sites([prophylactic.site("api.example.com", 443)]), http.DnsLookup, http.Client.Live, http.Client.Redirects(http.RedirectConfig {}) } {
      plugin.run()
  }
  ```

  Tried with `http.ClientFetch` and `http.Client.Reactor`, which `Live` uses: a redirect to another name, port or address was refused. With the client outside of `Sites`, nothing was.
- **Services not in the table.** If the code needs `std.sys.Tty` or `std.sys.Signals`, for example, it gets what you have.
- **Races.** `Folder` and `Files` check a path and then use it. Another process can swap a folder for a link in between.
- **Allowed programs.** `Programs(["/bin/sh"], [])` allows everything. The files and network of a program are not limited.
- **Descriptors** that you opened before and pass on.

For hostile programs, use a sandbox of the operating system as well.

## Test it yourself

It is a library, so there is nothing to build or release. With [Blood](https://blood-lang.org) 0.0.28:

```sh
git clone https://github.com/kamn/prophylactic && cd prophylactic
blood check && blood test && blood lint
```

On Linux, install `clang`, `lld` and `musl-dev` first. GitHub runs the same three commands on one Linux machine with each push.
Version 0.0.1 also passed on a Mac and on Linux for ARM. Nobody has tried Windows: its special paths deserve a look first.

## Others

`ReadOnly` follows the layers inside [bloodlet](https://github.com/codeatspeed/bloodlet) and
[Norma](https://github.com/veritaswiki/Norma). [uq](https://github.com/kaumnen/uq) has a folder jail without the race, for reading.
[blood-fault](https://github.com/ibraschwan/blood-fault) wraps `Fs` to make it fail in tests.
