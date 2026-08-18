# 業務OS リポジトリ

Claude Code を業務の起動エンジンとして使うための設定を置く。

## 構成

| パス | 役割 |
|---|---|
| `CLAUDE.md` | 業務文脈。セッション開始時に自動で読み込まれる。**毎週月曜に This Week's Focus を更新する** |
| `.claude/skills/<name>/SKILL.md` | 1ファイル＝1業務。Claude は起動時に name と description だけ読み、必要時に本文を読む |
| `briefings/` | 朝ブリーフィングの出力先（日付ごと） |

## 実行基盤

ローカルの `cron` ではなく **Routines**（Claude 側のスケジュール実行）を使う。
PC を閉じていても動くが、制約が2つある。

- 最短実行間隔は **1時間**
- コンテナは実行のたびに破棄される。**残したい成果物は git push するか Notion / Drive に書く**

## 稼働中のスキル

| スキル | 起動 | 出力先 |
|---|---|---|
| `asa-briefing` | 平日 7:00 JST | `briefings/YYYY-MM-DD.md` |

## これから足す候補

- `kaigi-shukudai` — 会議の文字起こしから自分宛の宿題と期限を抽出（Circleback / Zoom）
- `ic-seigou-check` — 概要資料と別紙1〜8の突合、`［●］` 残存一覧、日付前後関係の検査
- `tenant-monitor` — テナント・レンダー・売主の信用モニタリング（EDINET DB / 週次）
- `mail-shiwake` — 売主・仲介・レンダー・鑑定・ER 別の仕分けと下書き（送信はしない）
- `shuji-furikaeri` — 週次振り返り
