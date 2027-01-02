# bee-san/RustScan

🤖 The Modern Port Scanner 🤖

## installation

You can install RustScan's binary from our [releases page](https://github.com/RustScan/RustScan/releases).

We would prefer you to install with a package manager so it is tested and works for your system.

RustScan is in many repositories already. Install it with whatever tools you wish:

[![Packaging status](https://repology.org/badge/vertical-allrepos/rustscan.svg)](https://repology.org/project/rustscan/versions)

RustScan only officially supports Cargo installations, if you want to use that please install Rust and then `cargo install rustscan`

Example installations include:

MacOS:

```
  brew install rustscan
```

Arch:

```
  pacman -S rustscan
```

### Antivirus warnings

Some antivirus programs flag RustScan as a "hacktool", "riskware" or "potentially unwanted" program because it is a port scanner. See [Antivirus warnings](docs/antivirus-warnings.md) for how to check your download and report a false positive.

## features

- Scans all 65k ports in **3 seconds**.
- Full scripting engine support. Automatically pipe results into Nmap, or use our scripts (or write your own) to do whatever you want.
- Adaptive learning. RustScan improves the more you use it. No bloated machine learning here, just basic maths.
- The usuals you would expect. IPv6, CIDR, file input and more.
- Automatically pipes ports into Nmap.
- An MCP server, so an AI assistant can run scans. See [MCP server](docs/mcp.md).
- Starts with the hosts that are up, so dead addresses cost nothing. See [Finding the hosts that are up first](docs/host-discovery.md).
- Spots addresses that belong to a CDN or WAF and scans only ports 80 and 443 on them. See [Only 80 and 443 on CDN addresses](docs/cdn.md).
- Stops scanning a host that answers on every port, so a firewall cannot fill the results. See [Stop on a host that answers on every port](docs/open-port-limit.md).
- Shares one scan over several machines without them talking to each other. See [Split a scan over machines](docs/sharding.md).

## ‼️ Important Links

|         <!--Installation Guide-->          |          <!--Documentation-->          |       <!--Discord-->        |
| :----------------------------------------: | :------------------------------------: | :-------------------------: |
| :book: [Installation Guide][toc-install] | :books: [Documentation][links-table-2] | :parrot: [Discord][discord] |
|                                          | :penguin: [ARM Support](docs/arm-support.md) |                           |
|                                          | :floppy_disk: [Saving the Results](docs/saving-results.md) |                           |
|                                          | :page_facing_up: [Exporting Nmap Reports](docs/exporting-nmap-reports.md) |                           |
|                                          | :link: [Pipes: Targets In, Ports Out](docs/pipes.md) |                           |
|                                          | :scroll: [Scripting Guide](docs/scripting.md) |                           |
|                                          | :mag: [Nmap's NSE Scripts](docs/nse.md) |                           |
|                                          | :globe_with_meridians: [Scanning Through a Proxy](docs/proxies.md) |                           |
|                                          | :handshake: [SYN Scan](docs/syn-scan.md) |                           |
|                                          | :stopwatch: [Adaptive Timing](docs/adaptive-timing.md) |                           |
|                                          | :desktop_computer: [Interactive Mode](docs/interactive-mode.md) |                           |
|                                          | :robot: [MCP Server](docs/mcp.md) |                           |
|                                          | :shield: [CDN Addresses](docs/cdn.md) |                           |
|                                          | :octagonal_sign: [Open-Port Limit](docs/open-port-limit.md) |                           |
|                                          | :scissors: [Split a Scan](docs/sharding.md) |                           |

## 🙋 Table of Contents

- 📖 [Installation Guide][toc-install]
- 🐋 [Docker Usage][toc-docker-usage]
- 🐧 [ARM Support](docs/arm-support.md)
- 💾 [Saving the Results](docs/saving-results.md)
- 📄 [Exporting Nmap Reports](docs/exporting-nmap-reports.md)
- 🤝 [SYN Scan](docs/syn-scan.md)
- ⏱️ [Adaptive Timing](docs/adaptive-timing.md)
- 🖥️ [Interactive Mode](docs/interactive-mode.md)
- 🤖 [MCP Server](docs/mcp.md)
- 🌐 [Scanning Through a Proxy](docs/proxies.md)
- 🛡️ [Only 80 and 443 on CDN addresses](docs/cdn.md)
- 🛑 [Stop on a host that answers on every port](docs/open-port-limit.md)
- ✂️ [Split a scan over machines](docs/sharding.md)
- 🦜 [Discord][discord]
- 🤸 [Usage][usage-1]

# 🔭 Why RustScan?

RustScan is a modern take on the port scanner. Sleek & fast. All while providing extensive extendability to you.


## tools

We have 2 usage guides. [Basic Usage][usage-1] and [Things you may want to do][usage-2].

We also have documentation about our config file [here][config-file-here].

## Choosing ports

RustScan scans every port by default. Use `-p` to name ports, ranges of ports, or both:

```console
rustscan -a 127.0.0.1 -p 1-22,661-669,8888
```

`-e` takes the same format and leaves those ports out. Ports go from 1 to 65535, and a port named twice is scanned once. `-r` accepts this format too, but can't be combined with `-p`.

In the config file, write `range = "1-22,661-669,8888"`. `ports` (the list used by `--top`) and `exclude_ports` take the same text, or a list such as `[80, 443, "8000-8090"]`.

## Finding the hosts that are up first

On a big network most addresses are not switched on. `--host-discovery` probes
each address first (ICMP echo where the system allows it, and TCP connections
to `22`, `80` and `443`, or the ports you name with `--discovery-ports`) and
scans only the hosts that answer. It is off by default: a host behind a firewall
can look dead. `--list-hosts` only prints the hosts that answer.

```console
rustscan -a 10.0.0.0/16 --host-discovery
```

See [Finding the hosts that are up first](docs/host-discovery.md) for how it
decides, the hosts it skipped, and when it does not help.

## Only 80 and 443 on CDN addresses

A host behind Cloudflare, Fastly or CloudFront answers on the CDN's ports, not
its own. `--cdn-http-only` recognises those addresses from the ranges the
providers publish and scans only ports 80 and 443 on them; `--list-cdn` only
says which CDN or WAF an address belongs to:

```console
rustscan -a hosts.txt --cdn-http-only
rustscan -a hosts.txt --list-cdn
```

See [Only 80 and 443 on CDN addresses](docs/cdn.md) for which ranges count,
what happens when you name ports, and how to add your own ranges.

## Split a scan over machines

`--shard INDEX/TOTAL` scans one shard of a scan. Several machines run the same
command with different shards and their results together cover every address
and port once:

```console
rustscan -a 192.168.1.0/24 --output-json shard-1.jsonl --shard 1/4
```

See [Split a scan over machines](docs/sharding.md) for what is split, how a
shard is worked out, and how to join the results.

## Using RustScan with other programs

RustScan reads targets from a pipe, one per line, and `--host-port` prints each open port as `host:port` for the next program:

```console
cat hosts.txt | rustscan --host-port -p 80,443 | httpx
```

See [RustScan between other programs](docs/pipes.md) for the format of the list and what is printed for host names.

## Saving the results

RustScan writes the ports it finds as JSON, CSV, or XML for programs that read Nmap's files:

```console
rustscan -a 192.168.0.0/24 --output-json scan.jsonl --output-csv scan.csv --output-xml scan.xml
```

See [Saving the results](docs/saving-results.md) for the fields and for printing them instead.

## MCP server

`rustscan-mcp` is a [Model Context Protocol](https://modelcontextprotocol.io) server, so an AI assistant can run RustScan for you. It is not part of the normal build. Build it with the feature `mcp`:

```sh
cargo install rustscan --features mcp
```

Then add it to your MCP client's configuration:

```json
{
  "mcpServers": {
    "rustscan": {
      "command": "rustscan-mcp"
    }
  }
}
```

Its tools are `scan` (hosts, ports and the usual RustScan options), `list_scripts` (the scripts the scripting engine knows) and `version`. See [MCP server](docs/mcp.md) for the tools, their limits and examples.

# 🎪 Community

[Contributing][community-1] Read this to learn how.

## Contributors ✨

<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->

[![All Contributors](https://img.shields.io/badge/all_contributors-26-orange.svg?style=flat-square)](#contributors-)

<!-- ALL-CONTRIBUTORS-BADGE:END -->

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONT
