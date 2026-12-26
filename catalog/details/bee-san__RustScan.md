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
- 🦜 [Discord][discord]
- 🤸 [Usage][usage-1]

# 🔭 Why RustScan?

RustScan is a modern take on the port scanner. Sleek & fast. All while providing extensive extendability to you.

Not to mention RustScan uses Adaptive Learning to improve itself over time, making it the best port scanner for **you**.

## 🧋 Speed

![fast][speed-1]

Speed is guaranteed via RustScan. However, if you want to run a slow scan due to stealth, that is possible too.

Firstly, let's talk code.

We have tests that check to see if RustScan is significantly slower than the previous version. If it is, the continuous integration fails, and we can't commit code to master unless we make it faster.

[HyperFine][speed-2] is used to monitor RustScan's performance over time to answer the question, "Are we getting faster? Are we getting slower?".

Every pull request is reviewed by **one** person, but more often than not, **two** people review it. We test it manually and ensure the code doesn't negatively affect performance.

[Read more here][speed-3].

## ⚙️ Extensible

![scripts][extensible-1]

### _RustScan piping results into the custom Python script_

RustScan has a scripting engine that runs your scripts, in whatever language you feel comfortable with, on the ports it finds.

Want to take your found ports a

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

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tr>
    <td align="center"><a href="https://skerritt.blog"><img src="https://avatars3.githubusercontent.com/u/10378052?v=4" width="100px;" alt=""/><br /><sub><b>Bee</b></sub></a><br /><a href="#infra-beeskerritt" title="Infrastructure (Hosting, Build-Tools, etc)">🚇</a> <a href="https://github.com/RustScan/RustScan/commits?author=beeskerritt" title="Tests">⚠️</a> <a href="https://github.com/RustScan/RustScan/commits?author=beesan" title="Code">💻</a> <a href="#design-beeskerritt" title="Design">🎨</a></td>
    <td align="center"><a href="https://sakiir.ovh"><img src="https://avatars1.githubusercontent.com/u/9950578?v=4" width="100px;" alt=""/><br /><sub><b>SakiiR</b></sub></a><br /><a href="https://github.com/RustScan/RustScan/commits?author=SakiiR" title="Code">💻</a> <a href="https://github.com/RustScan/RustScan/issues?q=author%3ASakiiR" title="Bug reports">🐛</a></td>
    <td align="center"><a href="https://github.com/smackhack"><img src="https://avatars2.githubusercontent.com/u/48143394?v=4" width="100px;" alt=""/><br /><sub><b>smackhack</b></sub></a><br /><a href="#ideas-smackhack" title="Ideas, Planning, & Feedback">🤔</a> <a href="#example-smackhack" title="Examples">💡</a></td>
    <td align="center"><a href="http://bernardoamc.github.io/"><img src="https://avatars0.githubusercontent.com/u/428984?v=4" width="100px;" alt=""/><br /><sub><b>Bernardo Araujo</b></sub></a><br /><a href="https://github.com/RustScan/Ru
