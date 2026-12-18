# LogFold

**Turn a wall of repeated log lines into a short, readable bug report.**

LogFold runs in your browser from a single HTML file. It counts consecutive repeats, masks common identifiers, and lets you review the result before you paste it into an issue, a support ticket, or an AI prompt.

**[Get LogFold.html](./LogFold.html)** · [Quick start](#quick-start) · [What gets masked](#what-gets-masked) · [☕ Buy me a coffee](https://buymeacoffee.com/fastlanedev)

Version **0.1.0** · Finnish interface · Works offline · No account or installation

## See it in four lines

Three retries hit the same address. The last line tells you why the job stopped.

**Input**

```text
09:04:13 WARN  192.0.2.4 timed out
09:04:14 WARN  192.0.2.4 timed out
09:04:15 WARN  192.0.2.4 timed out
09:04:16 ERROR Retry limit reached
```

**Output with the default settings**

```text
09:04:13 WARN  [IP-1] timed out  ×3
09:04:16 ERROR Retry limit reached
```

The first timestamp stays visible. The count includes the first occurrence. A different address starts a new group, even when masking is enabled.

The built-in demo goes from **15 lines to 7** and **558 to 267 UTF-8 bytes**, a **52.2% reduction** on that sample. Results depend on how much your log repeats.

## Quick start

1. Open [LogFold.html](./LogFold.html) on GitHub and click **Download raw file**. If you already have the HTML file, open it directly in a modern browser.
2. Click **Tyhjennä** to clear the sample. Paste your log into **Alkuperäinen loki** or use **Avaa tiedosto** to open a text file up to **2 MiB**.
3. Check **Tiivistelmä** against the original. Adjust the filters if a detail you need is missing.
4. Click **Kopioi** to copy the summary or **Tallenna TXT** to save `LogFold.txt`. Save your work before closing the tab.

Click **Esimerkki** to reload the demo and restore the default settings. This replaces the current input.

## Choose what to keep

| Control | Default | Effect |
| --- | --- | --- |
| **Peitä tunnisteet** | On | Replace recognized values with numbered labels. |
| **Yhdistä peräkkäiset toistot** | On | Fold adjacent matching lines into a single line with a count. |
| **Ohita aikaleimat vertailussa** | On | Ignore recognized leading timestamps when comparing lines. Turn this off to preserve the timing of individual retries. |
| **Vain virheet ja varoitukset** | Off | Keep lines with recognized error or warning keywords. Leave this off when you need stack traces or surrounding context. |

LogFold strips common ANSI color codes. It compares lines before masking, so the order of events stays intact. The size indicator measures UTF-8 bytes, not model tokens.

## What gets masked

LogFold recognizes common authorization headers, selected API key formats, named password and token fields, email addresses, IPv4 addresses, and usernames in common home-directory paths. Within one result, repeated values of the same type receive the same label.

**Review the output before sharing.** Pattern matching can miss secrets, custom formats, IPv6 addresses, and identifying details in free text. The masking counter counts matches, including those in folded lines. It cannot certify that the result is safe to share.

## Privacy

The HTML contains the interface, styles, and processing code. It makes no network requests and includes no analytics or external dependencies. The original file stays untouched. Your device may separately sync clipboard contents or downloaded files.

## Support

If LogFold saved you a few minutes, [buy me a coffee ☕](https://buymeacoffee.com/fastlanedev).

Built by [TrustCore AI Systems Oy](https://trustcore.fi/).
