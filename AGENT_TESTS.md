# Tests

The test suite lives alongside the library source in the repository root and uses Go's standard `testing` package together with `github.com/stretchr/testify/assert`. There are two test files, both in `package marcel`:

- `mime_test.go` contains `TestMime`, which builds a slice of `Email` values covering attachments, text-only, HTML-only, combined text/HTML, rich HTML, and non-ASCII or very long subject lines. For each email it calls `ToMIME()` and verifies the output can be parsed by `net/mail.ReadMessage`.
- `json_test.go` contains `TestJSONMarshalAndUnmarshal`, which marshals an `Email` (including an attachment) to JSON, unmarshals it back, and checks that the attachment data round-trips correctly.

Run the full test suite from the repository root with:

```sh
go test ./...
```

or, to run a single test:

```sh
go test -run TestMime ./...
```
