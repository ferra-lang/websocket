# Ferra WebSocket

RFC 6455 protocol helpers for [Ferra](https://github.com/ferra-lang/ferra).

Ferra WebSocket builds the opening handshake and encodes and decodes frames. It does no I/O itself: you send the handshake and then frames over your own `std::net::TcpStream` or `TcpListener`.

## Features

- `Sec-WebSocket-Accept` computation (SHA-1 + base64), verified against the RFC 6455 example.
- Client handshake request and server handshake response.
- Frame encoding and decoding with optional masking.
- 7-bit and 16-bit payload lengths.
- No external dependencies.

## Install

```sh
ferra add websocket
```

Packages are published through the [Ferra registry](https://github.com/ferra-lang/registry).

## Quick start

```ferra
fn main() {
    println!("{}", websocket::accept_key("dGhlIHNhbXBsZSBub25jZQ=="));
    // s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
}
```

Server handshake, then a text frame:

```ferra
let reply = websocket::handshake_response(&client_key);
stream.write_all_str(&reply)?;

let no_mask: Vec<u8> = Vec::new();
let wire = websocket::encode_frame(1, &payload, &no_mask); // opcode 1 = text
let frame = websocket::decode_frame(&wire)?;
```

## API overview

| Function | Description |
| --- | --- |
| `accept_key(client_key) -> String` | `Sec-WebSocket-Accept` value for a client key |
| `handshake_request(host, path, client_key) -> String` | Client upgrade request |
| `handshake_response(client_key) -> String` | Server `101 Switching Protocols` response |
| `encode_frame(opcode, payload, mask) -> Vec<u8>` | One final frame; masked when `mask` has 4 bytes |
| `decode_frame(data) -> Result<Frame, String>` | `Frame { opcode, payload, consumed }` |
| `sha1(data) -> Vec<u8>` | SHA-1 digest |
| `base64_encode(data) -> String` | Standard base64 |

## Build and test

```sh
ferra build
ferra test
```

Run the example:

```sh
cd examples/demo
ferra run
```

## Current scope

- Pure protocol helpers; transport, connection state, and close/ping handling are up to the caller.
- `decode_frame` rejects 64-bit payload lengths (`encode_frame` can still write them).
- `encode_frame` always sets FIN; fragmented messages are not assembled.
- No extensions or subprotocol negotiation.
- No `websockets` peer was installed on the build host, so interop is fixture-tested only, not live-tested.

## License

See [LICENSE](LICENSE).
