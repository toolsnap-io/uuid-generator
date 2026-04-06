# UUID Generator 🔑

A fast, lightweight UUID generator that supports **UUID v4** and **UUID v7**. Generate universally unique identifiers instantly in your browser — no installation required.

## ✨ Features

- **UUID v4** — Random-based universally unique identifiers
- **UUID v7** — Time-ordered UUIDs with embedded Unix timestamp (better database indexing)
- **Bulk generation** — Generate multiple UUIDs at once
- **Copy to clipboard** — One-click copy for any generated UUID
- **Format options** — Uppercase, lowercase, with/without hyphens
- **No dependencies** — Runs entirely in the browser, zero server calls

## 🚀 Try It Online

👉 **[Use UUID Generator on ToolSnap](https://risetop.top/uuid-generator.html)**

## 📖 Usage

1. Visit [risetop.top/uuid-generator.html](https://risetop.top/uuid-generator.html)
2. Select your preferred UUID version (v4 or v7)
3. Click **Generate** or use the bulk option
4. Copy your UUID with one click

### Example Output

```
UUID v4: 550e8400-e29b-41d4-a716-446655440000
UUID v7: 0193b5a4-7c8d-7000-8000-abcdef012345
```

## 🔧 Use Cases

- **Database primary keys** — UUID v7 for time-ordered indexing
- **Distributed systems** — Unique identifiers without coordination
- **Session tokens** — Secure random tokens
- **API request tracking** — Correlate requests across services
- **File naming** — Avoid collisions in shared storage

## 📋 UUID Versions Comparison

| Feature | UUID v4 | UUID v7 |
|---------|---------|---------|
| Generation | Random | Time-based + Random |
| Sortable | ❌ | ✅ |
| Uniqueness | Extremely high | Extremely high |
| DB Index Performance | Lower | Higher |
| Privacy | Higher (no timestamp) | Lower (embeds timestamp) |

## 🛠 Technical Details

- Pure JavaScript implementation
- Uses `crypto.getRandomValues()` for cryptographic randomness
- UUID v7 follows [RFC 9562](https://datatracker.ietf.org/doc/html/rfc9562) draft
- Zero dependencies, < 2KB minified

## 📄 License

MIT License — feel free to use in your projects.

---

**[ToolSnap](https://risetop.top)** — Free online tools for developers.
