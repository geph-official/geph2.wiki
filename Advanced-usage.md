# Using the command line

The Geph app is actually a thin wrapper around a cross-platform command-line program, `geph-client`.

This guide will teach you how to use Geph in a headless environment with `geph-client`. We will also see how you can use `geph-client` in combination with `geph-exit`, a server-side program, to use Geph's protocol niaucchi4 on your own server.

## Getting the binaries

To follow this guide, you'll want to have the latest version of `geph-client`. You'll need `geph-exit` if you want to use niaucchi4 on your own server.

The easiest way of doing so is by using `binaries.geph.io`. For example, on Linux AMD64 do:

```
client$ curl https://binaries.geph.io/geph-client-linux-amd64-v0.20.2 > /usr/local/bin/geph-client

server$ curl https://binaries.geph.io/geph-exit-linux-amd64-v0.20.2 > /usr/local/bin/geph-exit
```

The full list of binaries, including Windows and Mac builds, can also be seen on [GitHub](https://github.com/geph-official/gephng-binaries/tree/master/build). Download **v0.20.2** or above for this guide.

You can also [clone the Geph2 repo](https://github.com/geph-official/geph2) and compile `cmd/geph-client` and `cmd/geph-server` by itself using `go build`. Dependencies should be installed automatically.

## Using `geph-client` on the official network

The easiest way of using `geph-client` is with your official Geph credentials:

```
client$ geph-client -username "...." -password "...."
```

By default, this will connect to the `us-sfo-01` server in San Francisco. This can be customized with the `-exitName` and `-exitKey` parameters. For example, to connect to the Geneva server:

```
client$ geph-client -username "...." \
           -password "...."\
           -exitName ch-gva-01.exits.geph.io\
           -exitKey c1b74b5d47286d97dd6a56ec574488775210ca7e44da506c011b17764660a34a
```

**You must specify the correct -exitKey for each exit server**. This can be found in the [GUI source code](https://github.com/geph-official/gephgui/blob/master/src/fragments/exitList.ts).

`geph-client` by default opens the following local ports:

- `localhost:9909`: SOCKS5 proxy
- `localhost:9910`: HTTP proxy
- `localhost:9983`: DNS server
- `localhost:9809`: statistics server (used by GUI to obtain connection info)

All these can be configured with `-socksAddr`, `-httpAddr`, `-dnsAddr`, and `-statsAddr` respectively.

`geph-client -h` will display documentation of all options.

## Building your own server

> **Note:** this guide helps you build a _single-hop_ server, disconnected from the two-layer onion-routing network. Single-hop servers are comparable to SSH tunnels, ShadowSocks proxies, etc, and have significantly reduced anonymity and censorship resistance, especially if operated as a public service.
>
> Furthermore, a single-hop server inherently cannot use Geph's multipath obfuscation. This might make traffic easier to recognize by the Great Firewall, and it might trip UDP rate limits and reduce performance.
>
> We strongly recommend using the official network unless you have specific needs that require a dedicated server.

You can deploy a dedicated, private proxy service using Geph's niaucchi4 obfuscation protocol. This setup uses niaucchi4 just as you would use ShadowSocks and other obfuscated proxies, letting you take advantage of Geph's superior protocol on your own proxy server.

### Server setup

Simply run a single command as an unprivileged user. **Replace 23456 with your own port**:

```
server$ geph-exit -singleHop :23456
INFO[0000] <<< ENTERING SINGLE HOP MODE >>>
INFO[0000] ... All other arguments will be ignored!
INFO[0000] ... PK = XXXXXXXXXXXXXXXXXXXX
INFO[0000] ... TCP on [::]:23456
INFO[0000] ... UDP on [::]:23456
```

Note the `PK = ...` line. You'll see a long hexadecimal number rather than the `XXXXXX...` shown above. **This is the public key of your server, copy it down**.

### Client usage

Use `geph-client` with the `-singleHop` argument:

```
client$ geph-client -singleHop XXXXXXXXXXXXXXXXXXXX@my-server.example.com:23456
```

Specify your single-hop server as `PK@host:port`.

`-socksAddr`, `-httpAddr`, `-dnsAddr`, and `-statsAddr` work as you expect. You can now use Geph as you normally would.

### Benchmark

Geph's UDP mode performs exceptionally well in bad network conditions. Here are some benchmarks:

|      | Geph | ShadowSocks |
|------|------|-------------|
|*China Telecom, Chengdu <-> NTT, Tokyo* | 3772 KB/s | 420 KB/s |