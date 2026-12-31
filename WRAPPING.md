# Wrap an effect of your own

A guide for agents, and for people. Checked with Blood 0.0.28. The code here is in `src/wrap_tests.blood`.

A wrapping layer provides a service and needs the same service: `layer X: S needs { S }`. Code inside `provide { X }` still asks for `needs { S }` and
doesn't change. Each of its calls reaches your layer first.

## Choose

| You want to decide by | Do this |
|---|---|
| which operation is called | `@derive(prophylactic.Wrap)` |
| the arguments, such as an amount, a path or a user | Write the layer by hand |
| a standard service (`Fs`, `Net`, `Env`, `Process`) | Look in the README first. It may be there |

## With the derive

Put it on the service. Each operation needs `prophylactic.Refused` in its `fails`, so that a guard can say no.

```blood
@derive(prophylactic.Wrap)
pub service Payments {
    fn balance(user: str) -> u64 fails { prophylactic.Refused };
    fn charge(user: str, cents: u64) -> str fails { prophylactic.Refused, Broke };
}
```

This writes the layer `Payments.Guarded`. It asks the service `prophylactic.Guard` before each call. `Only` is a guard that allows a list:

```blood
provide { Bank, prophylactic.Only(["Payments.balance"]), Payments.Guarded } {
    plugin.run()
}
```

For other rules, write your own guard. It gets the name of the call and not its arguments:

```blood
layer NoCharges: prophylactic.Guard {
    fn check(call: str) fails { prophylactic.Refused } {
        if call.ends_with(".charge") { fail prophylactic.Refused { call: call.clone() } }
    }
}
```

An operation that you add later is guarded too. If it lacks `prophylactic.Refused`, the service doesn't compile.

## By hand

```blood
layer UpTo(max: u64): Till needs { Till } {
    fn balance() -> u64 { Till.balance() }
    fn charge(cents: u64) -> str fails { Declined } {
        if cents > max { fail Declined { why: "over $max" } }
        Till.charge(cents)?
    }
}
```

1. **Read the service.** List every operation, and decide for each: pass, refuse or change.
2. **Write out every operation. Don't end with `..`.** It passes on whatever you didn't write, also operations that are added later. Without it, a
   missing operation is a compile error.
3. **Refuse with an error that the operation already has** in its `fails`. If it has none, return what "nothing there" looks like, such as `.None`. If
   neither exists, change the service.
4. **Check what you use.** If you clean up a path or a name before the check, pass on the cleaned one, not the original.
5. **Look for other ways to the same thing.** Rename has two paths. A link leads elsewhere. A list shows names that a read would refuse.

## Test it

For each layer, test that:

- an allowed call gives the same answer as without the layer, and its own errors still come through
- each refused operation is refused
- the refused thing works *without* the layer. If not, the test proves nothing
- the ways around it fail: `..`, links, other spellings, empty text, a second operation that does the same

Then break the layer on purpose, one check at a time. A test must fail each time.

## Know the limits

- Code that can build the real layer itself doesn't need yours. Keep the real layer private, or its package without the capability (`caps: []`).
- Code that got hold of a value before, such as an open file, keeps it.
- C code (`allow_ffi`) goes around every layer.
- A layer limits what is built on top of it. Something that was built before, such as a web client, still uses the real service. It also follows
  redirects to places that you didn't allow. Put your layer first, and build the client inside.
