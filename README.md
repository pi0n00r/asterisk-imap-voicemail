<!--
AI-NOTICE:Schema-Version=0.1
AI-NOTICE:License=GPL-2.0-only
AI-NOTICE:Project=pi0n00r-asterisk-imap-voicemail
AI-NOTICE:Repository=https://github.com/pi0n00r/asterisk-imap-voicemail
AI-NOTICE:Network-Service=No
-->

# Asterisk IMAP voicemail

This repository maintains only the IMAP storage variant of Asterisk voicemail.
It is independent of the Asterisk and FreePBX projects. The source keeps the
upstream `apps/` paths: `app_voicemail_imap.c` is upstream's symlink to the
shared `app_voicemail.c` source. The Asterisk build compiles that variant with
`-DIMAP_STORAGE`. Changes here are limited to IMAP behavior and its build
integration. Native JMAP support is not implemented in this baseline. The
shared source still contains the file and ODBC code paths, but this repository
builds and maintains only IMAP. FreePBX interface code remains upstream.

The starting source is the official Asterisk `22.12.0` tag (commit
`d3fb2aa68d38b5c931faec521ee7e54b3664130b`). Apart from the AI-NOTICE
header, `apps/app_voicemail.c` matches that tag. Its original SHA-256 is
`1d0494b96c79c3a5b98341870a6869346eccca040beaa221b970e0920fe28e0c`.
Asterisk's `LICENSE` and `COPYING` are included unchanged. The Asterisk license
explicitly permits linking with the UW IMAP Toolkit.

## Install the IMAP module

These steps apply to a FreePBX 17 system running a matching Asterisk 22 build.
Check the running version and package candidate first:

```sh
asterisk -V
apt-cache policy asterisk22-voicemail-imapstorage
```

If the FreePBX/Asterisk package source provides a version matching the running
Asterisk build, install the packaged binary:

```sh
sudo apt install asterisk22-voicemail-imapstorage
```

The Debian package name is specific to Asterisk 22 packaging; use the matching
package for another Asterisk major version. Installing this package does not
build or install this repository's source changes. To build a changed variant,
use the *same* full Asterisk source version and packaging toolchain as the
installed Asterisk: overlay this repository's `apps/app_voicemail.c` and
`apps/app_voicemail_imap.c` at their upstream paths, preserve the symlink, then
select only the IMAP variant in Asterisk Menuselect:

```sh
./configure
make menuselect.makeopts
menuselect/menuselect --enable app_voicemail_imap --disable app_voicemail --disable app_voicemail_odbc menuselect.makeopts
make
```

The upstream `apps/Makefile` supplies the IMAP build flag and `imap_tk`
dependency; Menuselect will mark the module unavailable until the IMAP Toolkit
build dependency is present. Package the resulting `app_voicemail_imap.so` for
that exact Asterisk build. Do not run an unqualified full-source `make install`
over a FreePBX-managed Asterisk package.

Only the IMAP voicemail variant should load. Check the loader state and enable
FreePBX's existing IMAP fields:

```sh
asterisk -rx 'module show like app_voicemail'
fwconsole setting VM_SHOW_IMAP 1
fwconsole setting VM_SHOW_IMAP
```

The module list should show `app_voicemail_imap.so` running and
`app_voicemail.so` absent. If both load or neither loads, correct the Asterisk
module selection in the system's managed configuration before using voicemail.
FreePBX generates its `modules.conf`; do not hand-edit that generated file.
The `VM_SHOW_IMAP` setting only exposes the upstream FreePBX fields for each
extension's IMAP account. Configure those fields and the IMAP server according
to the [Asterisk IMAP voicemail documentation](https://docs.asterisk.org/Configuration/Applications/Voicemail/IMAP-Voicemail-Storage/).

### Signing and unsigned modules

`app_voicemail_imap.so` is an **Asterisk binary module**, not a FreePBX PHP
add-on. FreePBX's add-on signature check does not sign or gate this binary;
no signature override is required to load it. A locally built binary still
must match the running Asterisk ABI and its IMAP dependencies.

If a separate **unsigned FreePBX add-on** is installed in the future, FreePBX
has a global signature-check override. It is not needed for this repository:

```sh
fwconsole setting SIGNATURECHECK 0  # disable checks for all FreePBX add-ons
fwconsole setting SIGNATURECHECK    # read back
fwconsole setting SIGNATURECHECK 1  # restore the default afterward
```

This override weakens integrity checking for *all* FreePBX add-ons and may be
reset by module updates. Keep it enabled for the Asterisk IMAP binary.

## Source verification

The original Asterisk source bytes after this fork's seven-line AI-NOTICE
header should match the upstream checksum:

```sh
tail -n +8 apps/app_voicemail.c | sha256sum
readlink apps/app_voicemail_imap.c
```

Expected symlink target: `app_voicemail.c`. The full upstream build procedure
is documented in [Asterisk Menuselect](https://docs.asterisk.org/Getting-Started/Installing-Asterisk/Installing-Asterisk-From-Source/Using-Menuselect-to-Select-Asterisk-Options/).
