# Hash Length Extension (`hash-length-extension`)

**Category:** cryptography · **Difficulty:** hard · **Points:** 400

A secret-prefixed MD5 MAC is forgeable via length extension to reveal a path to the key.

## Run it

```bash
docker build -t sparflag/hash-length-extension .
# `deca-ai start hash-length-extension` (or the web UI) prints the docker run line with your
# SPARFLAG_SERVER + SPARFLAG_INSTANCE_TOKEN
```

## Recover the flag

The delivery blob is XOR-encrypted then base64-encoded. Discover the challenge key, then invert XOR+base64.

The plaintext flag is never written to disk or served — only the encoded delivery blob
is. When you have it:

```bash
deca-ai submit hash-length-extension 'sparflag{...}'
```

## Hints

- Use hashpump / a length-extension tool against the MAC.
- Forge a request that returns the XOR key.
