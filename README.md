# bimhouse design3 — その土地の制限いっぱいに、美しく機能的な家を3案

**インストールしただけで図面ができる。世界中どこの敷地でも。完全オフライン。**

[bim.house](https://bim.house) の設計エンジン (法規 houki + 構造 ASD + GA 5軸採点) を単一バイナリにしたもの。
敷地を渡すと、**法規の制限を調べ、その上限に近い3案**を図面ごと出力します:

- **a-historic** — その土地の「昔」の様式（緯度経度→世界12地域×24様式から自動選択。例: 日本=町家 / モロッコ=リヤド / ベルリン=ハーフティンバー）
- **b-modern** — その土地の「今」の様式（和モダン / バウハウス / トロピカルモダン…）
- **c-max** — **法規と構造の両方が通る最大ボリューム**（建ぺい上限へ外形をスケールし、houki 全項目+構造検定が通る最大を採用）

## 使い方 (macOS Apple Silicon)

```bash
chmod +x bimhouse-design3-macos-arm64
./bimhouse-design3-macos-arm64 design3 \
  --lot 16.2,16.2 --area 264 \
  --lat 43.55 --lng 144.43 \
  --zoning "第一種低層住居専用地域" \
  --out my_site
```

出力（案ごと・3秒未満・ネット不要）:
```
my_site/a-historic/  bim.json  plan.svg  section.svg  houki.json  README.md
my_site/b-modern/   …
my_site/c-max/      …
```

- `plan.svg` 配置図+1F平面 / `section.svg` 断面 — そのままブラウザで開けます
- `houki.json` 建ぺい/容積/斜線/採光/換気/省エネUA の判定
- `bim.json` は https://bim.house のビューア/エディタにそのまま読み込めます

## 正直な注意 (Honest disclaimers)

- 出力は **BIM-C 級（概念設計）** — 設計の出発点です。確認申請・実施設計は資格を持つ建築士と。
- 法規チェックは**日本の建築基準法**ベース。日本以外の敷地では幾何・気候・構造の物理チェックのみで、**現地の法規確認は必ず現地の建築士へ**。
- This is a concept-design generator (BIM-C tier). Legal checks implement the Japanese Building Standard Act; for sites outside Japan, treat output as a geometric starting point and consult a licensed local architect.
- 決定論 (--seed 再現可)・完全オフライン・テレメトリなし。

## 検証

| 敷地 | a-historic | b-modern | c-max |
|---|---|---|---|
| 弟子屈・美留和 (43.55N) | 町家 93.7点 | 和モダン 93.7点 | 利用率35.4% legal+structural ✓ |
| Marrakech (31.6N) | アドベ中庭 91.7点 | パッシブアース 94.6点 | 32.5% ✓ |
| Berlin (52.5N) | ハーフティンバー 80.1点 | バウハウス 97.9点 | 44.7% ✓ |

SHA256: `dbed4d0e9f7337c2960c0c48c74b6eabac3a8a207a18f4f199e8abb5a3a73928`

— built with [bim.house](https://bim.house) / [ATSM](https://atsm.wtf) community. Linux/Windows 版は要望があれば。
