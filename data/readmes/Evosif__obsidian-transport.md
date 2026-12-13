# OBSIDIAN

**A portless, capability-addressed transport for latency-sensitive, multiplexed
traffic — with encryption and authentication built into every frame.**

OBSIDIAN is not a wrapper around TCP. It is a small transport of its own: no
ports, no listening address, no separate TLS handshake. A session is identified
by a capability derived from a pre-shared key, and inside that session up to 31
independent streams carry data, each with its own sequence space, loss recovery
and flow-control credit. One lost packet pauses one stream; it does not stall
the others.

It ships with three carriers — shared memory, a file spool, and its own IP
protocol number (253) — and a reference CLI that measures itself against TCP.

```
            PSK                                  PSK
   A ─────────────── HELLO ───────────────► B     client picks session id + nonce
   A ◄───────────── HELLO_ACK ─────────────       server adds nonce, keys derived
   A ═══ stream 1 ═══╗                   ╔═══ stream 1 ═══► app
   A ═══ stream 2 ═══╬══ one session,   ═╬═══ stream 2 ═══► app
   A ═══ stream 3 ═══╝   per-stream ARQ  ╚═══ stream 3 ═══► app
```

## Why

Modern workloads — LLM token streams, tool calls, many concurrent conversations
— are dozens of small, latency-sensitive messages inside one authenticated
session. TCP delivers one ordered byte stream, so a single lost segment stalls
everything multiplexed behind it. OBSIDIAN keeps a separate sequence space per
stream and recovers each one independently.

Measured on one host, 4 streams × 512 tokens, 1 ms pacing, 2 % packet loss
(`lo`, same medium for both sides):

| | OBSIDIAN | TCP, one connection | TCP, 4 connections |
|---|---|---|---|
| Worst stall, 2 % loss | 200 ms on **1–2 streams**, others 5 ms | 85–208 ms on **all streams** | one stream stalls |
| Clean-path jitter | **1.1–2.1 ms** | 4.8–4.9 ms | 4.8 ms |
| Bulk 12 MiB, one-way (encrypted) | **154–174 MiB/s** | 144–163 MiB/s | — |
| Bulk 12 MiB, echo (encrypted) | 72–88 MiB/s | **96–109 MiB/s** | — |
| Authenticated first byte | 4.8 ms | **2.3 ms** (TCP+TLS) | — |

Loss-recovery *magnitude* is the same as TCP (about one RTO); the difference is
blast radius. A lost frame stalls its own stream while the others keep their
cadence; TCP's single byte stream freezes everything multiplexed behind it, which
is why matching this with TCP means opening one connection per stream. Echo is
0.77× because the server decrypts and re-encrypts every byte while a TCP echo
only copies it. Full method and caveats:
[SPEC.md §10](SPEC.md#10-measured-comparison-with-tcp).

## Install

Requires a C99 compiler and POSIX for the shared-memory/raw-IP carriers
(Windows works for the library, spool carrier and CLI).

```sh
git clone <this repo> obsidian && cd obsidian
make            # libobsidian.a, libobsidian.so, obs, obs_tests
make test       # 380 assertions
sudo make install          # /usr/local/{include,lib,bin} + pkg-config
```

Then, in your own project:

```sh
cc -o app app.c $(pkg-config --cflags --libs obsidian)
```

Without `make`: `sh build.sh` produces the same artifacts.

## Use it

```c
#include <string.h>
#include "obsidian.h"

int main(void)
{
    uint8_t psk[OBS_KEY_LEN] = { /* 32 bytes, shared out of band */ };
    obs_carrier *carrier = obs_shm_client("demo", 5000);
    obs_session *s = obs_open(carrier, 0, psk);

    if (obs_handshake(s, 5000) != OBS_OK)
        return 1;                       /* wrong key or no server */

    uint16_t stream;
    obs_stream_open(s, &stream);
    obs_send(s, stream, "hello", 5);

    uint8_t buf[OBS_MTU];
    int n = obs_recv(s, &stream, buf, sizeof buf, 1000);   /* >0, or OBS_* */
    if (n > 0)
        fwrite(buf, 1, (size_t)n, stdout);

    obs_close(s);                       /* sends BYE, frees the server slot */
    obs_carrier_destroy(carrier);
    return 0;
}
```

Complete programs: [examples/echo_server.c](examples/echo_server.c) and
[examples/echo_client.c](examples/echo_client.c) — `make examples`.

### Server side, in one screen

```c
obs_carrier *c = obs_shm_server("demo", 5000);
obs_session *s = obs_open(c, 1, psk);

obs_set_idle_reset(s, 30000);            /* forget a dead peer after 30 s */
obs_handshake(s, 15000);

for (;;) {
    uint8_t buf[OBS_MTU];
    uint16_t stream;
    int n = obs_recv(s, &stream, buf, sizeof buf, 1000);

    if (n > 0)
        obs_send(s, stream, buf, (size_t)n);   /* one message per frame */
    else if (n == OBS_ERR)
        break;
}
```

## Command line

```sh
openssl rand -hex 32 > obsidian.key && chmod 600 obsidian.key

obs echo   --chan demo --key-file obsidian.key          # echo server
obs blast  --chan demo --key-file obsidian.key --bytes 262144 --streams 3
obs stream --chan llm  --key-file obsidian.key --tokens 512 --streams 4
obs tokens --chan llm  --key-file obsidian.key --tokens 512 --streams 4
```

`obs tokens` reports TTFT, p50/p99 inter-token latency and worst gap per stream,
which is how the numbers above were produced.

## Carriers

| `--via` | Medium | Scope | Notes |
|---|---|---|---|
| `shm` | named shared memory + semaphore/event | one host | no kernel network stack; `flock` detects a dead owner |
| `spool` | one file per frame, atomic rename | any shared folder | crosses hosts over SMB/NFS without a socket |
| `rawip` | `SOCK_RAW`, IP protocol 253 | Linux, `CAP_NET_RAW` | a real L3 transport beside TCP and UDP |

A carrier is three functions (`send`, `recv`, `destroy`). Implement them and the
whole transport runs over your medium — see [docs/API.md](docs/API.md#custom-carriers).

## Documentation

- [docs/QUICKSTART.md](docs/QUICKSTART.md) — five minutes from clone to running
- [docs/API.md](docs/API.md) — every function, error code and tuning knob
- [docs/DEPLOY.md](docs/DEPLOY.md) — systemd, key management, capabilities
- [SPEC.md](SPEC.md) — wire format, state machine, security model, benchmarks

## Platform support

| | Linux | Windows | macOS |
|---|---|---|---|
| Library + CLI | tested (Debian 11) | tested (MinGW-w64) | expected, untested |
| `shm` carrier | yes | yes | yes |
| `spool` carrier | yes | yes | yes |
| `rawip` carrier | yes | no | expected, untested |

## Status and limitations

v1.1 is a working prototype with a stable wire format, not a product.

- The PSK still authenticates peers and must be distributed out of band; there
  is no PKI and no in-band rotation. Forward secrecy is provided by X25519, so a
  leaked PSK does **not** expose recorded sessions.
- Multi-client means one process serving N channels (`obs serve --channels N`);
  a client picks `base-<n>` itself, there is no rendezvous yet.
- No path-MTU discovery or fragmentation above 1200 bytes.
- `rawip` is validated between network namespaces on one host, not yet between
  two physical machines.
- Echo-mode bulk throughput is 0.7× TCP; one-way is at parity.

## License

MIT — see [LICENSE](LICENSE).
