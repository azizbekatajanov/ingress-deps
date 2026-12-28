# ingress-deps

Reproducible builds of the VPN clients that [Ingress](https://github.com/azizbekatajanov/ingress) installs for its users, so nobody needs Homebrew or a distro package:

| Tool | Version | Used for |
|---|---|---|
| [openconnect](https://www.infradead.org/openconnect/) | 9.21 + [`patches/openconnect`](patches/openconnect) | GlobalProtect |
| [openfortivpn](https://github.com/adrienverge/openfortivpn) | 1.20.5 (1.21+ is broken on macOS Sonoma+, [#1165](https://github.com/adrienverge/openfortivpn/issues/1165)) | Fortinet SSL-VPN |
| [sstp-client](https://gitlab.com/sstp-project/sstp-client) (`sstpc`) | 1.0.20 + [`patches/sstp-client`](patches/sstp-client) | Microsoft SSTP |
| [strongSwan](https://www.strongswan.org/) (`charon`, `swanctl`) | 6.2.0 + [`patches/strongswan`](patches/strongswan) | FortiGate IPsec (IKEv1 Aggressive, PSK + XAuth); macOS only so far |

Targets: macOS arm64 and x86_64 (12.0+), Linux amd64 (fully static, musl).

Every input is pinned by version and sha256 in [`versions.env`](versions.env).

## Patches

- `0001-GlobalProtect-send-empty-passwd-alongside-alt-secret.patch`: [openconnect!656](https://gitlab.com/openconnect/openconnect/-/merge_requests/656) (fixes [#859](https://gitlab.com/openconnect/openconnect/-/issues/859)). When logging in with a SAML cookie (`--usergroup=portal:prelogin-cookie`), some gateways reject the request unless an empty `passwd` field is sent alongside the cookie, and fail it with `512 auth-failed-password-empty`. Ingress' SAML login depends on this.

  **When upstream merges it:** bump `OPENCONNECT_*` to the release that contains it, delete the patch, bump `INGRESS_REV`.
- `0002-OpenSSL-allow-connecting-to-servers-without-secure-r.patch`: OpenSSL 3 refuses to connect to servers that don't support RFC 5746 secure renegotiation ("unsafe legacy renegotiation disabled"), and some GlobalProtect gateways (older PAN-OS) are such servers. The patch sets `SSL_OP_LEGACY_SERVER_CONNECT`, as OpenSSL 1.1 and GnuTLS builds behave. Unsafe renegotiation itself stays refused, and ciphers and the security level are unchanged. Without it, the only way in was `--allow-insecure-crypto`, which also enables 3DES/RC4 and security level 0.

- `sstp-client/0001-Read-the-password-from-stdin-with-password.patch`: without the pppd plugin (which isn't built: macOS has no pppd headers) sstpc takes the password only as `--password <pw>`, visible to every local user in the process list. `--password -` reads it from stdin instead.
- `sstp-client/0002-Don-t-overflow-the-pppd-argument-vector.patch`: the pppd command line was built in a fixed 20-entry array without a bounds check, so about a dozen pppd options overflowed it.
- `strongswan/0001-ingress-xauth-plugin.patch`: adds the `ingress-xauth` charon plugin (`--enable-ingress-xauth`). FortiGate with FortiToken asks XAuth twice: password, then the token code (with the message "FortiToken Code"). Stock strongSwan answers every request from one stored secret, so the code request gets the password again, which counts as a failed login. The plugin is a credential set that answers each request with a line read on stdin, after printing `XAuth password: ` (first request) or `XAuth code (round N): ` on stderr without a newline. Nothing is cached, rounds are counted per IKE_SA, and requests past `charon.plugins.ingress-xauth.max_rounds` (default 2) get no answer at all. strongSwan has no upstream equivalent, so this stays a patch.
- `strongswan/0002-xauth-generic-token-code.patch`: in the code round FortiGate sends no password attribute, and stock `xauth-generic` skips everything but user name, password and next PIN, so it replied with the user name alone and the code was never asked for. The patch answers `XAUTH_PASSCODE` and `XAUTH_ANSWER` like `XAUTH_NEXT_PIN` (a `SHARED_PIN`, which `ingress-xauth` prompts for as `XAuth PIN (round N): `), with the attribute type the gateway asked for, and logs each request's attribute types (never values).

  The compiled-in config path (`/opt/ingress-strongswan/etc/strongswan.conf`) doesn't exist on users' machines, and charon and swanctl abort without a config: **always set `STRONGSWAN_CONF`** (Ingress writes one per connection) and pass `swanctl --file`.

  IKEv1 is deprecated upstream (off by default since 6.1, built here with `--enable-ikev1`) and planned for removal. **Before bumping `STRONGSWAN_*`:** check the release still has IKEv1.

## Artifacts

Each release `rN` (N = `INGRESS_REV`) carries `TOOL-VERSION-ingress.N-OS-ARCH.tar.gz` plus `SHA256SUMS` and `ingress-manifest.go.txt`. The archives use the layout Ingress' installer expects. Everything sits at the archive root, owned by root, with only directories and regular files:

```
bin/<tool>
bin/swanctl              (charon only)
libexec/vpnc-script      (openconnect only; pinned vpnc-scripts commit)
libexec/hipreport.sh     (openconnect only)
LICENSES/                (licenses of everything inside)
SOURCES.txt              (exact sources, patches and ingress-deps commit)
```

On macOS only system libraries are linked dynamically (libxml2, zlib, libiconv). OpenSSL 3.5 LTS is linked statically with its providers built in (`no-module`: sstpc needs the legacy provider's MD4 for MS-CHAPv2, and a loadable module would be looked for in the build directory), and the binaries are ad-hoc signed. On Linux the binaries are fully static: OpenSSL 3.5 built from source (as on macOS), libxml2, zlib and libevent from Alpine. openfortivpn uses the system `pppd` (`/usr/sbin/pppd`; package `ppp` on Linux).

## Building locally

```sh
./scripts/build-macos.sh arm64        # or x86_64 (cross-compiled on Apple Silicon)
./scripts/build-linux-docker.sh amd64 # needs Docker
./tests/run-fake-gp-docker.sh amd64   # test the Linux build, see below
./scripts/gen-manifest.sh             # manifest entries for Ingress
```

macOS needs Xcode command line tools and `automake autoconf libtool pkg-config gettext` (openfortivpn has no release tarball with `configure`; strongSwan's is regenerated because our patch adds an option, and its `configure.ac` needs gettext's m4 macros).

## Tests

`tests/fake-gp.sh` runs openconnect (`--authenticate`, no root needed) against openconnect's own `tests/fake-gp-server.py`. The server is made strict the way real gateways are: a SAML login is accepted only when `passwd` is present. The test covers gateway and portal SAML with `prelogin-cookie`, a portal that returns `portal-userauthcookie`, password login with a gateway chosen via `--authgroup`, and direct-to-gateway login. Our build must pass all of them. Debian's stock openconnect is run against the same server and must fail the SAML cases, which proves the patch matters.

## Releasing

1. Bump versions/patches and `INGRESS_REV` in `versions.env`, push, and let CI go green.
2. `git tag rN && git push origin rN`. CI builds again, then publishes the release with the archives, `SHA256SUMS` and `ingress-manifest.go.txt`.
3. Paste `ingress-manifest.go.txt` into Ingress' `components_manifest.go`.
