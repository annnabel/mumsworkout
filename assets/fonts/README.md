# Fonts

The typeface is self-hosted rather than loaded from Google Fonts. That keeps the
app free of any third-party request, so it paints in full on a dead gym connection,
and it means the service worker can store the type on the phone with everything else.

| File | Family | Covers |
|---|---|---|
| `figtree-latin.woff2`     | Figtree 400–800 | Basic Latin |
| `figtree-latin-ext.woff2` | Figtree 400–800 | Latin Extended |

Both are variable fonts: one file per subset covers every weight from 400 to 800.

## Replacing or updating them

The files came from Google Fonts. To refresh one, fetch the family's CSS with a modern
browser user-agent, take the `.woff2` URL for the subset you want, and keep both the
file name and the `unicode-range` in `styles.css` in step with the source:

```bash
curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120" \
  "https://fonts.googleapis.com/css2?family=Figtree:wght@400..800&display=swap"
```

Figtree is licensed under the SIL Open Font License 1.1.
