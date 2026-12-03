# wpdiff

Diff locally installed WordPress plugins against their official upstream
versions.

wpdiff is a single-binary CLI for finding local plugin customizations, exporting
patches, and upgrading plugins while preserving the changes you made on disk.
It compares your installed plugin tree with the matching package from
wordpress.org and keeps destructive work inside the explicit `upgrade` flow.

```sh
wpdiff akismet
wpdiff summary --all -C /var/www/html
wpdiff export akismet -o customizations.patch
wpdiff upgrade akismet --dry-run -C /var/www/html
```

## Install

Linux is the only supported platform, on `x86_64` and `aarch64`. On Debian,
Ubuntu and the RHEL family, wpdiff comes from a package repository and updates
with the rest of the system.

```sh
# Debian, Ubuntu
sudo install -d /etc/apt/keyrings
sudo curl -fsSL https://pkgs.almeidx.dev/key.asc -o /etc/apt/keyrings/almeidx.asc
echo "deb [signed-by=/etc/apt/keyrings/almeidx.asc] https://pkgs.almeidx.dev/apt stable main" |
  sudo tee /etc/apt/sources.list.d/almeidx.list
sudo apt update && sudo apt install wpdiff
```

```sh
# RHEL, AlmaLinux, Rocky Linux, Fedora
sudo tee /etc/yum.repos.d/almeidx-rpm.repo << 'EOF'
[almeidx-rpm]
name=almeidx
baseurl=https://pkgs.almeidx.dev/rpm/$basearch
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://pkgs.almeidx.dev/key.asc
EOF
sudo dnf install wpdiff
```

The key's fingerprint is `E24E5216F8F7623055A806469D332CA71800DFB8`. On RHEL 8
and its rebuilds, set `gpgcheck=0`: their rpm cannot check this key's package
signatures, and `repo_gpgcheck` still verifies the index with the checksum of
each package.

Elsewhere, static binaries with SHA-256 checksums are on
[GitHub Releases](https://github.com/almeidx/wpdiff/releases):

```sh
REPO=almeidx/wpdiff
# releases/latest redirects to .../tag/v<version>
VERSION=$(curl -fsSLI -o /dev/null -w '%{url_effective}' \
  "https://github.com/$REPO/releases/latest" | sed 's|.*/tag/v||')
TARGET=$(uname -m)-unknown-linux-musl
BASE=https://github.com/$REPO/releases/download/v$VERSION
curl -fsSLO "$BASE/wpdiff-$VERSION-$TARGET.tar.gz"
curl -fsSLO "$BASE/wpdiff-$VERSION-$TARGET.tar.gz.sha256"
sha256sum -c "wpdiff-$VERSION-$TARGET.tar.gz.sha256"
tar -xzf "wpdiff-$VERSION-$TARGET.tar.gz"
sudo install -m 0755 wpdiff /usr/local/bin/wpdiff
```

To build from source instead:

```sh
cargo install --git https://github.com/almeidx/wpdiff
```

## Quick start

Run from the WordPress root, or pass `-C` to point at it:

```sh
wpdiff akismet
wpdiff akismet -C /var/www/html
wpdiff /var/www/html/wp-content/plugins/akismet
```

By default wpdiff shows a colored unified diff of source and metadata changes
between the local plugin and the upstream version on wordpress.org.

## Usage

Summarize one plugin or every plugin in an installation:

```sh
wpdiff summary akismet
wpdiff summary --all -C /var/www/html
```

Export local customizations as a patch:

```sh
wpdiff export akismet
wpdiff export akismet -o my.patch
```

List upstream versions:

```sh
wpdiff versions akismet
wpdiff versions akismet --json
```

Upgrade with patch reapply:

```sh
wpdiff upgrade akismet -C /var/www/html
wpdiff upgrade akismet --to 5.5 -C /var/www/html
wpdiff upgrade akismet --dry-run -C /var/www/html
```

The upgrade command captures local customizations as a patch, downloads the
target version to a staging directory, reapplies the patch with fuzzy matching,
creates a backup zip of the current plugin, and swaps in the upgraded tree only
after confirmation. If hunks fail, wpdiff writes patch/reject files for manual
resolution. The backup, patch, and review files land in the working directory,
so run `upgrade` from outside the plugin directory.

## Filtering

Default output hides generated artifacts (`.min.js`, `dist/`, etc.) and
binary assets (images, fonts). Include more when you need it:

```sh
wpdiff akismet --include-artifacts
wpdiff akismet --include-assets
wpdiff akismet --include-all
wpdiff akismet -x "assets/js/**"
wpdiff akismet -x assets -x templates
```

Directories such as `node_modules/`, `vendor/`, `external/`, `.git/`, `.svn/`,
and `.hg/` are always skipped during file walking.

## Output

```sh
wpdiff akismet
wpdiff akismet --json
wpdiff summary akismet --json
wpdiff --all --json
```

Terminal output is optimized for review. JSON output is intended for scripts and
automation: one object per plugin, or with `--all` a single object holding the
`changed` plugins, the `unchanged` count, and the `unmatched` plugins with the
reason each could not be compared.

## Development

Rust 1.96 or newer.

```sh
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --check
```

CI runs the test suite and builds the release targets. Merging a release PR
publishes `x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl`
binaries with SHA-256 checksums.

License: Apache-2.0.
