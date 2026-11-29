# Hugs (っ◕‿◕)っ
Hugs is a very simplicitic static site generator specifically focused on making simple personal websites.


## How to install

### Pre-built binaries
Download the binary for your platform from the [latest release](https://github.com/AndrewBastin/hugs/releases/latest):

| Platform | File |
|---|---|
| Linux (x86_64) | `hugs-linux-x64` |
| Linux (ARM64) | `hugs-linux-arm64` |
| macOS (Apple Silicon) | `hugs-macos-arm64` |
| macOS (Intel) | `hugs-macos-x64` |
| Windows (x86_64) | `hugs-windows-x64.exe` |

The Linux binaries are statically linked, so they run on any distribution. For example, on Linux:

```sh
curl -fsSL https://github.com/AndrewBastin/hugs/releases/latest/download/hugs-linux-x64 -o hugs
chmod +x hugs
sudo mv hugs /usr/local/bin/
```

Each release includes a `SHA256SUMS.txt` file to verify downloads.

The macOS and Windows binaries aren't code-signed. If macOS blocks a binary you downloaded in a browser ("cannot be verified"), clear the quarantine flag with `xattr -d com.apple.quarantine hugs`. On Windows, SmartScreen may warn the first time; choose "More info" → "Run anyway". Files downloaded with `curl` aren't affected.

### From source
With the [Rust toolchain](https://rust-lang.org/tools/install/) installed, compile and install with [`cargo install`](https://doc.rust-lang.org/cargo/commands/cargo-install.html):

```sh
cargo install --locked --git https://github.com/AndrewBastin/hugs
```

### Nix
If you use Nix to set up your website dev shell, you can something like the following with Nix flakes.
```nix
{
  inputs = {
    nixpkgs.url = "github:nixos/nixpkgs?ref=nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";

    hugs.url = "github:AndrewBastin/hugs";
  };

  outputs = { self, nixpkgs, hugs }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
        hugs' = hugs.packages.${system}.default;
      in
        {
          # default package that builds your site
          packages.default = pkgs.runCommand "my-site" {
              nativeBuildInputs = [ hugs' ];
          } ''
            hugs build ${./.} -o $out
          '';

          # development shell
          devShells.default = pkgs.mkShell {
            packages = with pkgs; [
              # Exposes the `hugs` command in your dev shell
              hugs'
            ];
          };
        }
    );
}
```

## How to use ?
Hugs is self documenting. The binary contains all the documentation about it. Run `hugs --help` to see your options.

## Releasing
1. Bump `version` in `Cargo.toml` and run `cargo check` so `Cargo.lock` picks it up. Commit both.
2. Tag the commit and push the tag:
   ```sh
   git tag v0.2.0
   git push origin v0.2.0
   ```
The [Release workflow](.github/workflows/release.yml) builds binaries for Linux, macOS and Windows and publishes them as a GitHub Release. 
