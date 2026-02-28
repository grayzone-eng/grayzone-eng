<!-- ================================================================
     GitHub Profile README — grayzone-eng
     ================================================================ -->

<div align="center">

```
██╗      █████╗ ██╗    ██╗    ██╗███████╗    ████████╗██╗  ██╗███████╗
██║     ██╔══██╗██║    ██║    ██║██╔════╝    ╚══██╔══╝██║  ██║██╔════╝
██║     ███████║██║ █╗ ██║    ██║███████╗       ██║   ███████║█████╗
██║     ██╔══██║██║███╗██║    ██║╚════██║       ██║   ██╔══██║██╔══╝
███████╗██║  ██║╚███╔███╔╝    ██║███████║       ██║   ██║  ██║███████╗
╚══════╝╚═╝  ╚═╝ ╚══╝╚══╝    ╚═╝╚══════╝       ╚═╝   ╚═╝  ╚═╝╚══════╝
                                    O N L Y   L I M I T .
```

**法を守りながら、普通のエンジニアが断る仕事をやる。**

*グレーゾーン特化型 Web / DX エンジニア — Fukuoka, Japan*

</div>

---

## About

経営学 × Webエンジニアリングを掛け合わせ、**IT部門と経営部門の橋渡し**を行うエンジニアを目指しています。

一般的なクラウドプロバイダの規制を受けやすい業界において、**法令を遵守しながら高可用性・高レジリエンスなシステムを設計・構築**することを専門領域としています。

```
💡 「レガシーを否定しない」   — 現場の人的資産を含めたシステムを設計する
⚙  「技術を目的化しない」     — ビジネス課題の解決にのみ技術を使う
⚖  「法は越えない。グレーはいとわない」 — 合法の範囲でグレーゾーンを攻略する
```

---

## Tech Stack

### Frontend
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

### Backend / Database
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

### Infra / Ops
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

### CMS / Media
![WordPress](https://img.shields.io/badge/WordPress_Headless-21759B?style=flat-square&logo=wordpress&logoColor=white)
![ffmpeg](https://img.shields.io/badge/ffmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)

### Domain-Specific Knowledge
```
✓ Bunny.net / Bunny Stream     — アダルト許容CDN・動画配信
✓ FlokiNET / Hetzner           — オフショアVPS選定
✓ Njalla                       — 匿名ドメイン取得
✓ Docker Compose IaC           — 環境ポータビリティ設計・30分以内BAN復旧
✓ sharp / ffmpeg パイプライン  — EXIF除去・HLS変換・WebP変換
✓ WordPress ヘッドレス化        — REST API + Next.js ISR
✓ Redis                        — セッション・キャッシュ・レートリミット設計
✓ Telegram Bot API             — 業務通知自動化
✓ 風営法・各自治体条例          — 法的リスク設計
```

---

## Projects

### 🏗 infra-iac
> Docker Compose による本番インフラ IaC。  
> Nginx・WordPress・PostgreSQL・Redis・Certbot を一発起動。  
> BAN発生時 **30分以内復旧** の Runbook 付き。

`Docker` `Nginx` `PostgreSQL` `Redis` `Bash` `Let's Encrypt`

---

### 🌐 headless-wp
> WordPress REST API + Next.js ISR（revalidate=60）によるヘッドレス構成デモ。  
> WordPressの更新が最大60秒でフロントエンドに反映される。  
> 管理画面はWordPressのまま維持し教育コストゼロ。

`Next.js 14` `TypeScript` `WordPress` `ISR` `Tailwind CSS`

---

### 🎬 media-pipeline
> 画像のEXIF除去・WebP変換、動画のHLS変換・サムネイル生成、Bunny.net アップロードを  
> **一コマンドで実行**するサーバサイドCLI。  
> キャスト投稿画像の個人情報漏洩リスクを技術的に解決する。

`Node.js` `sharp` `ffmpeg` `Bunny.net` `TypeScript`

---

### 🔐 shift-api
> JWT認証・Redisトークン管理・ロールベースアクセス制御（admin/manager/cast）・  
> Telegram通知統合。Vitest による **テスト38ケース** 付き。

`Express.js` `PostgreSQL` `Redis` `JWT` `Telegram Bot` `Vitest`

---

### 📊 management-dashboard
> 風俗グループの全店舗出勤状況・シフト申請・週間稼働ランキングを  
> スクロールなしで俯瞰する経営者向けリアルタイムダッシュボード。

`HTML/CSS/JS` `マルチテナント設計` `リアルタイムUI`

---

## Education & Credentials

| | |
|---|---|
| 🎓 | BBT大学 経営学部 デジタルビジネスデザイン学科（2028年3月卒業見込み） |
| 📜 | ITパスポート 取得 |
| 🏆 | Yahoo! JAPAN — HACK U TOKYO 2019 出場 |
| 📖 | 基本情報技術者 学習中 / CISSP 取得予定 |

> **経営学を選んだ理由** — IT部門と経営部門はコンフリクトしがちである。その最適な落としどころを判断する能力を養うため、あえてエンジニアリング単科ではなく経営学を選択した。

---

## Problem → Solution

| 課題 | 解決策 |
|------|--------|
| 大手クラウドのBANリスク | FlokiNET + Bunny.net + Docker Compose IaC で30分以内復旧 |
| WordPress肥大化・表示速度劣化 | Next.jsヘッドレス化 + ISR + WebP自動変換 + CDNエッジ配信 |
| キャスト投稿画像の個人情報漏洩 | サーバサイドパイプラインでEXIF除去を全投稿に強制適用 |
| シフト・業務管理のアナログ依存 | JWT認証API + Telegram通知で申請・承認フローを内製化 |
| 経営者の多店舗状況把握コスト | 管理ダッシュボードで全店舗をリアルタイム俯瞰 |

---

## Philosophy

```javascript
const engineer = {
  rule_1: "レガシーを否定しない",
  // WordPressのシェアは世界40%超。現場スタッフの習熟度という人的資産も含めたシステムである。
  // フロントをNext.jsに分離しつつ、管理画面はWordPressのまま維持する。

  rule_2: "技術を目的化しない",
  // 複数店舗規模にマイクロサービスはオーバースペック。
  // Docker Composeの単一ホスト構成のほうが保守コストが低く、ポータビリティも高い。

  rule_3: "法は越えない。グレーはいとわない",
  // 風営法・条例を遵守した上で、
  // 大手クラウドのTOSの外側にある合法的なインフラ構成を活用する。

  location: "Fukuoka, Japan",
  available: "夜間・深夜シフト対応可",
  contact:   "grayzone.eng@proton.me",
};
```

---

<div align="center">

*Fukuoka, Japan — 2026*

</div>
