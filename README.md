# mdns

Multicast DNS (RFC 6762) and DNS-based service discovery (RFC 6763) for [Sharp](https://github.com/AndroDevcd/Sharp):
announce a service on the local network, find the services of a type, resolve a `name.local`. The way printers,
Chromecasts and Raspberry Pis are found without a name server (Bonjour, Avahi, zeroconf). The socket layer is a port of
[multicast-dns](https://github.com/mafintosh/multicast-dns) (MIT) with its tests; the service layer follows the two RFCs
and the behaviour of bonjour-service / dns-sd. Built on the standard library's `dns_message` and `udp_socket`; written
entirely in Sharp.

## Install

```
hone install github.com/androdevcd/mdns
```

```
import ( mdns )
```

Needs Sharp **0.7.7** or newer: it uses `udp_socket.bind_shared`, `join_multicast` and the other multicast words that
came into `std.net` with that version. Until 0.7.7 is released, build against the repository's library:
`sharpc -P . -tests -run -stdlib <Sharp repository>/stdlib`.

## Use

```
import ( std.io, mdns )

def main() {
    // say what this program offers: probed, announced, and answered for until the program ends or close()
    dashboard := mdns.announce("_http._tcp", 8080) { name("Pi dashboard"); txt("path", "/"); };
    println("announced " + dashboard.fqdn() + " on " + dashboard.host);

    // who else offers HTTP? look for 3 seconds
    foreach(s in mdns.browse("_http._tcp", 3)) {
        println(s.name + " at " + s.host + ":" + s.port + " (" + s.address() + ") path=" + s.txt_or("path", "/"));
    }

    // keep looking, and be told
    watching := mdns.watch("_printer._tcp") { s -> println("found " + s.name); };
    watching.on_gone { s -> println("gone " + s.name); };

    // a name on the local network
    where := mdns.resolve("pi.local");                      // an ip_address, or null when nothing answered in 2 s
    println(where == null ? "pi.local: nobody" : "pi.local is " + where!!.to_string()!!);

    thread.sleep(2000);
    dashboard.close();                                      // the goodbye packets
    mdns.close();                                           // every watch ended, the socket closed
}
```

```
announced Pi dashboard._http._tcp.local on desktop-h27jcs4.local
Pi dashboard at desktop-h27jcs4.local:8080 (172.31.32.1) path=/
pi.local: nobody
```

(run on a Windows PC with no other HTTP service around: the program found its own announcement through the group.)

The words:

- **`mdns.announce(type, port)`**, **`mdns.announce(type, port) { ... }`** - a service of `type` ("_http._tcp") on `port`.
  Inside the block: `name("Pi dashboard")`, `host("pi.local")`, `address("192.168.1.20")`, `txt("key", "value")`, `txt("key")`,
  `ttl(120)`, `priority(0)`, `weight(0)`. Everything has a default: the name is this machine's name, the host
  `<machine>.local`, the addresses this machine's, TTL 120 s for SRV and A, 4500 s for PTR and TXT. It comes back at once
  with the `service`, which probes and announces on a thread of its own; `s.is_announced()` says when that is done;
  `s.close()` sends the goodbye. `mdns.announce(service)` takes one you made yourself (`new service(type, port)`, its fields set).
- **`mdns.browse(type)`**, **`browse(type, seconds)`**, **`browse(type, duration)`** - the services found in that time
  (3 seconds by default), a `list<service>`.
- **`mdns.watch(type) { s -> ... }`** - keeps looking; the `browser` it returns takes `.on_updated { s -> }`,
  `.on_gone { s -> }`, has `.services()` and `.close()`. `mdns.browser_of(type)` is one that is not started yet, for
  handlers and timings first.
- **`mdns.resolve(name)`**, **`resolve(name, seconds)`** - the version 4 `ip_address` of `pi.local` (or `pi`), or null;
  `resolve_all(name, seconds)` every address that answered, version 4 first.
- **`service`** - `name`, `type`, `host`, `port`, `addresses`, `priority`, `weight`, `ttl`, `ptr_ttl`; `fqdn()`,
  `type_name()`, `txt(key)` (null when absent), `txt_or(key, fallback)`, `txt_keys`, `add_txt(key, value)`, `address()`,
  `address_v4()`, `records(flush)`, `goodbye_records()`, `close()`.
- **`mdns.close()`** - goodbye for every announced service, every watch ended, the shared socket closed.

Behind the words, open to use directly:

- **`mdns_socket`** - the socket (the multicast-dns port): `mdns_socket.open()` (port 5353 shared, group joined, TTL 255,
  loopback on), `open(port)`, `unicast(host, port)` (no group: talks to one host, multicast-dns's `multicast: false`);
  `on_query { packet, from -> }`, `on_response { }`, `on_packet { }`; `query(name, type)`, `query(name)` (ANY),
  `query(questions)`, `query(message)`; `respond(records)`, `respond(message)` (QR and AA set), `respond(message, host, port)`
  (unicast); `send(message, host, port)`; `warnings()`, `sent_count`, `received_count`, `close()`. Packets are std.net
  `dns_message`s; a bad packet is a warning, never an exception; handlers run on the socket's thread.
- **`responder`** - the announced services and their answers: `new responder(socket)`, `announce(s)`, `announce_now(s)`
  (waits until announced), `remove(s)`, `announced()`, `close()`; `probe_wait`, `announce_wait`, `probes`, `announcements`
  (the RFC's 250 ms, 1 s, 3, 2), `answered_count`. `mdns.responder()` is the shared one.
- **`browser`** - `new browser(socket, type)`, `on_found` / `on_updated` / `on_gone`, `start()`, `services()`, `records()`
  (its cache), `query_now()`, `close()`; `first_wait_low` / `first_wait_high` (20-120 ms), `interval` (1 s),
  `most_interval` (1 h), `query_count`.
- **`record_cache`** - records with their arrival time: `add(record, now)`, `add_all(message, now)`, `find(name, type)`,
  `expire(now)`, `known_answers(name, type, now)`, `due_for_refresh(type, now)`, `all()`, `size()`.
- **`mdns_names`** - the bits and the names: `flush(record)`, `is_flush(record)`, `unicast(question)`, `wants_unicast(question)`,
  `plain_class(klass)`, `plain(name)` (the escapes `dns_message` reads a space or a dot in a label as, undone), `same(a, b)`,
  `in_local(name)`, `instance_of(fqdn, type_name)`, `same_record(a, b)`, `same_data(a, b)`; `GROUP`, `PORT`, `ALL_TYPES`.

What the responder does, by the RFC: probes three times 250 ms apart with the proposed records in the authority section
(8.1), renames "name (2)" on a conflicting answer (8.1), announces twice one second apart with the cache-flush bit on
SRV, TXT and A (8.3, 10.2), answers queries for the type's PTR, the instance's SRV and TXT, the host's A and
`_services._dns-sd._udp.local` with the rest of the service as additionals (6, RFC 6763 section 12), leaves out answers the
asker already listed with at least half the TTL (7.1), answers a legacy unicast query to the asker with its id, its question
and TTLs of at most 10 s (6.7), answers a unicast-response question to the asker alone (18.13), and sends every record
with TTL 0 on close (10.1). The browser queries after 20-120 ms, then 1 s, 2 s, 4 s ... up to an hour (5.2), carries the
PTR records it knows with more than half their TTL left (7.1), asks for the SRV and TXT of a PTR that came alone, asks again
for a record past 80% of its TTL (5.2), and drops records at TTL 0 or when their TTL runs out (10).

**This machine shares the port.** Windows (Dnscache), macOS (mDNSResponder) and Linux with Avahi run an mDNS responder on
port 5353 already. The socket here binds the port shared (`SO_REUSEADDR`), as every mDNS program does, and joins the group,
so multicast packets reach both; a unicast reply addressed to port 5353 reaches one of them (the system picks), which is why
the browser and resolver ask the group and never with the unicast-response bit. On the first run Windows may ask whether the
program may use the network. A machine whose firewall drops 224.0.0.251, or that has no interface with multicast, finds
nothing; the test `mdns.real` skips itself there and says why.

## Tests

```
sharpc -P <this folder> -tests -run -stdlib <Sharp repository>/stdlib
```

42 tests in the groups `mdns.socket` (multicast-dns's test.js as named rows: works, the question of a query for every type,
two questions, every record type coming back as sent, the cache flush bit, the Authoritative Answer bit; then the group
side), `mdns.packets` (the RFCs as bytes: the announcement's header and records, the probes, the rename, the goodbye, the
browser's query and schedule, known answers both ways, the legacy and unicast-response answers, the names, the cache),
`mdns.discovery` (announce, browse, watch with found / updated / gone, TTL expiry, resolve, close on the test's network),
and `mdns.real` (one announce and browse over this machine's real group, skipped with the reason where the machine does not
allow it). The networked tests run on `std.testing`'s `test_network()`, which carries the group in memory.

## What is not here

- **Only IPv4 on the wire.** The socket is a version 4 socket on 224.0.0.251; AAAA records are announced, heard, cached and
  resolved, but nothing is sent to or heard on ff02::fb (multicast-dns needs `ip` and `interface` for IPv6; here it is not done).
- **One interface view.** The group is joined on `INADDR_ANY`; there is no per-interface membership, no `interface` option,
  and no notice when interfaces come and go (multicast-dns's `update()` every 5 s and its `networkInterface` event).
- **No delays before responding** (RFC 6762 section 6: the 20-120 ms random delay for shared records and the aggregation of
  answers), **no tie-breaking of simultaneous probes** (8.2: two programs probing one name at the same moment both rename),
  **no duplicate-question or duplicate-answer suppression** (7.2, 7.3), **no truncated-query (TC) handling** (7.2), and the
  known-answer list of a query is not split over several packets when it would exceed a datagram.
- **No re-announcing** of records before their TTL runs out (the responder answers queries instead; Avahi does the same),
  and no reconfirmation of a record a browser doubts (10.4).
- **Instance names with a dot** ("Pi. dashboard") are refused: `std.net`'s DNS writer splits a name on dots and writes labels
  as raw bytes, so a dot inside a label cannot be written. Spaces and every other byte are fine.
- **Subtypes** (`_printer._sub._http._tcp`) and **HINFO** records are not understood specially (a HINFO record is kept as raw
  bytes by `dns_message`). **`_services._dns-sd._udp.local`** is answered by the responder but there is no `mdns.types()` that
  asks for it.
- **Legacy unicast answers** copy the asker's question but do not fall back to TCP for a large answer.
- **No wide-area DNS-SD** (RFC 6763 section 11, unicast DNS domains): everything is `.local`.

## License

Apache 2.0, see LICENSE. The port carries the notice of its source in NOTICE: multicast-dns, copyright (c) 2015 Mathias
Buus, MIT license.
