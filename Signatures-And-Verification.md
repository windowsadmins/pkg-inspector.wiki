# Signatures and Verification

The green **Signed** badge in Package Inspector is weaker than it looks. This page
says exactly what it proves, what it does not, and what to run instead when you need
a real answer.

## What the badge actually means

There are two entirely separate implementations behind one badge, chosen by format.

### MSI — a certificate was extracted

`MsiInspectorService.CheckSignature` calls:

```csharp
X509Certificate2.CreateFromSignedFile(msiPath)
```

If that returns a certificate, `IsSigned` is set to `true` and the certificate's
`Subject` becomes the "Signed by" string. If it throws — for any reason at all — the
package is reported unsigned. That is the entire check.

So a green badge on an MSI means: *a signing certificate was successfully read out of
this file*. It does **not** mean any of the following:

| Not checked | Consequence |
|---|---|
| Certificate chain builds to a trusted root | A self-signed or unknown-CA certificate shows green |
| Certificate is within its validity period | An expired certificate shows green |
| Certificate is revoked | A revoked certificate shows green |
| Certificate has the Code Signing EKU | A certificate issued for something else entirely shows green |
| The signature matches the file's contents | This is the important one — see below |
| A timestamp is present or valid | No timestamp information is displayed at all |
| The signature is trusted *on this machine's* policy | Nothing about local trust or WDAC/AppLocker policy is consulted |

The last item in the "not checked" list deserves its own sentence:
`CreateFromSignedFile` reads the certificate out of the signature blob without
verifying that the signature is valid for the file's current contents. A tampered
MSI that retains its original signature blob still shows green.

### nupkg and pkg — three lines of YAML

For ZIP-based packages there is no cryptography whatsoever.
`PackageInspectorService.CheckPackageSignature` scans the raw metadata text for
line prefixes:

| Line prefix in `build-info.yaml` | Effect |
|---|---|
| `signed_at:` | Sets Signed |
| `certificate_hash:` | Sets Signed |
| `certificate_subject:` | Provides the "Signed by" string |

The GUI badge needs `signed_at:` or `certificate_hash:`; `certificate_subject:` alone
leaves it Unsigned. `pkginspector -g` needs `certificate_subject:`, so the two can
disagree. **Anyone who can edit a text file inside
the archive can make the badge go green.** This is a provenance label written by the
packaging tool, not a verification result, and should be read as "the build system
claims it signed this".

A real NuGet package signature — the `.signature.p7s` entry that `nuget verify`
checks — is never read. Packages properly signed for nuget.org display as
**Unsigned** here.

## Summary table

| Format | Mechanism | Cryptographically meaningful? |
|---|---|---|
| `.msi` | Extract Authenticode certificate from the file | Partially: the certificate is real, but nothing about it is validated |
| `.nupkg` | Read three keys from `build-info.yaml` | No |
| `.pkg` | Read three keys from `build-info.yaml` | No |
| `.nupkg` (`.signature.p7s`) | Not read | Not applicable |

## Hashing

Package Inspector computes **no hashes**. There is no SHA-256 display, no hash of the
package, no per-file digest, no comparison against a published checksum, and no
integrity verification of any kind. The `certificate_hash` field that `-g` can print
is a value copied out of the package's own YAML, not something the tool calculates.

If a page, a script or a colleague tells you Package Inspector verified a hash, it
did not.

## What to run when you need a real answer

Do the reading in Package Inspector, then verify with the tools that actually verify.

Full Authenticode validation, including chain, revocation and timestamp:

```powershell
Get-AuthenticodeSignature .\VendorApp.msi | Format-List *
```

The `Status` field is the answer. `Valid` is the only good value; `UnknownError`,
`NotSigned`, `HashMismatch` and `NotTrusted` each mean something
different and specific. `SignerCertificate` and `TimeStamperCertificate` give you
the signer and whether the signature will survive certificate expiry.

The same check across a directory of packages:

```powershell
Get-ChildItem *.msi | ForEach-Object {
    $s = Get-AuthenticodeSignature $_.FullName
    [pscustomobject]@{ Name = $_.Name; Status = $s.Status; Signer = $s.SignerCertificate.Subject }
}
```

Verbose verification with the full chain, when you need to see why a status is bad:

```powershell
signtool verify /pa /v .\VendorApp.msi
```

NuGet package signatures:

```powershell
nuget verify -Signatures .\VendorApp.nupkg
```

A file hash to compare against a vendor's published checksum:

```powershell
Get-FileHash .\VendorApp.msi -Algorithm SHA256
```

## Reading the result together

A sensible pre-deployment check on a vendor MSI is both tools, in this order:

1. `Get-AuthenticodeSignature` — is the signature genuinely valid and trusted here?
2. `Get-FileHash` against the vendor's published SHA-256 — did you download what they
   published?
3. Package Inspector — given that it is authentic, what does it actually do?

Package Inspector answers the third question well and the first two not at all. Its
badge is a convenience indicator for "does this package have a signature on it",
useful for spotting the unsigned outlier in a directory of vendor downloads, and
nothing more.

## Where the tool's own signature stands

The published release binaries of Package Inspector are themselves **unsigned** — the
release workflow says so in the release notes it generates. Sign them with your own
certificate before deploying to a fleet. See
[Installation](Installation#release-binaries-are-unsigned).
