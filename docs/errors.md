# Errors

Every failure of kind `"proxmox"` is a `proxmox.ProxmoxError`, with a
message that starts with `proxmox:` and names the request, and a `status`
field:

- a refused request has the HTTP status the API answered:
  `proxmox: POST /nodes/pve1/qemu/101/status/start: HTTP 500: VM 101 already running`.
  The reason is Proxmox's own. A parameter check adds each parameter's
  complaint in brackets.
- status 0 means the deck raised the error itself, with no HTTP status to
  report. Most are local checks, final whatever you repeat: input it
  refuses (an empty host, an address with a login in it, plain `http://` to another machine, a malformed token id, UPID, disk size or volume
  id, an API path that could leave the host), a lookup that found nothing
  (`guest($c, 9999)`: `proxmox: no guest 9999`; `guestByName` with no match
  or several), `waitTask` running out of time, an expired ticket in
  `fresh`. The others are a 2xx reply it cannot use (not JSON or
  not UTF-8, a number past 64 bits, a login without a ticket, no task id) and an `http` failure of a kind other than
  the generic ones below (a malformed HTTP reply, say).

Status 0 is not a network failure, and not a sign to retry: a host that
cannot be reached is kind `"net"` (below), never a `ProxmoxError`.

```jennifer
try {
    proxmox.start($c, proxmox.guest($c, 101));
} catch (e) {
    if ($e.kind == "proxmox" and $e.status == 401) {
        io.printf("log in again\n");
    } else {
        io.printf("%s\n", $e.message);
    }
}
```

A reply over its size cap, or a JSON reply nested past the decoder's cap, is
kind `"limit"` instead (a plain `Error`); a reply that does not come within
the timeout is kind `"timeout"`, a connection closed mid-reply kind
`"closed"`, and a cancelled task kind `"cancelled"`. A host
that cannot be reached (refused, reset, unreachable, no DNS answer, a failed
TLS handshake, closed before any reply) throws the `net.NetError` (kind
`"net"`) that `http` raised, unchanged: its `reason`, `op`, `sent` and
`replied` fields tell what happened, and a request that was not `sent` never
reached the host.

Writes are never retried. `withRetries` retries only GETs answered 429 or 5xx.
