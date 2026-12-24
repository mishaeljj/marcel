# Project Structure

- `mime.go`: Defines the core `Email` and `Attachment` types and builds raw MIME messages. `Email.WriteMime` and `Email.ToMIME` construct a nested `multipart/mixed` → `multipart/related` → `multipart/alternative` message, with quoted-printable text/HTML parts and base64 attachments. Also includes helpers for nested multipart boundaries, ASCII checks, RFC 2047 header encoding, and chunking.
- `json.go`: Adds `MarshalJSON` and `UnmarshalJSON` methods for `Attachment`, serialising the reader contents under `content_type`, `data` (base64), and `filename` JSON fields.
- `mime_test.go`: Tests MIME message generation and helper functions.
- `json_test.go`: Tests JSON serialisation/deserialisation of attachments.
- `example/`: Example program showing library usage.
- `go.mod` / `go.sum`: Go module definitions and dependencies.
