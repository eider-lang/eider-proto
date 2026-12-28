# eider-proto

**Protocol Buffers for [Eider](https://github.com/eider-lang/eider-lang) programs: binary messages and their JSON form, from `.proto` files or from your own types.**

[Reference](docs/reference.md) · [Development and conformance](docs/development.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. It has had no outside security audit.
> The code generator is for proto3: proto2 messages work only with a schema from descriptors or written in Eider. The text format and
> editions are missing ([Limits](#limits)).

- **No `.proto` file needed.** `@[derive(Schema)]` makes a record describe its own message.
- **Or start from `.proto` files.** The generator writes Eider modules with records, enums and the functions that encode and decode them.
- **Checked against the official suite.** 2675 of 2675 tests of protobuf's conformance runner (v29.3) pass, binary and JSON, proto3 and
  proto2. The text format and editions tests are skipped ([details](docs/development.md#conformance)).
- **Unknown fields are kept.** A message from a newer program passes through an older one unchanged.
- **Bad input is an error.** Malformed bytes give an `Err` that says where, and nesting, size and element counts have limits.
- **No capabilities and no dependencies.** The library is pure Eider, with no HTTP and no RPC in it.

## Get started

You need [Eider](https://github.com/eider-lang/eider-lang#get-started) 0.11. In a project (`eider new app` makes one):

```sh
eider add proto --git https://github.com/eider-lang/eider-proto.git --version 0.11.1
```

The package uses nothing, so it needs no grants in `eider.toml`. Then `import proto`, and `import proto.protojson` for JSON.

## Examples

### A message from your own type

```rust
import std.serialization
import std.utf8
import proto
import proto.protojson

@[derive(Serialize, Deserialize, Schema), proto(name = "demo.Person")]
type Person = {
    @[proto(tag = 1)] name: String,
    @[proto(tag = 2)] id: u64,
    @[proto(tag = 3)] emails: List[String],
}

fn main() uses io {
    let reg = proto.schema[Person]()
    let ada = Person(String.from("Ada"), 42, List[String.from("ada@example.com")])

    let bytes = proto.marshal(reg, ada).unwrap()
    print("{bytes.len()} bytes on the wire")
    match proto.unmarshal[Person](reg, bytes) {
        Ok(p) => print("read back {p.name}, id {p.id}")
        Err(e) => print(utf8.lossy(serialization.error_text(e)))
    }

    print(utf8.lossy(protojson.marshal(reg, ada).unwrap()))
}
```

```text
24 bytes on the wire
read back Ada, id 42
{"name":"Ada","id":"42","emails":["ada@example.com"]}
```

### A message from a `.proto` file

`protos/person.proto`:

```proto
syntax = "proto3";
package demo;

message Person {
  string name = 1;
  uint64 id = 2;
  repeated string emails = 3;
}
```

The generator is a program in this repository. Run it from a clone, with the output directory, the include directory, a prefix to strip
from import paths and a package prefix (`-` for none), and the files:

```sh
eider run examples/protoc/protoc_eider.ei ../app ../app/protos - - person.proto
```

It writes `person.ei`, which your program imports:

```rust
import std.serialization
import std.utf8
import app.person

fn main() uses io {
    let reg = person.registry()
    let grace = person.Person(String.from("Grace"), 7, List[], serialization.Bytes(List[]))
    let bytes = person.encode_person(reg, grace).unwrap()
    match person.decode_person(reg, bytes) {
        Ok(p) => print("{p.name} has {p.emails.len()} emails")
        Err(e) => print(utf8.lossy(serialization.error_text(e)))
    }
}
```

```text
Grace has 0 emails
```

## What is in the box

| Module | What it does |
|---|---|
| `proto` | The wire format, `@[derive(Schema)]`, registries, and the proto2 rules (`proto.Extra`) |
| `proto.protojson` | ProtoJSON, with the well-known types' own forms |
| `proto.reflect` | A schema from descriptors, for messages without Eider types |
| `proto.parser`, `proto.gen` | A `.proto` parser, and the generator of Eider modules |
| `proto.wkt` | `Any`, `Timestamp`, `Duration`, `Struct` and the other well-known types |

The [reference](docs/reference.md) describes each module. For gRPC and Connect, see [eider-rpc](https://github.com/eider-lang/eider-rpc), which is built on this library.

## Limits

- No text format and no editions.
- The parser and the generator don't cover proto2: a `group` is refused, and `required`, `[default = ...]` and `extend` are not kept.
- MessageSet is not implemented, and extensions exist only in a registry read from descriptors.
- A `string` that contains U+0000 is valid protobuf, but decoding it into a record is an `Err`. `decode_value` reads it.
- Messages nest at most 64 levels by default, and JSON at most 100.

The [full list](docs/reference.md#limits) has the details.

## Development

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then run the tests
```

The tests that compare with other implementations are skipped when those are not installed. [docs/development.md](docs/development.md) describes
every test and how the conformance results were made.

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
Material from other projects, such as test data and code generated from their definitions,
stays under its own licence.
