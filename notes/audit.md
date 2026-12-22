## v0.24.0 — 2026-12-22

## v0.24.0

### Schema Changes
*   Added `krateo.request.client_address` to the audit schema (#62). This field records the client's IP address only when a trusted edge in front of the writer vouches for it. Absence indicates the address was not established. The value is never populated from headers writable by the client.
*   Introduced the `canonical_ip_address` format. `NormalizeClientAddress` emits IPv4-mapped IPv6 addresses as plain IPv4 and uses netip's short form for IPv6.
*   Clarified `source_ips` documentation: the last entry represents the TCP peer (which may be a proxy), while earlier entries are claims.

### Documentation and Tests
*   Updated API, log, usage, and schema documentation.
*   Added differential tests to verify backward compatibility with v0.23.0 records lacking the new key.


