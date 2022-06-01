Firstly, you must patch client following this [guide](https://github.com/ReversedCell/ScDocumentation/wiki/Encryption-Setup)
<br>
Here's protocol of supercell's encryption.

1. Client sends `10100 (ClientHelloMessage)`
2. Server reads and checks `Key Version` and `Protocol` from `10100`
3. Server sends `20100 (ServerHelloMessage)` that contains `Session Token` (random 24-bytes)
4. Client ~~generates its secret key~~ takes our known `secretkey` from `randombytes()`
5. Client generates `snonce` using _inlined_ `randombytes()` in `Messaging::sendPepperLogin`
6. Client builds `client public key` using `crypto_scalarmult_base` with `secretkey`
7. Client builds `nonce` using `blake2b` with `client public key` and `server public key`
8. Client encrypts `10101 (LoginMessage)` using `crypto_box` with `nonce`, `server public key`, `secretkey`
9. `10101` Encrypted payload is prefixed by unencrypted `client public key`
10. Server decrypts `10101` and reads `Session Token` and `snonce` from it
11. Server generates `rnonce (random 24 bytes)` and `shared_key (random 32 bytes)`
12. Server builds `nonce` using `blake2b` with `snonce`, `client public key`, 'server public key'
13. Server encrypts `20104` (or `20103`) (puts `rnonce` and `shared_key` to payload) using `crypto_box` with `nonce`, `server public key`, `client secretkey` (we use pair of server public and client secret since we don't know the `server secretkey`)
14. Client reads `rnonce` and `shared_key` from `20104`

All client->server messages will be encrypted using `crypto_secretbox` with `shared_key` and `snonce+2`
<br>
All server->client messages will be encrypted using `crypto_secretbox` with `shared_key` and `rnonce+2`

(RNonce and SNonce must be incremented by 2 every message)