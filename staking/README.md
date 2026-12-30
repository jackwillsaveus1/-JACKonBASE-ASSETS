# JACK staking artwork on Base

The five missions show JACK on Earth, the Moon, Mars, in deep space and at Saturn.
The original staking tier determines the image. Each position has its own number,
amount and unlock date. The artwork alone grants no rights to JACK.

| Flexible | 3 months | 6 months | 1 year | 2 years |
| --- | --- | --- | --- | --- |
| ![Earth](missions/jack-flexible.png) | ![Moon](missions/jack-3-months.png) | ![Mars](missions/jack-6-months.png) | ![Deep Space](missions/jack-1-year.png) | ![Saturn](missions/jack-2-years.png) |
| Earth | Moon | Mars | Deep Space | Saturn |

[Five original PNGs](missions/) · [IPFS archive](jack-tier-art.car) · [File checksums](SHA256SUMS)

The CAR file is an exact backup of the five-image IPFS directory. Keep the
directory structure and filenames unchanged when restoring the artwork.

```text
ipfs://bafybeigxcjn3cevrmwpnune5ilgbft6ll5nifzw6w3nqtu7roxy42ezpuu/
```

To verify and import the archive with Kubo, run these commands from this folder.

```sh
sha256sum -c SHA256SUMS
ipfs dag import --pin-roots=true jack-tier-art.car
ipfs pin ls --type=recursive bafybeigxcjn3cevrmwpnune5ilgbft6ll5nifzw6w3nqtu7roxy42ezpuu
```

This page hosts public image backups. It does not accept deposits or wallet connections.
