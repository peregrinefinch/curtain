# Curtain

[![Package Version](https://img.shields.io/hexpm/v/curtain?style=for-the-badge&color=75618E)](https://hex.pm/packages/curtain)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fcurtain.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://curtain.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/peregrinefinch/curtain/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/peregrinefinch/curtain/actions/workflows/test.yml)

A polling file watcher for Pooka. Curtain looks at the folders you name,
compares what it finds with the last look, and reports created, modified
and deleted files once a burst of changes has settled. It works the same
on every system, including network drives.

## Installation

```sh
pooka add curtain
```

## Usage

```pooka
module main

import curtain.{Folder}
import pooka/io
import pooka/otp
import pooka/string

main() {
  let watcher = curtain.start(
    [Folder("src", True, [".pooka"])],
    curtain.defaults(),
    fn(changes) { io.println("Changed: " + string.join(curtain.all(changes), ", ")) }
  )
  otp.sleep(1000)
  curtain.stop(watcher)
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
