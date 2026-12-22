# plakam-agent-tests

PLAKAM test sitesinin giriş ekranını yapay zekâ testçisiyle dener. PLAKAM'ın kaynak kodu burada yoktur.
Canlı veritabanı engellidir, hesap kullanılmaz.

    gh workflow run agent-testers.yml -f persona=elif     # başlat (elif, hakan veya mert)
    gh run watch                                         # izle
    bash scripts/collect.sh <run id>                     # raporu bu bilgisayarda aç (Git Bash)

Raporlar şifrelidir; özel anahtar yalnızca `~/.mobile-agent-testers/` klasöründedir, paylaşma.

[mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) şablonundan türetildi (MIT, `LICENSE`).
