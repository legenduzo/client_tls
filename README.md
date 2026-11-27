Client TLS - TLS 1.2/1.3.
Post-quantum secure, zero heap allocation, zero IO, Zig 0.17.1.
Clear separation of concern between Handshake and Session
Also features a thoughtful, well-documented user-facing API
and no external dependencies other than Zig.

Copyright 2026 - Precious Aleaji.
This program is licence-pending,
do not use without author's permission.

Restructures std.crypto.tls.Client into a state machine.

All IO, and memory ownership are delegated to the caller
while this module performs cryptographic computation,
making it participate optimally in blocking, non-blocking, and
multi-threaded IO implementations.

Structs and functions that can be reproduced from tls.Client.zig verbatim
e.g KeyShare, CertificatePublicKey, logSecrets, and other helpers are reproduced verbatim

Typical usage:
```zig
// Initialize the Handshake
const hs = try Handshake.init(options);

// Send the ClientHello that init() builds.
ring.send(id, fd, hs.readPendingOutput(), 0);

// Drive the handshake until complete.
const n = @as(u32, @intCast(cqe.res);
switch (hs.feed(buf[0..n])) {
  .needs_more_data => // Get more data from the network,
  .has_output => // Call hs.readPendingOutput() and send;
  .complete => |hs_complete| // send fin_msg alongside HTTP VERB then swith to Session
  .err => |e| // Call hs.close(e),
}

// Initialize Session
const session = Session.init(hs_complete.app_cipher,
hs.tls_version,
hs.read_seq,
hs.write_seq,
true ) // allow_truncation_attacks. http content length enables this

// Parse post_handshake_data first
// Drive Session until complete
switch (session.feed(buf[0..len], &plain)) {
  .text_len => |n| if (n > 0) // use decrypted data
  .key_update => |n| if (n > 0) // use decrypted data
    call session.acknowledgeKeyUpdate()
  .closed => |n| if (n > 0) // use decrypted data
    call session.close(Desctiption.close_notify, &close_buf)
  .err => |desc| // call session.close(desc, &err_buf)
```
