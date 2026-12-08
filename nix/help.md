Since you used `nix profile add`, Typst lives in your Nix profile, not in your dotfiles config. Reinstalling is a remove and re-add.

**1. See what's installed:**
```bash
nix profile list
```
Note the name of the Typst entry (usually `typst`). Older Nix versions show a numeric index instead.

**2. Reinstall:**
```bash
nix profile remove typst
nix profile add nixpkgs#typst
```
On older Nix, use `nix profile remove <index>` and `nix profile install nixpkgs#typst`.

If you added it from your own flake, use that source instead:
```bash
nix profile add ~/dotfiles#typst
```

**3. Or just upgrade it** (no remove needed):
```bash
nix profile upgrade typst
```
If it was installed from your flake, run `nix flake update` in the dotfiles folder first, or it will stay at the pinned version.

**4. Check:**
```bash
typst --version
which typst
```

**If `typst` isn't found after installing**, your PATH is missing the profile. Make sure this is in your shell config:
```bash
export PATH="$HOME/.nix-profile/bin:$PATH"
```
Then open a new shell.

**One caveat:** `nix profile` installs are imperative, so they won't be reproduced from your dotfiles on a new machine. If you want Typst to be part of your dotfiles, use Home Manager's `home.packages` as I showed earlier.

What exactly isn't working: is the command missing, or did it fail with an error? If so, paste the output.
