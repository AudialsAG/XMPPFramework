# NWAsyncSocketObjC (vendored)

The Objective-C version of [NWAsyncSocket](https://github.com/dustturtle/NWAsyncSocket) (MIT license), copied from
`ObjC/NWAsyncSocketObjC/` at commit `e5b9532724a9937585671046dc19c8feaaa14884`. It is a `GCDAsyncSocket` built on
Network.framework (`nw_connection_t`) and replaces CocoaAsyncSocket here.

It is vendored because the NWAsyncSocket Swift package only exports its Swift class; its README says to copy these files
for Objective-C.

## Local changes

* `connection` and `listener` are strong references (they were `assign`, so nothing kept them alive).
* Events from an earlier connection (state changes, reads, writes, connect timeouts) are ignored once the socket has
  started a new one, so a late callback can't close a reconnected socket.
* A connection stuck in Network.framework's waiting state (refused, unreachable, TLS failure) fails like a BSD socket
  would, instead of waiting forever.
* TLS validates the server certificate by default (`allowInsecureTLS` is NO), against `tlsPeerName`, and a TLS connection
  is made by hostname instead of a pre-resolved IP address.
* Added `disableTLS`, `tlsPeerName` and `connectedAddress` (used by XMPPAutoTime).

STARTTLS (upgrading an open connection to TLS) is not supported: Network.framework has no API for it. XMPPStream uses
TLS from the start instead (XEP-0368 direct TLS, `oldSchoolSecureConnectWithTimeout:error:`).
