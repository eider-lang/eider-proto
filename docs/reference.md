# eider-proto: reference

The [README](../README.md) has the introduction and complete examples; how it is tested is in [development.md](development.md).

## Modules

- **`proto`**: the wire format as a `std/serialization` format. Varints and zigzag, fixed32/64, length-delimited fields, packed repeated fields, maps, oneofs, enums, nested messages; **unknown fields are kept** through a decode and an encode. A type that is `@[derive(Serialize, Deserialize)]` goes to bytes with `proto.encode(registry, "pkg.Message", x)` and back with `proto.decode[T](registry, "pkg.Message", bytes)`. Limits on nesting, size and elements; malformed input is an `Err` that says where.
- **`@[derive(Schema)]`** (in `proto`): a record describes its own message, with no `.proto` file and no hand-built registry. `@[proto(name = "demo.Person")]` on the type, `@[proto(tag = 1)]` on a field (also `kind = "sint64"` and the like, `key` for a map's key type, `unpacked`); `proto.schema[Person]()` is the registry, `proto.marshal(reg, x)` and `proto.unmarshal[Person](reg, bytes)` write and read it. Nested records, `Option`, `List`, `Map[String, V]`, `Box` (a type that contains itself) and oneofs (an `Option` of an enum whose variants have tags).
- **`proto/protojson`**: ProtoJSON, the canonical JSON form, for the same messages: `protojson.marshal(reg, x)` and `protojson.unmarshal[Person](reg, text)` for a derived record, `protojson.encode(reg, extra, "pkg.Message", x)` / `decode` for any message, `from_wire` / `to_wire` without a type. lowerCamelCase keys (both forms are read), 64-bit integers as strings, base64 `bytes` (URL-safe and unpadded are read), enum names (numbers are read), `NaN` and `Infinity`, defaults left out, `null`, oneofs, maps with any key type, and the well-known types' own forms: `Timestamp`, `Duration`, `FieldMask`, the wrappers, `Struct`, `Value`, `ListValue`, `NullValue`, `Empty`, and `Any` (the registry is the type registry). Options: `emit_defaults`, `proto_names`, `enum_numbers`, `ignore_unknown`. Its JSON reader and writer are its own.
- **`proto.Extra`** (in `proto`): what a schema says that a `Registry` does not hold, next to it: enums with the names of their values, a field's enum type and JSON name, and proto2's `required`, closed enums and declared defaults. `proto.encode_ex` / `decode_ex` apply the proto2 rules (a missing required field is an `Err`; a number that a closed enum does not have stays in `unknown_fields`; a default is read for an absent field); groups are a field kind of the registry (`proto.GROUP`, `group_field`). For a derived record: `@[proto(required)]`, `@[proto(json = "name")]`, `@[proto(enum_type = "pkg.Enum")]`, `kind = "group"`, with `proto.add_extra[T]` and `proto.add_enum_type[E]`.
- **`proto/reflect`**: a schema from descriptors (serialized `FileDescriptorProto`s, proto2 or proto3): the `Extra` of a generated module (`reflect.extra_of(descs)`, from its `add_descs`), or the registry too, for messages without Eider types (`reflect.load`, `add_file`, `add_well_known`; extensions are fields named `[pkg.name]`).
- **`proto/parser`**: a `.proto` parser (proto3, and the proto2 syntax found in imported files): messages, nested types, `map`, `oneof`, `optional`, enums, `service`/`rpc` with streaming, `reserved`, options. gogoproto and every other option are tolerated.
- **`proto/gen`**: writes Eider modules from parsed files: record types with `@[derive(Serialize, Deserialize)]`, enums, oneof enums, the `Registry` of the schema, recursive messages (the field that closes a cycle is a `Box`; Eider 0.7.11), `encode_<msg>` / `decode_<msg>`. `proto/wkt` has `Any`, `Timestamp`, `Duration`, `Empty`, `FieldMask`, the wrappers, and `Struct`, `Value` and `ListValue`.
- **`examples/protoc/protoc_eider.ei`**: the command line: `eider run examples/protoc/protoc_eider.ei <out dir> <include dir> <strip prefix|-> <package prefix|-> <root.proto>...`.

How proto3 maps to Eider types is in the header of `proto.ei` and `gen.ei` (enum fields are `i32`, `float` is `f64`, a map is `Map[String, V]` with integer keys as text, a singular message is an `Option`).

## Limits

What is not covered:

- The text format, and editions (a descriptor of a file that uses editions is refused by `proto/reflect`).
- proto2 in the parser and the generator: `proto/parser` refuses a `group` and does not keep `required`, `[default = ...]` or `extend`, so there are no generated record types for such messages. Their schema comes from descriptors (`proto/reflect`) or is written by hand or derived, and the wire and JSON rules apply to it. An absent field with presence is `None`; its declared default is `proto.default_value`, not a value of the record. Extensions exist only in a registry read from descriptors; MessageSet is not implemented.
- ProtoJSON needs an `Extra` for enum names and `NullValue` (without one an enum is its number), and a oneof's member of a derived record is keyed by its variant's name. An unknown number of a `NullValue` is written as `null`, as protobuf-go does. JSON nesting is limited to 100 levels (`Options.max_depth`).
- A `string` that contains U+0000 is valid protobuf, and an Eider `String` cannot hold one: `decode[T]` into a record is an `Err` for such a message (17 of the valid inputs), `decode_value` reads it.
- Message nesting is limited to 64 levels by default (`Limits.max_depth`); the reference allows 10000.

Used by: eider-rpc (gRPC and Connect, `rpc/grpc`).
