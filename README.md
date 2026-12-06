# Zoxy-dll

The `zoxy.dll` payload that `zoxy legit.exe` downloads and injects into `cs2.exe`.

This repository stores the **prebuilt** DLL in `dll/zoxy.dll`: the loader repository has no
DLL sources. To ship a new payload, replace `dll/zoxy.dll` with a fresh build, commit it and
push a new tag.

- Owner: `sanssanovich`
- Loader repository: `sanssanovich/Zoxy-loader`
- Release asset: `zoxy.dll` (plus optional `zoxy.dll.sha256`)

## Update the payload

1. Build your `zoxy.dll`.
2. Replace `dll/zoxy.dll`, commit and push.
3. Tag and push:

```bat
git tag v1.0.1
git push origin v1.0.1
```

The workflow publishes `zoxy.dll` and `zoxy.dll.sha256`. Running loaders download it on the
next start automatically.

See `docs/AUTO_UPDATE_RU.md` for the full flow.
