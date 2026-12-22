# Security

## Reporting a problem

Please report security problems in private: open the **Security** tab of this repository and press **Report a vulnerability**. Do not open a public issue for them.

Do not attach the ZIP that **Zip logs** makes to a public issue: it can hold other players' usernames.

Only the latest version gets fixes.

## The signing key

Every release has a `manifest.json` with the SHA-256 of each file, signed with this [minisign](https://jedisct1.github.io/minisign/) public key:

```
RWTvmujraJTf2ccHXjZfiH92ZEnqzwbF59PDQpFd3EKUFLX17AW1OPZ8
```

The secret key is not on GitHub. A download that does not verify with this key is not ours, even if it is in this repository.

If the signing key ever has to be replaced, the new one will be approved with a separate recovery key, which is kept offline. Each release carries that approval in `signing.pub.minisig`, and the program checks it by itself.

## Checking a download

1. Extract the ZIP. It holds `dig.exe`, `manifest.json` and `manifest.json.minisig`.
2. Check the signature of the list:

   ```powershell
   minisign -Vm manifest.json -P RWTvmujraJTf2ccHXjZfiH92ZEnqzwbF59PDQpFd3EKUFLX17AW1OPZ8
   ```

   It must say that the signature is good, and its trusted comment must be `dig` and the version you downloaded.
3. Check that the program is the one in the list. This must print the same `sha256` that `manifest.json` gives for `dig.exe`:

   ```powershell
   (Get-FileHash dig.exe -Algorithm SHA256).Hash.ToLower()
   ```

The program also has a **Check files** button, in Settings > Info. It finds damaged files, but a copy made to deceive you could lie about it: the check above does not depend on the program.

## What the program does on your PC

- It reads Roblox's memory and sends keys and clicks to it. It does not write to the game's memory or change its files.
- It does not need to run as administrator.
- It connects only to GitHub, and only for updates: to look for a new version when it opens (not the first time, and you can turn it off in Settings > Info), when you press **Check for updates**, and when you accept an update. It sends nothing about you or your PC; GitHub sees your IP address, as any website does.
- Its settings and logs are in `%LOCALAPPDATA%\dig-rs`. Delete that folder to remove them.
