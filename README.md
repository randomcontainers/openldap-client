# OpenLDAP client

Container images with the command line clients of [OpenLDAP](https://www.openldap.org/): `ldapsearch`, `ldapmodify`, `ldapadd`, `ldapdelete`, `ldappasswd` and the other `ldap*` tools, for any LDAP directory, including Active Directory. They are compiled from the signed OpenLDAP release on Ubuntu and Alpine, for `linux/amd64` and `linux/arm64`, and the images are rebuilt when OpenLDAP publishes a release and when the base image changes.

This is not an official OpenLDAP image. The images contain no server (`slapd`). Report problems with the image in this repository and OpenLDAP bugs at [bugs.openldap.org](https://bugs.openldap.org/).

## Quick start

Search a directory, with your server, bind DN and base in place of the examples. `-W` asks for the password:

```sh
docker run --rm -it ghcr.io/randomcontainers/openldap-client \
  -H ldaps://ldap.example.com -x -D cn=admin,dc=example,dc=com -W \
  -LLL -b dc=example,dc=com '(uid=ada)' cn mail
```

The entrypoint runs `ldapsearch` under `tini` in `/work`. Without arguments it prints its version. `localhost` in a server URL is the container itself; on Linux, `--network host` reaches a server that listens on the host. The other tools run with `--entrypoint`:

| Tool | Use |
|---|---|
| `ldapsearch` | searches for entries and prints them as LDIF |
| `ldapmodify`, `ldapadd` | change and add entries from LDIF |
| `ldapdelete` | deletes entries |
| `ldapmodrdn` | renames or moves an entry |
| `ldappasswd` | sets a password through the server |
| `ldapwhoami` | prints who the server takes you for, a quick test of a login |
| `ldapcompare` | checks an attribute for a value |
| `ldapexop` | sends an extended operation |
| `ldapvc` | asks an OpenLDAP server that has the contributed `vc` module to check a password |
| `ldapurl` | puts an LDAP URL together or takes it apart |

## Changing entries

`ldapadd` and `ldapmodify` read LDIF from standard input or from `-f <file>`:

```sh
docker run --rm -i --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint ldapmodify \
  ghcr.io/randomcontainers/openldap-client -H ldaps://ldap.example.com -x \
  -D cn=admin,dc=example,dc=com -y password.txt -f change.ldif
```

With `-n` they read the LDIF and report syntax errors without connecting to a server. `-c` goes on after an entry that fails, and `-S <file>` writes the failed entries to a file.

`-y` takes the whole file as the password, including a newline at the end, so write the file with `printf %s`. A password given with `-w` is visible in the process list and the shell history.

## Exit codes

`0` is success and `1` is a failed connection or a usage error. When the server refuses an operation, most tools exit with its LDAP result code, for example `49` for a wrong password and `32` for a base that does not exist. `ldappasswd`, `ldapwhoami` and `ldapexop` exit with `1` instead, unless the login itself failed. A search that finds nothing exits with `0`. `ldapcompare` exits with `6` for true and `5` for false. `ldapvc` exits with `0` when the server did the check, even if the password is wrong, and prints `Failed:` with the reason.

## Configuration

Settings can be given as options (`-H`, `-b`, `-o <name>=<value>`), as environment variables with the prefix `LDAP`, or in a file:

```
URI         ldaps://ldap.example.com
BASE        dc=example,dc=com
TLS_CACERT  /work/ca.pem
```

Mount the file over the default one, `/usr/local/etc/openldap/ldap.conf`, which sets nothing:

```sh
docker run --rm -v "$PWD/ldap.conf:/usr/local/etc/openldap/ldap.conf:ro" -v "$PWD:/work:ro" \
  ghcr.io/randomcontainers/openldap-client -x -LLL '(uid=ada)'
```

After that file, the tools read `ldaprc` and `.ldaprc` in the home directory, `ldaprc` in the working directory, the files named in `LDAPCONF` and `LDAPRC`, and the environment variables, such as `LDAPURI`, `LDAPBASE` and `LDAPTLS_CACERT`. A later setting replaces an earlier one. A file named `ldaprc` in the directory you mount at `/work` is therefore used without any option. `-e LDAPNOINIT=1` turns all of this off. The [ldap.conf manual page](https://www.openldap.org/software/man.cgi?query=ldap.conf) lists the settings.

## TLS

`ldaps://` starts with TLS, and `-ZZ` upgrades an `ldap://` connection with StartTLS. `-Z` tries the same but goes on without encryption when the server refuses, so use `-ZZ`.

The server's certificate has to be valid for the host name in the URL. It is checked against the certificate authorities of the image. For your own certificate authority, mount its certificate and name it:

```sh
docker run --rm -v "$PWD:/work:ro" -e LDAPTLS_CACERT=/work/ca.pem \
  ghcr.io/randomcontainers/openldap-client -H ldap://ldap.example.com -ZZ -x -LLL -b dc=example,dc=com
```

`LDAPTLS_CERT` and `LDAPTLS_KEY` name a client certificate and its key. With `-Y EXTERNAL`, the certificate is also the login. OpenSSL is the TLS library.

## SASL and Kerberos

Without `-x` the tools log in with SASL, and `-Y <mechanism>` chooses how. Both images have `GSSAPI` (Kerberos), `SCRAM-SHA-1` to `SCRAM-SHA-512`, `EXTERNAL`, `DIGEST-MD5` and `PLAIN`. The Ubuntu image also has the older mechanisms that come in the same package, such as `CRAM-MD5` and `NTLM`.

```sh
docker run --rm -it ghcr.io/randomcontainers/openldap-client \
  -H ldaps://ldap.example.com -Y SCRAM-SHA-256 -U ada -W -LLL -b dc=example,dc=com
```

OpenLDAP refuses `PLAIN` by default because it sends the password as it is. `-O none` allows it, which is reasonable over TLS only.

For Kerberos, including Active Directory, mount a ticket cache and your `krb5.conf` from the host. The image has no `kinit`:

```sh
docker run --rm --user "$(id -u):$(id -g)" \
  -v "/tmp/krb5cc_$(id -u):/tmp/krb5cc:ro" -v /etc/krb5.conf:/etc/krb5.conf:ro \
  -e KRB5CCNAME=/tmp/krb5cc ghcr.io/randomcontainers/openldap-client \
  -H ldap://dc1.example.com -Y GSSAPI -N -LLL -b dc=example,dc=com
```

`-N` uses the host name from the URL for the Kerberos principal (`ldap/<host>`); without it, the name comes from a reverse DNS lookup of the server's address. MIT Kerberos, in the Ubuntu image, may still look the name up in DNS; `rdns = false` in `krb5.conf` turns the reverse lookup off. Alpine's GSSAPI plugin uses Heimdal instead.

Only a ticket cache in a file can be mounted like this, not one in the kernel keyring or in KCM.

## What the tests cover

The build runs the tools against a real OpenLDAP server of the same version with twelve of OpenLDAP's own tests: searches, changes, renames, password changes, StartTLS and `ldaps://`, and logins with a password, a client certificate, `SCRAM-SHA-256` and Kerberos. The server stays in the build stage.

The finished images are then tested with a small scripted server that sends fixed replies. That covers every tool except `ldapurl`, which needs no server, and checks that the SASL plugins load and, on Ubuntu, that an unknown certificate is refused.

Not tested here: other servers, such as Active Directory and 389 Directory Server. `ldapcompare`, `ldapdelete`, `ldapexop` and `ldapvc` have run against the scripted server only.

## What is in the image

- The tools listed above in `/usr/local/bin`. `ldapadd` is a link to `ldapmodify`. Each tool has OpenLDAP's `libldap` and `liblber` compiled in, so the tools neither use nor replace a `libldap` package that you install later.
- `ldap.conf` in `/usr/local/etc/openldap`, as OpenLDAP ships it.

OpenSSL, Cyrus SASL with its plugins and the Kerberos libraries are the Ubuntu or Alpine packages. Not included: `slapd` and its tools, the libraries and headers for compiling other programs, and the man pages, which are [online](https://www.openldap.org/software/man.cgi). The configure options are in `/usr/local/share/randomcontainers/openldap-client/buildinfo`.

## Default or slim

The default image adds no other tools, so `latest` and `slim` are the same image, with the contents listed above. Use `latest` to run it and the `slim` tags as a base for your own image.

## Tags

`<version>` is an OpenLDAP release such as `2.7.2`. `<minor>` and `<major>` are its shorter forms, `2.7` and `2`, and follow the newest release in that series. Each row lists the default tag and its `slim` twin, which point to the same image.

| Tags | Base |
|---|---|
| `latest`, `slim` | Ubuntu |
| `<version>`, `<version>-slim` | Ubuntu |
| `<minor>`, `<minor>-slim`, `<major>`, `<major>-slim` | Ubuntu |
| `ubuntu`, `slim-ubuntu` | Ubuntu |
| `<version>-ubuntu`, `<version>-slim-ubuntu` | Ubuntu |
| `<minor>-ubuntu`, `<minor>-slim-ubuntu`, `<major>-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04`, `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `slim-alpine` | Alpine |
| `<version>-alpine`, `<version>-slim-alpine` | Alpine |
| `<minor>-alpine`, `<minor>-slim-alpine`, `<major>-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24`, `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current OpenLDAP version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new OpenLDAP release and are rebuilt when the base image changes. Switch to root to install more, here `kinit` for Kerberos tickets, then back:

```dockerfile
FROM ghcr.io/randomcontainers/openldap-client:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends krb5-user \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

On Alpine, start from `slim-alpine` and use `apk add --no-cache krb5`. The entrypoint is `["tini", "--", "ldapsearch"]`; set your own `ENTRYPOINT` if your image runs something else. To pick up new OpenLDAP releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

Everything the image adds is under `/usr/local`. `/usr/local/share/randomcontainers/openldap-client/` holds the version, the source URLs, the build options, the license texts and `runtime-deps`, the list of distro packages the tools need at run time.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/openldap-client:latest \
  --repo randomcontainers/openldap-client --signer-repo randomcontainers/ci
```

The images also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/openldap-client:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/openldap-client
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/openldap-client:latest --format '{{ json .SBOM }}'
```

OpenLDAP is compiled here, so it is not in the SBOM and image scanners do not check it. Its version is in `/usr/local/share/randomcontainers/openldap-client/version`.

The build checks the source archive against the SHA-256 in `package.yml` and against OpenLDAP's release signature. The signing key is in `keys/openldap-release.gpg`, with the fingerprint `3CE2 69B5 398B C8B7 8564 5E98 7F67 D5FD 1CE1 CBCE`. It comes from OpenLDAP's [download area](https://www.openldap.org/software/download/OpenLDAP/gpg-pubkey.txt).

## Updates

The project checks OpenLDAP's [release directory](https://www.openldap.org/software/download/OpenLDAP/openldap-release/) several times a day and picks up a 2.x release once it is 48 hours old. The new version and the archive's SHA-256 are committed to `package.yml`, and the images are rebuilt if the signature is good. Only the newest release by version number is built, so releases of the long-term support series 2.6 are skipped; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes and at least every 7 days, so distro security fixes, including those for OpenSSL and Kerberos, reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_SHA256=<sha256 from package.yml> \
  -t openldap-client:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs. The build starts test servers on ports 9011 to 9017 of the build container.

## Licenses

OpenLDAP is under the [OpenLDAP Public License](https://www.openldap.org/software/release/license.html), version 2.8. Parts of it carry other terms: changes by Novell (version 2.0.1 of the same license), the queue macros from 4.4BSD (BSD-4-Clause-UC), the Base64 code (ISC), and code from the University of Michigan, PADL Software and other contributors under their own short permissive notices. The image's license label is `OLDAP-2.8 AND OLDAP-2.0.1 AND BSD-4-Clause-UC AND ISC AND LicenseRef-UMich-LDAP AND LicenseRef-PADL`.

`/usr/local/share/randomcontainers/openldap-client/licenses/` holds OpenLDAP's `LICENSE` and `COPYRIGHT`, the text of version 2.0.1, and the notices from three source files. Libraries from Ubuntu or Alpine keep their own licenses, for example Apache-2.0 for OpenSSL. The SBOM lists them.

OpenLDAP is a registered trademark of the OpenLDAP Foundation. The files in this repository are available under the MIT license, see [LICENSE](LICENSE).

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
