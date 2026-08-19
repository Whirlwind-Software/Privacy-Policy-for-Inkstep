# Privacy Policy for Inkstep

**Last updated: 19 August 2026**

Inkstep is an offline Android app for filling and signing documents. This policy
describes what it does with your information. It is short because there is very
little to describe.

## The short version

**Inkstep collects nothing. It has no account system, no analytics, no crash
reporting, and no server.** Your documents, your signatures and your settings
stay on your device.

## What Inkstep stores, and where

All of it is in Inkstep's own private storage on your device, which other apps
cannot read. None of it is transmitted anywhere.

| What | Where |
|---|---|
| Your saved signature(s) | `signatures.json` in the app's private files directory |
| Settings — theme, language, date format, haptics | Android shared preferences |
| A short list of recently opened documents | Android shared preferences |
| A working copy of a document you opened | The app's private cache directory |

**Inkstep never writes to your original file.** Everything happens on a copy in
the app's cache. Uninstalling the app deletes all of the above.

## What Inkstep does not do

- No account, no sign-in, no email address.
- No analytics, telemetry, crash reporting, or advertising SDKs.
- No advertising identifier.
- No ads.
- No sale or sharing of personal information.

## The offline claim, and how to check it

Inkstep contains no networking code, and the Android `INTERNET` permission is
**removed** from the release build. Without it the operating system will not let
Inkstep open a network connection at all — this is enforced by Android, not by a
promise in a document.

None of this has to be taken on trust. The permission list is part of the
shipped app and anyone can read it out of the installed package:

```
aapt2 dump permissions <inkstep-release.apk>
```

`android.permission.INTERNET` will not be listed.

## The one thing that deserves a straight answer: the scanner

If you use **Scan document**, the camera, edge detection and image filters are
provided by **Google ML Kit, which runs inside Google Play services — a separate
Google app on your phone, not inside Inkstep.**

What that means honestly:

- **Your scanned document does not leave your device.** ML Kit's document scanner
  processes on-device, and the finished scan is handed back to Inkstep as a PDF
  in Inkstep's private cache.
- **Google Play services is Google's software, running under Google's own privacy
  policy, not this one.** Anything Google may record about your use of its
  scanner is outside Inkstep's control and is not governed by this document. See
  <https://policies.google.com/privacy>.
- Including ML Kit causes Android to merge the `ACCESS_NETWORK_STATE` permission
  into Inkstep's manifest. That permission only allows an app to *ask whether a
  network exists*. It does not permit any network access, and Inkstep does not
  have `INTERNET`, so Inkstep cannot upload anything regardless.

If you would rather not involve Google Play services at all, simply do not use
the Scan feature. Every other part of Inkstep works without it.

## Purchases

Inkstep Premium is a single one-time purchase. It is processed by **Google Play
Billing**; Inkstep never sees or handles your payment details. Google's handling
of that transaction is covered by Google's privacy policy and the Google Play
Terms of Service. Inkstep stores only a local flag recording that the purchase
was made.

## Children

Inkstep is not directed at children and is not designed for or marketed to them.
It knowingly collects no information from anyone, children included.

## Your rights

Because Inkstep holds no data about you on any server, there is nothing to
export, correct or delete on request. All data is on your device and under your
control: delete individual signatures inside the app, or uninstall Inkstep to
remove everything at once.

## A note on what a signature in Inkstep is

Inkstep applies a **visual electronic signature** — the digital equivalent of ink
on paper. It is **not** a certified or cryptographic digital signature (X.509 /
eIDAS QES) and it makes no cryptographic authenticity claim. This is stated in
the app as well.

## Changes

If this policy changes, the date at the top changes with it.

## Contact

whirlwind.support@gmail.com
