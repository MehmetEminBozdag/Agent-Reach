# Fork notları (MehmetEminBozdag/Agent-Reach)

Bu fork, `Panniantong/Agent-Reach` üzerine şu yamayı taşır:

- **SEC-02** — `agent_reach/scripts/transcribe_xiaoyuzhou.sh`: verilen çıktı yolu sembolik link ise
  yazmayı reddeder (symlink ile keyfi dosya üzerine yazmayı önler). Üst repoda yok.

Düşen yama:
- **SEC-03** (`systemd-detect-virt` PATH araması) — 1.6'da `cli.py` yeniden yazıldı, çağrı kodda artık yok.

## Kurulum ve güncelleme

Program bu klondan **editable** kurulu (`uv tool install --force --editable ~/dev/agent-reach`).
Editable kurulumda `agent-reach update` kodu üst repodan yeniden kurmaz; yalnız kanal araçlarını ve
skill'i eşitler. Bu yüzden `update` güvenli; ama kurulum rehberini (install.md) ya da
`uv tool install <üst-repo-zip>` komutunu çalıştırma: o yolla kurulursa yama silinir.

Kodu güncellemek için:

```bash
git fetch upstream && git merge upstream/main   # çakışmada yamayı koru
uv run --extra dev python -m pytest -q
git push origin main                            # gh token'ında `workflow` izni gerekir
agent-reach update --sync-only
```
