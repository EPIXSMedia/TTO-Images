# TTO Images

Public CDN-served image assets for the **Tirumala Tirupati Online** Android app
(repo: private). All images are curated Tirumala temple photography (CC).

## CDN

All files in `cms-images/` are served via [jsDelivr](https://www.jsdelivr.com)
free public-repo CDN:

```
https://cdn.jsdelivr.net/gh/EPIXSMedia/TTO-Images@master/cms-images/<filename>
```

The app's `cms_seed.json` references these URLs directly. Per-commit caching
is automatic — `@master` always resolves to latest.

