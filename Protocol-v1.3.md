## Warning
WARNING: This protocol specification is still a draft!

# Changelog
Compared to v1.2, changes include
* IPv6 support
* Shorter endpoint names for to save bandwidth

# Specification
The master-server provides a HTTP API for clients and servers.
Every endpoint uses the GET method, which clearly does not follow REST principles.

The specification is presented as a list of GET endpoints with GET parameters and response lines, which are mandatory unless otherwise stated.

* `/c` client cube-compatible file
  * parameters (all *optional*)
    * `v` include to omit version number
    * `l` include to omit server list
    * `build_defs` (uint8) describing the client's build environment according to its ACR implementation
    * `guid32` a 32-bit unsigned integer (*deprecated*)
  * response lines
    * `masterserver_flags [flags]`
      * `flags` (uint16) is the OR result of:
        * Group A (bit 0-1)
          * 0 - client IP not listed
          * 1 - Whitelisted IP
          * 2 - Blacklisted IP: Banned
          * 3 - Blacklisted IP: Muted
        * Group B (bits 2-7)
          * 0 - these bits are reserved (flags & 0xFC must be 0)
    * `current_version [version]` with the ACR latest version number (uint32, unless `v` is sent)
    * `addserver [ip] [port] [weight]` multiple times (unless `l` is sent)
      * `ip` RFC-compliant IPv4 or IPv6 address (string)
      * `port` UDP port number &ne; 65535 (uint16, *optional*, default 28770)
      * `weight` (int32, *optional*, default 0)
* `/r` - server register
  * parameters
    * `p` server port number (*optional*, default 28770)
    * `v` protocol version number (uint32)
    * `guid32` a 32-bit unsigned integer (*deprecated*)
  * response line
    * a socket check should (this is not required) be performed:
      1. Send 1 non-NULL byte
      2. Receive at least 1 byte back
    * a human-readable response not starting with the control character `*` must be returned
* `/a` server connect auth check
  * TBA
* `/v` server verify auth
  * TBA