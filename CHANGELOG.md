# Change log

All notable changes to this project will be documented in this file.

## main branch

* Write state atomically.
* If we fail to read state, i.e. old response information, print a warning and treat it as if there was no old response.
* Bump MSRV to 1.91 for `Path::with_added_extension()`.

### Security

* Update [rand] to avoid unsoundness ([RUSTSEC-2026-0097]). Monitorbot was likely not vulnerable.
* Update [anyhow] to avoid unsoundness ([RUSTSEC-2026-0190]). Monitorbot was likely not vulnerable.
* Update [quinn-proto] to avoid memory exhaustion vulnerability ([RUSTSEC-2026-0185]).
* Update [rustls] to avoid various vulnerabilities ([RUSTSEC-2026-0285], [RUSTSEC-2026-0346], [RUSTSEC-2026-0347], [RUSTSEC-2026-0348], [RUSTSEC-2026-0349]).
* Update [rustls-webpki] and [webpki-root-certs] to distrust known weak intermediate certificates from eMudhra/emSign ([RUSTSEC-2026-0382] and [RUSTSEC-2026-0383], respectively).
* Update [rustls-webpki] to distrust known weak intermediate certificates from eMudhra/emSign ([RUSTSEC-2026-0382]).
* Update [tokio] to avoid unsafe I/O ([RUSTSEC-2026-0386]).
* Update [url] to avoid stack overflow ([RUSTSEC-2026-0592]).
* Remove dependency on unmaintained [chrono] crate ([RUSTSEC-2026-0543]). Unfortunately this means that logging will be timestamped in UTC.

[rand]: https://github.com/rust-random/rand
[RUSTSEC-2026-0097]: https://rustsec.org/advisories/RUSTSEC-2026-0097
[anyhow]: https://github.com/dtolnay/anyhow
[RUSTSEC-2026-0190]: https://rustsec.org/advisories/RUSTSEC-2026-0190
[quinn-proto]: https://github.com/quinn-rs/quinn
[RUSTSEC-2026-0185]: https://rustsec.org/advisories/RUSTSEC-2026-0185
[rustls]: https://github.com/rustls/rustls
[RUSTSEC-2026-0285]: https://rustsec.org/advisories/RUSTSEC-2026-0285
[RUSTSEC-2026-0346]: https://rustsec.org/advisories/RUSTSEC-2026-0346
[RUSTSEC-2026-0347]: https://rustsec.org/advisories/RUSTSEC-2026-0347
[RUSTSEC-2026-0348]: https://rustsec.org/advisories/RUSTSEC-2026-0348
[RUSTSEC-2026-0349]: https://rustsec.org/advisories/RUSTSEC-2026-0349
[rustls-webpki]: https://github.com/rustls/webpki
[webpki-root-certs]: https://github.com/rustls/webpki-roots
[RUSTSEC-2026-0382]: https://rustsec.org/advisories/RUSTSEC-2026-0382
[RUSTSEC-2026-0383]: https://rustsec.org/advisories/RUSTSEC-2026-0383
[tokio]: https://github.com/tokio-rs/tokio
[RUSTSEC-2026-0386]: https://rustsec.org/advisories/RUSTSEC-2026-0386
[url]: https://github.com/servo/rust-url
[RUSTSEC-2026-0592]: https://rustsec.org/advisories/RUSTSEC-2026-0592
[chrono]: https://github.com/chronotope/chrono
[RUSTSEC-2026-0543]: https://rustsec.org/advisories/RUSTSEC-2026-0543

## Release 0.0.3 (2026-03-20)

### Security

* Multiple security vulnerabilities in [aws-lc-rs] again. Monitorbot does not use the crate directly, but it appears to be used by [rustls] for TLS. At worst, the vulnerability might allow someone to spoof a TLS-authenticated site.

  * [GHSA-394x-vwmw-crm3]: AWS-LC X.509 Name Constraints Bypass via Wildcard/Unicode CN
  * [GHSA-9f94-5g5w-gf6r]: CRL Distribution Point Scope Check Logic Error in AWS-LC

[aws-lc-rs]: https://github.com/aws/aws-lc-rs/
[rustls]: https://github.com/rustls/rustls
[GHSA-394x-vwmw-crm3]: https://github.com/advisories/GHSA-394x-vwmw-crm3
[GHSA-9f94-5g5w-gf6r]: https://github.com/advisories/GHSA-9f94-5g5w-gf6r

## Release 0.0.2 (2026-03-05)

### Security

* Multiple security vulnerabilities in [aws-lc-rs]. Monitorbot does not use the crate directly, but it appears to be used by [rustls] for TLS. At worst, the vulnerability might allow someone to spoof a TLS-authenticated site.

  * [GHSA-hfpc-8r3f-gw53]: AWS-LC has PKCS7_verify Signature Validation Bypass
  * [GHSA-vw5v-4f2q-w9xf]: AWS-LC has PKCS7_verify Certificate Chain Validation Bypass
  * [GHSA-65p9-r9h6-22vj]: AWS-LC has Timing Side-Channel in AES-CCM Tag Verification

[aws-lc-rs]: https://github.com/aws/aws-lc-rs/
[rustls]: https://github.com/rustls/rustls
[GHSA-hfpc-8r3f-gw53]: https://github.com/advisories/GHSA-hfpc-8r3f-gw53
[GHSA-vw5v-4f2q-w9xf]: https://github.com/advisories/GHSA-vw5v-4f2q-w9xf
[GHSA-65p9-r9h6-22vj]: https://github.com/advisories/GHSA-65p9-r9h6-22vj

### Miscellaneous

* Enable [“fat” link time optimization][lto] for release builds. On macOS, the resulting binary went from 8.9 MB (101 seconds) to 7.5 MB (123 seconds).
* Fix build on Windows, then disable Windows build because the function to make a URL filesystem safe is not compatible with Windows.

[lto]: https://doc.rust-lang.org/rustc/codegen-options/index.html#lto

## Release 0.0.1 (2025-09-03)

### Features

* Initial release.
