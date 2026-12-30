# Publishing checklist

Current version: **1.3.1** in the public GitHub repository
`https://github.com/huzhengcai471-crypto/cyber-red-ui`.

The repository contains the complete source. Media under `assets/` is stored
with **Git LFS**; a plain source archive or clone without LFS is not a valid
installable package. The supported install path is the `*.tgz` attached to the
latest GitHub Release. The repository's README resolves the current release
from `releases/latest`, so it does not pin an old version or an old hash.

## 1. Sanity checks

```powershell
node --check index.js
node --check client.js
node scripts/check-package.mjs
```

The install README is expected to reference `releases/latest` and the
`assets[].digest` returned by GitHub. Do not write a tarball's own SHA256 into
README.md: README.md is packed into that tarball, so inserting the hash would
change the hash again. The release notes (outside the tarball) may carry the
final SHA256.

## 2. Pack

```powershell
npm pack
```

Expected: `dsh-cyber-red-ui-1.3.1.tgz`, about 157 MiB / 165 MB decimal,
48 files. The tarball is git-ignored and is uploaded as a Release asset, not
committed to Git.

Verify the packed manifest and required runtime resources:

```powershell
tar -tzf dsh-cyber-red-ui-1.3.1.tgz
tar -xOf dsh-cyber-red-ui-1.3.1.tgz package/package.json
Get-FileHash dsh-cyber-red-ui-1.3.1.tgz -Algorithm SHA256
```

Confirm the package contains `client.js`, `index.js`, `README.md`,
`README.zh.md`, `cordis.patch.yml`, `icon.svg`, `LICENSE`, locale JSON,
`assets/maozedong.ttf`, and the media assets.

## 3. Publish source and tag

```powershell
git add README.md README.zh.md PUBLISHING.md package.json client.js index.js assets/forgotten-dynamic.mp4
git commit -m "docs: point installation guide to the latest release"
git tag -a v1.3.1 -m "v1.3.1"
git push origin main
git push origin v1.3.1
```

If the tag already points to an earlier commit of the same version, update it
only when deliberately replacing that release, then verify the GitHub Release
still resolves to the intended commit and asset.

## 4. Create/replace the GitHub Release asset

```powershell
gh release upload v1.3.1 dsh-cyber-red-ui-1.3.1.tgz --clobber
gh release view v1.3.1 --json tagName,isDraft,assets
```

Upload may take several minutes. Publish only after the asset state is
`uploaded` and its recorded `size` and `digest` match the local tarball. Update
the release notes with the final local SHA256 and size, because they are not
fixed while documentation inside the package is changing.

## Size notes

The 36 bundled media files are about 154 MiB; the packed tarball is about
157 MiB (48 files including code, documentation and metadata). The largest
video, `forgotten-dynamic.mp4`, is 1920x1080 at 60 fps (about 4.5 MiB after
optimization). Media is loaded lazily by the host, so file size does not mean
the same amount of resident memory.
