# xmip-core-transport-unix-socket

Unix domain socket transport: one connection to a socket on the file system
is one Stream. A Receive Location binds its path and takes each connection
to its end; a Send Location connects to the path its target names, writes
the Message and closes, which ends the Stream. A technology of
[xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

It works on Unix. Windows has `AF_UNIX`, but Rust's standard library does
not reach it there, so every send and receive is refused, and a Receive
Location is refused as the node starts.

A Receive Location binds its listener as its transport is opened
(`Configured::listening`) and keeps it (`transport::kept::Kept`): a peer
that connects between two receives is queued and taken by the next. Its
accept waits on the socket's readiness through the capability's
`transport::socket::accept_within`.

The path is claimed before it is bound, through `net::socket_file` in
[xmip-core-library-net](https://github.com/xmip-io/xmip-core-library-net)
(ADR-0018, amendment 2026-11-19): `<path>.lock` is held while the listener
listens and removed with it, and a socket a stopped listener left is
replaced. Another listener holding the path, a socket something answers on,
or a file of another kind there, which is kept, refuses the Location as the
node starts, naming the path. Only the listener's own socket file goes with
it.

A send target is a path, or `unix://` and a path. An arrival's origin is
the bound path, `unix:///run/xmip/orders.sock`.

## Acknowledgement

Acceptance is at-most-once here. The connection frames the Stream, closed to
end it, and there is no reply on it: the sender's write completed when the
kernel took the bytes, so nobody is told how the receive cycle ended. The
socket connection is the body, read to its end as the runtime asks, never
whole in memory.

A send writes the Message to its connection as it is read from the Ledger, a
piece at a time, never whole in memory (`Sending::Streamed`).

## Security

- **The wire.** The host's both ways: the kernel carries the bytes, and the
  socket file's permissions decide who may connect. On Linux and Android a
  receive hands the identity gates the connecting process's user, group and
  process identifiers, the kernel's word (`SO_PEERCRED`); on another Unix,
  only the path.
- **What it presents.** Nothing; naming a `secret` refuses the Location as
  the node starts.
- **Not spoken yet.** Nothing: a Unix domain socket's protection is the
  host's alone (open problem 278).

## The declaration

`src/declaration.rs` declares the one setting and the scheme `unix`, which
`Configured` reads; the crate builds with its `declaration` feature alone,
as the capability's guide says:
[The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration).
It is the same on every operating system, Windows included.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `timeout` | receive | optional | the wait for a connection, and on one gone quiet |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
