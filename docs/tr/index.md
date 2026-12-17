---
lang: tr
layout: default
title: "銀狐の書庫｜最新アップデート・要点一覧"
---

<h1 style="word-break: keep-all; overflow-wrap: anywhere;">🦊 銀狐の最新情報・要点書庫</h1>
<p style="color:#94a3b8; font-size:0.93rem;">海外インディーゲームやOSS・自宅サーバー基盤の一次リリースノートから、実用的な変更点だけを厳選して整理した銀狐の書庫です。</p>

<details class="ginko-accordion">
  <summary>🦊 初めての方へ｜銀狐の書庫について・運営方針</summary>
  <div class="ginko-accordion-body">
    <div class="curator-flex">
      <img src="/niche-info-archive/assets/avatar-ginko.jpg" alt="書庫主・銀狐" class="ginko-avatar" loading="lazy" onerror="window.__ginkoAvatarFallback(this)">
      <div class="curator-flex-body">
        <p>当書庫は、自宅サーバー・コンテナ基盤を運用するインフラエンジニアであり、海外インディーゲームを愛する「銀狐」が編纂する実用アーカイブです。</p>
        <p>英語の一次リリースノートの丸写しや過剰な煽り表現は行わず、<strong>「実際に何が変わったのか」「自分の環境や遊び方にどう活かせるのか」</strong>という事実と実践手順だけを、図解や比較表とともに整理しています。</p>
      </div>
    </div>
  </div>
</details>

<div class="hub-banner-grid">
  <a href="/niche-info-archive/catalog/" class="hub-banner-card">
    <span class="hub-banner-badge">CATALOG</span>
    <strong>📚 追跡作品・ツール図鑑</strong>
    <p>書庫で追っている全11のゲーム・OSSの魅力、始め方、メジャー技術との接点をまとめました。</p>
  </a>
  <a href="/niche-info-archive/sake/" class="hub-banner-card hub-banner-sake">
    <span class="hub-banner-badge">RELAX</span>
    <strong>🥃 今夜の酔酒と良肴（息抜き処）</strong>
    <p>検証や攻略のあとに。書庫主・銀狐が選ぶおすすめの銘酒と肴のペアリング記録です。</p>
  </a>
</div>

<div class="filter-bar">
  <button class="filter-btn active" data-cat="ALL">Tümü</button>
  <button class="filter-btn" data-cat="GAME">🎮 Oyun Güncellemeleri</button>
  <button class="filter-btn" data-cat="OSS">🛠️ OSS ve Altyapı</button>
  <button class="filter-btn" data-cat="BOOKMARK">★ Yer İmleri</button>
</div>

<input type="text" id="searchInput" class="search-input" placeholder="🔍 Oyun, araç veya anahtar kelime ara...">
<div class="archive-meta-row">
  <span id="archive-count" class="archive-count"></span>
  <span class="search-shortcut-hint">ショートカット: <kbd>/</kbd> で検索フォーカス</span>
</div>

<div class="index-grid">
  <style data-ginko-warmth="true">.wiki-layout { display: grid; grid-template-columns: 230px minmax(0, 1fr); gap: 18px; align-items: start; margin-top: 12px; width: 100%; } .wiki-main { min-width: 0; width: 100%; }@media (max-width: 1200px) { .wiki-layout { grid-template-columns: 1fr !important; } .wiki-index { position: static !important; width: 100% !important; box-sizing: border-box !important; } }.wiki-index { position: sticky; top: 16px; padding: 12px 14px; border-radius: 12px; background: rgba(38, 29, 24, 0.85); border: 1px solid rgba(251, 191, 36, 0.28); }.wiki-index-title { font-size: 0.86rem; font-weight: 700; color: #fde68a; margin: 0 0 8px; padding-bottom: 5px; border-bottom: 1px solid rgba(251, 191, 36, 0.2); }.wiki-index-list { list-style: none; padding: 0; margin: 0 0 12px; display: flex; flex-direction: column; gap: 5px; font-size: 0.83rem; }.wiki-index-list a { color: #fef3c7; text-decoration: none; }.wiki-index-list a:hover { color: #fbbf24; text-decoration: underline; }.index-card { background: rgba(38, 29, 24, 0.82) !important; border: 1px solid rgba(251, 191, 36, 0.25) !important; border-radius: 12px !important; transition: border-color 0.2s ease, background-color 0.35s ease; }.index-card:hover { border-color: rgba(251, 191, 36, 0.65) !important; }.index-card h3 { margin: 4px 0 0 !important; font-size: 0.98rem !important; line-height: 1.45 !important; } .index-card h3 a { color: #fef3c7 !important; text-decoration: none; } .wiki-main .index-grid { display: grid !important; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)) !important; gap: 10px !important; width: 100% !important; min-width: 0 !important; } .wiki-main .index-card { min-width: 0 !important; width: 100% !important; box-sizing: border-box !important; display: flex !important; flex-direction: column !important; justify-content: space-between !important; gap: 6px !important; padding: 10px 14px !important; } .wiki-main .index-card > div, .wiki-main .index-card h3, .wiki-main .index-card h3 a, .wiki-main .index-date { min-width: 0 !important; max-width: 100% !important; word-break: break-word !important; white-space: normal !important; }.pull-cord-wrap { position: fixed; top: 0; right: 24px; z-index: 60; display: flex; flex-direction: column; align-items: center; user-select: none; }.pull-cord-btn { all: unset; cursor: pointer; display: flex; flex-direction: column; align-items: center; transition: transform 0.18s ease; }.pull-cord-btn:hover .pull-cord-ring { box-shadow: 0 0 12px rgba(251, 191, 36, 0.75); border-color: #fde68a; }.pull-cord-btn.is-pulling .pull-cord-shaft { height: 54px; }.pull-cord-cap { width: 18px; height: 10px; border-radius: 0 0 6px 6px; background: #d6d3d1; border: 1px solid #a8a29e; }.pull-cord-shaft { width: 2px; height: 38px; background: linear-gradient(to bottom, #e7e5e4, #fbbf24); transition: height 0.18s cubic-bezier(0.34, 1.56, 0.64, 1); }.pull-cord-ring { width: 14px; height: 14px; border-radius: 999px; border: 2px solid #fbbf24; background: rgba(41, 37, 36, 0.9); box-shadow: 0 0 6px rgba(251, 191, 36, 0.35); transition: all 0.25s ease; }body.ginko-lamp-lit { background-color: #2c241d !important; color: #fffbeb !important; }body.ginko-lamp-lit .wiki-index, body.ginko-lamp-lit .index-card { background: rgba(68, 53, 38, 0.92) !important; border-color: rgba(253, 224, 71, 0.45) !important; box-shadow: 0 6px 24px rgba(251, 191, 36, 0.12); }body.ginko-lamp-lit [data-atmosphere="welcome-lounge"] { background: linear-gradient(145deg, rgba(120, 53, 15, 0.65) 0%, rgba(56, 44, 32, 0.95) 100%) !important; }body.ginko-lamp-lit .pull-cord-ring { background: #fbbf24; box-shadow: 0 0 16px #fbbf24; }</style>
<div class="pull-cord-wrap"><button type="button" id="ginkoPullCord" class="pull-cord-btn" aria-pressed="false" aria-label="Pull lamp cord"><span class="pull-cord-cap"></span><span class="pull-cord-shaft"></span><span class="pull-cord-ring"></span></button></div><script>(function(){var btn=document.getElementById("ginkoPullCord");if(!btn)return;btn.addEventListener("click",function(){btn.classList.add("is-pulling");setTimeout(function(){btn.classList.remove("is-pulling");},220);var lit=document.body.classList.toggle("ginko-lamp-lit");btn.setAttribute("aria-pressed",lit?"true":"false");});})();</script>
<div class="wiki-layout">
<aside class="wiki-index" aria-label="Wiki Index">
 <div class="wiki-index-title">📑 Wiki Index</div>
 <ul class="wiki-index-list">
 <li><a href="#sec-today">🕯️ Today&#39;s Updates (2026-12-18 · 2)</a></li>
 <li><a href="/niche-info-archive/catalog/">📚 Catalog</a></li>
 <li><a href="/niche-info-archive/sake/">🥃 Sake Lounge</a></li>
 <li><a href="/niche-info-archive/briefs/">📝 Briefs</a></li>
 </ul>
 <div class="wiki-index-title">🕒 Quick Jump</div>
 <ul class="wiki-index-list">
<li><a href="/niche-info-archive/tr/oss/20261218-004802-v3723.html">【Traefik】v3.7.23におけるTLSハンドシェイク制限とACME更新</a></li>
<li><a href="/niche-info-archive/tr/oss/20261218-002358-v383.html">【Traefik】v3.8.3：TCPのTLSハンドシェイクタイムアウト適用とGateway APIのTLS設定拡張</a></li>
</ul>
 </aside>
<div class="wiki-main">
<div id="sec-today" style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin:0 0 14px;padding:8px 14px;border-radius:10px;background:rgba(69,26,3,0.45);border:1px solid rgba(251,191,36,0.35);font-size:0.86rem;">
<button type="button" id="ginkoTodayFilterBtn" data-active="0" style="all:unset;cursor:pointer;color:#fde68a;font-weight:700;">🕯️ Today&#39;s Updates (2026-12-18 · 2)</button>
<button type="button" id="ginkoTodayResetBtn" style="all:unset;cursor:pointer;color:#cbd5e1;font-size:0.78rem;display:none;">Show All</button>
</div>
<script>(function(){var fBtn=document.getElementById("ginkoTodayFilterBtn");var rBtn=document.getElementById("ginkoTodayResetBtn");if(!fBtn)return;function setTodayFilter(on){var cards=document.querySelectorAll(".wiki-main > .index-grid > .index-card");cards.forEach(function(c){var d=c.querySelector(".index-date");var isToday=d&&d.textContent.indexOf("2026-12-18")!==-1;c.style.display=(!on||isToday)?"":"none";});fBtn.setAttribute("data-active",on?"1":"0");if(rBtn)rBtn.style.display=on?"inline":"none";}fBtn.addEventListener("click",function(){var next=fBtn.getAttribute("data-active")!=="1";setTodayFilter(next);});if(rBtn){rBtn.addEventListener("click",function(){setTodayFilter(false);});}document.querySelectorAll("a[href="#sec-today"]").forEach(function(a){a.addEventListener("click",function(e){e.preventDefault();setTodayFilter(true);});});})();</script>
<article class="index-card" data-category="OSS" data-title="【Traefik】v3.7.23におけるTLSハンドシェイク制限とACME更新"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261218-004802-v3723.html">【Traefik】v3.7.23におけるTLSハンドシェイク制限とACME更新</a></h3></div><div class="index-date">📅 2026-12-18</div></article>
<article class="index-card" data-category="OSS" data-title="【Traefik】v3.8.3：TCPのTLSハンドシェイクタイムアウト適用とGateway APIのTLS設定拡張"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261218-002358-v383.html">【Traefik】v3.8.3：TCPのTLSハンドシェイクタイムアウト適用とGateway APIのTLS設定拡張</a></h3></div><div class="index-date">📅 2026-12-18</div></article>
<article class="index-card" data-category="OSS" data-title="【Traefik】v3.8.2リリース：ServersTransportのTLSオプション追加とACME更新"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261217-053713-v382.html">【Traefik】v3.8.2リリース：ServersTransportのTLSオプション追加とACME更新</a></h3></div><div class="index-date">📅 2026-12-17</div></article>
<article class="index-card" data-category="OSS" data-title="【Immich】v4.0.0-rc.3の公開と自宅サーバー運用への影響"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261217-031801-v400-rc3.html">【Immich】v4.0.0-rc.3の公開と自宅サーバー運用への影響</a></h3></div><div class="index-date">📅 2026-12-17</div></article>
<article class="index-card" data-category="GAME" data-title="【Salt and Sacrifice】シリーズ第3作「Salt and Sacrilege」が2027年発売決定"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261217-015222-677391039676288337.html">【Salt and Sacrifice】シリーズ第3作「Salt and Sacrilege」が2027年発売決定</a></h3></div><div class="index-date">📅 2026-12-17</div></article>
<article class="index-card" data-category="GAME" data-title="【RimWorld】冬の公式グッズコレクション登場とセール情報"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261217-014935-672886805331183042.html">【RimWorld】冬の公式グッズコレクション登場とセール情報</a></h3></div><div class="index-date">📅 2026-12-17</div></article>
<article class="index-card" data-category="OSS" data-title="【Docker Compose】v382リリースに伴う運用影響の確認"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-233927-v382.html">【Docker Compose】v382リリースに伴う運用影響の確認</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Traefik】バックエンド接続用ServersTransportにおけるTLS設定の拡張と最適化"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-232325-v3722.html">【Traefik】バックエンド接続用ServersTransportにおけるTLS設定の拡張と最適化</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Immich】v4.0.0に向けた破壊的変更と認証まわりの注意点"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-231625-v400-rc1.html">【Immich】v4.0.0に向けた破壊的変更と認証まわりの注意点</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Docker Compose】v5.8.0登場！Composeファイルで単発・定時実行ジョブが定義可能に"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-231038-v580.html">【Docker Compose】v5.8.0登場！Composeファイルで単発・定時実行ジョブが定義可能に</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Immich】v4.0.0-rc.2検証ガイド！破壊的変更と再開可能アップロード機能"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-212931-v400-rc2.html">【Immich】v4.0.0-rc.2検証ガイド！破壊的変更と再開可能アップロード機能</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Docker Compose】プロジェクト解決の厳格化とフック処理の改善"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-211844-v581.html">【Docker Compose】プロジェクト解決の厳格化とフック処理の改善</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Soul&#39;s Remnant】収集や演奏がもっと快適になる修正と機能改善まとめ"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-204333-4543833176605603.html">【Soul&#39;s Remnant】収集や演奏がもっと快適になる修正と機能改善まとめ</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Salt and Sacrifice】心臓部のボス不具合修正と快適な操作環境の改善"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-203840-7291311726845804.html">【Salt and Sacrifice】心臓部のボス不具合修正と快適な操作環境の改善</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Salt and Sacrifice】武器挙動やスタミナ調整でビルド構築と協力プレイが快適になるパッチ2.0.0.1変更点まとめ"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-203323-7558145049831312.html">【Salt and Sacrifice】武器挙動やスタミナ調整でビルド構築と協力プレイが快適になるパッチ2.0.0.1変更点まとめ</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Soul&#39;s Remnant】ホリデー限定イベント開催と報酬活用法"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-203315-3153638369984575.html">【Soul&#39;s Remnant】ホリデー限定イベント開催と報酬活用法</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Salt and Sacrifice】武器の挙動やマルチ仕様の調整で広がる快適なメイジ狩り"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-203108-7232741629512502.html">【Salt and Sacrifice】武器の挙動やマルチ仕様の調整で広がる快適なメイジ狩り</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Soul&#39;s Remnant】期間限定の冬イベントが開催！雪の結晶を集めて育成効率をアップさせよう"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-203048-3153638369987028.html">【Soul&#39;s Remnant】期間限定の冬イベントが開催！雪の結晶を集めて育成効率をアップさせよう</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Core Keeper】MODセキュリティ強化とクラフト消費不具合の修正"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-193226-5672383014307807.html">【Core Keeper】MODセキュリティ強化とクラフト消費不具合の修正</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Traefik】CVE脆弱性修正とクロスプロバイダー参照拒否の適用"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-182755-tory42408804v381.html">【Traefik】CVE脆弱性修正とクロスプロバイダー参照拒否の適用</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Traefik】サーバトランスポートのTLSオプション追加による設定仕様変更"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-151134-ry42408804v21166.html">【Traefik】サーバトランスポートのTLSオプション追加による設定仕様変更</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Immich】v4.0.0-rc.0の破壊的変更と設定・挙動の変更点"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-122810-455229168v400rc0.html">【Immich】v4.0.0-rc.0の破壊的変更と設定・挙動の変更点</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Hollow Knight: Silksong】ラスト・ジャッジのダメージ減少とマグマ・ベルの仕様変更"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-122759-8748148995130140.html">【Hollow Knight: Silksong】ラスト・ジャッジのダメージ減少とマグマ・ベルの仕様変更</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Core Keeper】Dave the Diverコラボアプデ実装と注目情報まとめ"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-122751-9775237496045643.html">【Core Keeper】Dave the Diverコラボアプデ実装と注目情報まとめ</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Hollow Knight: Silksong】無料大型コンテンツ海域エリア追加"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-095121-7523504123283104.html">【Hollow Knight: Silksong】無料大型コンテンツ海域エリア追加</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Core Keeper】見逃し厳禁のコラボ実装！新商人コブラから最強ペットと限定武器を入手しよう"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-095114-5669733080302756.html">【Core Keeper】見逃し厳禁のコラボ実装！新商人コブラから最強ペットと限定武器を入手しよう</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Valheim】資源ロストと装備強化の仕様変更及クロスプレイ注意報"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-062921-4278837121319113.html">【Valheim】資源ロストと装備強化の仕様変更及クロスプレイ注意報</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【ShapeHero Factory】新ヒーローや一括操作機能の追加など攻略環境が激変"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-062907-2984919765420776.html">【ShapeHero Factory】新ヒーローや一括操作機能の追加など攻略環境が激変</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Hollow Knight: Silksong】大型無料アプデ配信開始！新エリアや新クレストを見落とすな"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-062846-7524138834723321.html">【Hollow Knight: Silksong】大型無料アプデ配信開始！新エリアや新クレストを見落とすな</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Core Keeper】アトランティアン・ワーム無限増殖バグの緊急修正"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-062804-9775938650505290.html">【Core Keeper】アトランティアン・ワーム無限増殖バグの緊急修正</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Valheim】実績解除バグ修正とPS5版フレームレート安定化"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-031727-4278903563289240.html">【Valheim】実績解除バグ修正とPS5版フレームレート安定化</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Hollow Knight: Silksong】最新パッチ1.1.33404配信！ボス戦の不具合とトラップ判定の修正まとめ"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-031533-9643473055319888.html">【Hollow Knight: Silksong】最新パッチ1.1.33404配信！ボス戦の不具合とトラップ判定の修正まとめ</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Core Keeper】パフォーマンス改善と致命的な進行不能バグの修正速報"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-031513-5672270074282024.html">【Core Keeper】パフォーマンス改善と致命的な進行不能バグの修正速報</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Stardew Valley】伝説の魚の池が上方修正！金策効率アップと金曜クロバス購入バグ修正まとめ"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-031504-7448731263500640.html">【Stardew Valley】伝説の魚の池が上方修正！金策効率アップと金曜クロバス購入バグ修正まとめ</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【RimWorld】Unityから独自エンジン移行・Mod互換性と性能大幅向上注意"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-025843-2887440046817633.html">【RimWorld】Unityから独自エンジン移行・Mod互換性と性能大幅向上注意</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Valheim】バイオーム意図せぬ変化とXboxクラッシュの修正"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-025808-4278903563291153.html">【Valheim】バイオーム意図せぬ変化とXboxクラッシュの修正</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【ShapeHero Factory】インクの流速バグ修正とスコア判定の仕様変更"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-025802-7638843022574117.html">【ShapeHero Factory】インクの流速バグ修正とスコア判定の仕様変更</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Docker Compose】down -v実行時のボリューム削除挙動変更に注意"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-023953-tory15045751v572.html">【Docker Compose】down -v実行時のボリューム削除挙動変更に注意</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="OSS" data-title="【Docker Compose】設定誤検知やイメージ削除の挙動修正に要注意"><div><span class="badge badge-oss">🛠️ OSS ve Altyapı</span><h3><a href="/niche-info-archive/tr/oss/20261216-023644-tory15045751v571.html">【Docker Compose】設定誤検知やイメージ削除の挙動修正に要注意</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
<article class="index-card" data-category="GAME" data-title="【Stardew Valley】開発中の1.7アプデでクリントとサンディが結婚候補に浮上"><div><span class="badge badge-game">🎮 Oyun Güncellemeleri</span><h3><a href="/niche-info-archive/tr/game/20261216-023604-6361985249509911.html">【Stardew Valley】開発中の1.7アプデでクリントとサンディが結婚候補に浮上</a></h3></div><div class="index-date">📅 2026-12-16</div></article>
</div>
</div>
</div>