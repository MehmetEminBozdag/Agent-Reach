# Fork notları (MehmetEminBozdag/Agent-Reach)

Bu fork, `Panniantong/Agent-Reach` üzerine şu yamayı taşır:

- **SEC-02** — `agent_reach/scripts/transcribe_xiaoyuzhou.sh`: verilen çıktı yolu sembolik link ise
  yazmayı reddeder (symlink ile keyfi dosya üzerine yazmayı önler). Üst repoda yok.

Düşen yama:
- **SEC-03** (`systemd-detect-virt` PATH araması) — 1.6'da `cli.py` yeniden yazıldı, çağrı kodda artık yok.

## Güncelleme

`agent-reach update` ve "update Agent Reach" kurulum rehberi **üst repodan** kurar; bu yamayı siler.
Onun yerine:

```bash
git fetch upstream && git merge upstream/main   # çakışmada yamayı koru
uv run --extra dev python -m pytest -q
git push origin main
uv tool install --force https://github.com/MehmetEminBozdag/Agent-Reach/archive/main.zip
```
