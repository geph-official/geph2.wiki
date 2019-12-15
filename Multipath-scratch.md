# Multipath niaucchi4

Multipath routing is essential to drastically increase stability. We can do this without basically any layering violations between kcp and niaucchi4. This means that this is more of a "path-switching" protocol than true multipath, but that should be fine.

Basically, we have a OptPacketConn struct that contains a bunch of PacketConns. Each PacketConn within would be an "e2e" from the client to the exit (yes, now exits must fully deal with UDP) that routes the same net.Addr through different bridges. The server cares about none of this, and always sends to the path that last sent it a packet.

~~dOn the client side, we maintain a score for each path. We always send packets to the path with the lowest score. The score is in "pseudo-ms": it's basically determined by latency, but with other factors translated into "latency equivalents". n4 can keep track of latency and packet loss in a very lightweight manner through a pair of counters that's needed for crypto anyway. Some tentative values for pms:~~

- +1000 pms for every second with unacknowledged yet no change in acknowledged

- +10 pms for every packet received or sent beyond a general 0.5Mbps / 10 MB activity token bucket

- pms decays halfway back to real latency every second

~~The idea here is to generally stick to one connection, but switch things around when things become unreliable. The second rule specifically detects large single-path flows due to their potential to be GFWed, and it spreads big flows evenly. Big flows' latency wouldn't be too big of an issue due to bufferbloat anyway.~~

~~Another idea is to have both server and client have a concept of paths. Path stats would be tracked by e2e, not obfs. This can probably be implemented as logic within e2e, so that's good!~~

### Better idea

We can also simply dump packets to the flow with the shortest "queue" (last sent sn - last acked sn). Historical latency can break ties. This ignores packet loss but not jitter, and even backbone congestion does show up as jitter, so this shouldn't send packets down slow/dead links incessantly. This also naturally takes care of latency. If GFW gets tripped, the "queue" will build up on that link anyway. Receive activity from idle also ensures that the "queue" is empty on that link, prioritizing it. Perhaps this is a better solution!

We also don't need replay protection or even length obfuscation in obfs at all this way. e2e would have to keep track of sn, so it makes more sense to have a payload format there that takes care of length obfuscation and replay protection.

e2e header would have 28+ bytes of overhead (1410+ bytes, so enough room)

- 64 bit sn

- 64 bit acksn

- 96 bit sid

sn would be a per-path thing, not per-session. It must increase monotonically. Encryption would be per-path, and end-to-end. Bridges will no longer handle n4 handshakes. KCP will be modified to probe MTU automatically.


