# sha256

SHA-256 for [Faun](https://github.com/faun-lang/faun), as FIPS 180-4
gives it: the 32-byte digest of a message, computed for the whole message
at once or a piece at a time.

```ruby
import sha256 {Sha256, sha256}

# A whole message at once, as 64 hex digits.
expect sha256("abc".to_utf8()).to_hex() ==
  "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"

# The same message in pieces. A hasher is a value, so a shared prefix is
# hashed once.
prefix = Sha256.empty.update("ab".to_utf8())
expect prefix.update("c".to_utf8()).digest() == sha256("abc".to_utf8())
expect prefix.update("d".to_utf8()).digest() == sha256("abd".to_utf8())

# Digests compare by their bytes and can key a `Map` or a `Set`.
expect Set.of_list([sha256("abc".to_utf8()), sha256("abc".to_utf8())]).len() == 1
```

The API and its `expect` examples are in [`src/sha256.fn`](src/sha256.fn).
The library also checks FIPS 180-4's 448-bit and 896-bit messages, and the
check workflow hashes the standard's last message, a million a's, with the
examples built, and inputs of lengths either side of a block against
`sha256sum`.

## How to add to your project

Each [release](https://github.com/faun-lang/sha256/releases)'s notes give
the line to add to your package's `uses`.

## Releasing

Push a version tag. The release workflow tests the library, bundles it,
publishes the bundle on the tag's release, and publishes the documentation
that `faun docs` writes to GitHub Pages, at
https://faun-lang.github.io/sha256/.

Versions follow semver as Faun reads it for 0.x: a breaking change bumps
the minor version, anything else (a new function, a fix, a documentation
change) the patch version. Agents tag patch releases themselves when a merge
changes what users see; the minor version and 1.0 are the owner's decision.

## When to use it

SHA-256 is a cryptographic hash: no one knows how to find two messages
with one digest, nor a message for a given digest. So a digest names its
message, and can stand in for it where the message is too large to keep
or compare:

- checking a download against the digest its site publishes;
- storing a file under its digest, so two copies are stored once;
- keying a cache by what an entry was built from.

It is not what to use for:

- **passwords.** SHA-256 is fast, so a guess costs an attacker little.
  A password hash, such as Argon2, is slow on purpose.
- **signing.** A digest proves a message unchanged only where the digest
  itself comes from someone trusted. A message and its digest sent
  together can both be changed. HMAC or a signature prevents that.
- **checking for accidents only.** CRC-32, in the
  [crc library](https://github.com/faun-lang/faun/tree/main/examples/libraries/crc), is far cheaper and catches every short
  burst of errors. Use it where no one is trying to fool the check.

MD5, in the [md5 library](https://github.com/faun-lang/md5), is broken: two messages
with one MD5 digest can be found in seconds. Where a format leaves the
choice open, use SHA-256.

## Decisions

- **A hasher is a value.** Taking in bytes returns a new hasher and
  leaves the old one unchanged, so two messages that share a prefix can
  share the hasher that took it. Reading the digest changes nothing, so
  more bytes may follow.
- **A hasher keeps at most 63 bytes besides its state,** so a message of
  any size is hashed a piece at a time without storing it all.
- **`Digest` is a type of its own.** Only hashing builds one, so a digest
  is never the wrong length nor mistaken for other bytes. It prints as
  the 64 lowercase hex digits `sha256sum` prints.
- **The names follow the [crc library](https://github.com/faun-lang/faun/tree/main/examples/libraries/crc)'s** and Faun's
  [naming](https://github.com/faun-lang/faun/blob/main/docs/language/forms/naming.md). Otherwise they follow
  Rust's [`sha2`](https://docs.rs/sha2), with two differences.
- **`digest`, not `finalize`.** Taking a hasher's digest finishes
  nothing, so the name says what it returns, as the md5 library's
  `digest` does.
- **`digest`, not `value`.** The crc library's checksums return a bare
  `U32`, its `value`. A SHA-256 returns a `Digest`, so the method is
  named for it.

## Speed

The library is written as FIPS 180-4 teaches the algorithm: each block
split into 16 words, grown to 64, and mixed by 64 rounds into eight words
of state.

## Examples

[`examples/basic.fn`](examples/basic.fn) prints the digest of its
standard input, as `sha256sum` does:

```sh
printf abc | faun run examples/basic.fn
```

[`examples/stream.fn`](examples/stream.fn) prints the same, reading its
input 64 KiB at a time, so a file of any size is hashed without storing
it all:

```sh
faun build --output=sha256 examples/stream.fn
./sha256 < big.iso
```

[`examples/verify.fn`](examples/verify.fn) checks its input against a
published digest, as `sha256sum --check` does, printing `OK` and
finishing with status 0, or `FAILED` with status 1:

```sh
faun run examples/verify.fn ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad < message
```
