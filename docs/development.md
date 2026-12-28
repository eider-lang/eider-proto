# Developing eider-proto

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then run every test against its .out file
```

## Tests

`tests/proto_test` (wire primitives, every field kind, merging, unknown fields, malformed input), `tests/parser_test`, `tests/session_test` (the session services: filesync, auth, secrets, sshforward, upload, exporter and fsutil's wire types), `tests/buildkit_test` (types generated from BuildKit's `control.proto` and what it imports, in `tests/buildkit/`), and **`tests/golden_test`**: 498 random instances of BuildKit's control, ops, policy, worker and status messages written by Google's protobuf for Python (`tests/golden/python.txt`) decode and re-encode without losing a byte; `tests/golden.sh` has the reference parser read what Eider wrote and compare it with the originals (498 of 498 equal).

**`tests/derive_test`**: a derived registry is the hand-built one field for field, and writes the same bytes. **`tests/protojson_test`**: ProtoJSON for derived records (what is written, read and refused, the options, enum names, `Any`, the time types). **`tests/proto2_test`**: `required`, closed enums, defaults and groups, by hand, derived, and from the descriptor of the suite's proto2 test message.

### Conformance

**The official runner.** protobuf's `conformance_test_runner` (built from protobuf v29.3) against `examples/conformance/testee.ei`, with `--enforce_recommended` and no list of expected failures: **2675 of 2675 tests pass**, the required and the recommended ones, for `TestAllTypesProto3` and `TestAllTypesProto2`, binary and JSON, input and output (1368 requests with binary input and binary output, 617 with binary input and JSON output, 250 with JSON input and binary output, 440 with JSON input and JSON output). The testee has the two messages from their descriptors (`proto/reflect`). The runner's text format tests (414) and its editions messages are answered `skipped`. `sh tests/runner.sh` builds the testee and runs the runner when it is installed (`CONFORMANCE_TEST_RUNNER`; protobuf has no binary release of it, it is the cmake target `conformance_test_runner` with `-Dprotobuf_BUILD_CONFORMANCE=ON`), `skip` otherwise.

`tests/conformance/runner.txt` is every request of that run with the response the runner accepted. `examples/conformance/tests/replay_test` replays it without the runner: each request must get the recorded response again, and the proto3 requests also go through the generated record type (1129 messages equal, 282 refused as the runner expects, 2 that a record cannot hold).

**The reference implementation for Go.** `tests/conformance_test` holds the wire format to the conformance suite's proto3 test message, `TestAllTypesProto3` (generated into `tests/conformance/` from the descriptor that Google's protobuf for Go carries), on 1970 inputs: 1555 valid ones and 415 that must be refused. The cases follow the categories of the official runner's binary cases: valid data for every scalar type as a singular, repeated (packed, unpacked and mixed input), map and oneof field, the last value winning, merging of message fields, the well-known types as messages, unknown fields of every wire type (groups too), premature end of input at every point, illegal tags, varints, lengths and groups, invalid UTF-8, and 60 random messages. Every input goes through `decode_value`/`encode_value` and through the generated record type.

What each input must do is decided by the reference implementation, not by this library: `tests/conformance.sh` (needs `go`; `skip` without) has protobuf-go generate the cases, say which are valid, and read every re-encoding Eider writes, which must parse to a message equal to its own parse of the input, unknown fields included. `tests/conformance/proto3.txt` is the result as last recorded and verified, so the test runs without Go. With Go, `tests/conformance.sh` also checks ProtoJSON on the 1555 valid inputs, both ways: protobuf-go's `protojson` reads the JSON Eider writes, and Eider reads the JSON it writes (1546 messages; 9 more have no JSON form for either, a `FieldMask` path that is no field path). This part is not recorded.

What is not covered is in [reference.md](reference.md#limits).
