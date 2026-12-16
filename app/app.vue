<script setup lang="ts">
import hanasuMascot from '~/assets/hanasuai-mascot.png'

const { loadData, isLoading, isLoaded, loadError, grandTotals, filteredMonths, languageMeta, monthOverMonth } = useStatsData()

onMounted(() => loadData())

const trailGlyphs = ['あ', 'A', '文', '語', '✦', '한', '話']
const mouseTrail = ref<{ id: number; x: number; y: number; glyph: string }[]>([])
let trailId = 0
let lastTrailTime = 0

function removeTrailGlyph(id: number) {
  mouseTrail.value = mouseTrail.value.filter(glyph => glyph.id !== id)
}

onMounted(() => {
  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)')

  function onPointerMove(event: PointerEvent) {
    if (event.pointerType !== 'mouse' || reducedMotion.matches || event.timeStamp - lastTrailTime < 80) return
    lastTrailTime = event.timeStamp
    const id = trailId++
    mouseTrail.value = [...mouseTrail.value.slice(-11), {
      id,
      x: event.clientX,
      y: event.clientY,
      glyph: trailGlyphs[id % trailGlyphs.length]!,
    }]
  }

  function onMotionChange() {
    if (reducedMotion.matches) mouseTrail.value = []
  }

  window.addEventListener('pointermove', onPointerMove, { passive: true })
  reducedMotion.addEventListener('change', onMotionChange)
  onUnmounted(() => {
    window.removeEventListener('pointermove', onPointerMove)
    reducedMotion.removeEventListener('change', onMotionChange)
  })
})

function fmt(n: number): string {
  return n.toLocaleString()
}

const summaryLanguages = computed(() =>
  languageMeta.value
    .map(lang => ({
      key: lang.key,
      label: lang.label,
      value: Number(grandTotals.value.byLanguage[lang.key] ?? 0),
      delta: monthOverMonth.value.byLanguage[lang.key] ?? { delta: 0, pct: null as number | null },
    }))
    .filter(item => item.value > 0)
    .sort((a, b) => b.value - a.value)
)

function formatDelta(delta: number, pct: number | null): string {
  const sign = delta >= 0 ? '+' : ''
  const pctText = pct === null ? 'n/a' : `${pct >= 0 ? '+' : ''}${pct.toFixed(1)}%`
  return `${sign}${delta.toLocaleString()} (${pctText})`
}

function languageStatClass(key: string): string {
  let hash = 0
  for (let i = 0; i < key.length; i++) {
    hash = key.charCodeAt(i) + ((hash << 5) - hash)
    hash |= 0
  }
  return `lang-${Math.abs(hash) % 8}`
}

onErrorCaptured((err) => {
  console.error('[HanasuStats] Component error:', err)
  return false // don't suppress
})
</script>

<template>
  <div class="dashboard">
    <div class="mouse-trail" aria-hidden="true">
      <span
        v-for="glyph in mouseTrail"
        :key="glyph.id"
        :style="{ left: `${glyph.x}px`, top: `${glyph.y}px` }"
        @animationend="removeTrailGlyph(glyph.id)"
      >{{ glyph.glyph }}</span>
    </div>
    <div class="glyph-rain" aria-hidden="true">
      <span>あ</span><span>A</span><span>語</span><span>✦</span><span>文</span><span>한</span><span>ね</span><span>↗</span>
      <span>話</span><span>가</span><span>♪</span><span>言</span><span>お</span><span>✳</span><span>字</span><span>い</span>
    </div>
    <div class="topline">
      <a class="wordmark" href="https://www.twitch.tv/hanasuai" target="_blank" rel="noopener">
        <img
          src="https://static-cdn.jtvnw.net/jtv_user_pictures/cd8f9e9e-78ea-448f-9bba-a87b67b8e323-profile_image-300x300.png"
          alt=""
          class="wordmark-avatar"
        />
        <span>HANASU<span class="wordmark-accent">AI</span><small> / STATS</small></span>
      </a>
      <span class="topline-note"><span class="topline-dot"></span> A LITTLE CHAT GOES A LONG WAY</span>
    </div>

    <header class="dash-header">
      <div class="profile-banner">
        <div class="hero-copy">
          <div class="eyebrow"><span class="eyebrow-line"></span> YOUR CHAT, WITHOUT BORDERS</div>
          <h1 class="dash-title">One chat.<br /><span>More voices.</span></h1>
          <p class="hero-description">Born to help Japanese DJs connect with viewers around the world. Made for every Twitch chat where language shouldn't get in the way.</p>
          <div class="profile-info">
            <a href="https://www.twitch.tv/hanasuai" target="_blank" rel="noopener" class="profile-avatar-link">
              <img
                src="https://static-cdn.jtvnw.net/jtv_user_pictures/cd8f9e9e-78ea-448f-9bba-a87b67b8e323-profile_image-300x300.png"
                alt="HanasuAI avatar"
                class="profile-avatar"
              />
            </a>
            <div>
              <div class="profile-name-row"><strong>HanasuAI</strong><span>THE CHAT TRANSLATION BOT</span></div>
              <p class="profile-about">Translating messages, connecting communities. <span lang="ja">チャットをつなぐ、ことばをつなぐ。</span></p>
            </div>
          </div>
          <a href="https://www.twitch.tv/hanasuai" target="_blank" rel="noopener" class="twitch-badge">
            <svg viewBox="0 0 24 24" fill="currentColor" width="15" height="15" aria-hidden="true"><path d="M11.571 4.714h1.715v5.143H11.57zm4.715 0H18v5.143h-1.714zM6 0L1.714 4.286v15.428h5.143V24l4.286-4.286h3.428L22.286 12V0zm14.571 11.143l-3.428 3.428h-3.429l-3 3v-3H6.857V1.714h13.714z"/></svg>
            Find me on Twitch <span aria-hidden="true">↗</span>
          </a>
        </div>
        <div class="hero-art" aria-hidden="true">
          <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
          <img :src="hanasuMascot" alt="" class="hero-mascot" />
          <div class="art-caption">WORDS TRAVEL FARTHER<br /><span>ことばの架け橋</span></div>
          <div class="chat-bubble bubble-one"><span class="bubble-label">CHAT MESSAGE</span>こんにちは！ <span class="bubble-spark">✳</span></div>
          <div class="translate-mark">文<span>↗</span>A</div>
          <div class="chat-bubble bubble-two"><span class="bubble-label">TRANSLATION</span>Hello there! <span class="bubble-heart">♥</span></div>
          <span class="art-star star-one">✳</span><span class="art-star star-two">✦</span>
        </div>
      </div>
    </header>

    <!-- Loading / Error -->
    <div v-if="isLoading" class="status-card">
      <div class="spinner"></div>
      <span>Loading statistics…</span>
    </div>

    <div v-else-if="loadError" class="status-card error">
      ⚠ {{ loadError }}
    </div>

    <template v-else-if="isLoaded">

      <div class="section-heading">
        <div><p class="section-kicker">THE CONVERSATION, BY THE NUMBERS</p><h2>Explore the stats<span>.</span></h2></div>
        <p>Pick your view. Find your story.</p>
      </div>

      <section class="section">
        <FilterPanel />
      </section>

      <div v-if="grandTotals.total === 0" class="empty-state" role="status">
        <img :src="hanasuMascot" alt="" class="empty-mascot" />
        <div>
          <p class="empty-kicker">A LITTLE QUIET IN CHAT</p>
          <h2>No translations found just yet.</h2>
          <p>Try choosing different channels, languages, or dates to find a conversation.</p>
        </div>
      </div>

      <!-- Summary row -->
      <section class="summary-row">
        <div
          v-for="lang in summaryLanguages"
          :key="lang.key"
          class="stat-card"
        >
          <div class="stat-topline"><span>TRANSLATED TO</span><span>↗</span></div>
          <div class="stat-value" :class="languageStatClass(lang.key)">{{ fmt(lang.value) }}</div>
          <div class="stat-label">→ {{ lang.label }}</div>
          <div
            v-if="monthOverMonth.hasPrevious"
            class="stat-delta"
            :class="{ up: (lang.delta.delta ?? 0) >= 0, down: (lang.delta.delta ?? 0) < 0 }"
          >
            {{ formatDelta(lang.delta.delta ?? 0, lang.delta.pct ?? null) }} vs prev month
          </div>
        </div>
        <div class="stat-card stat-card-total">
          <div class="stat-topline"><span>ALL TOGETHER</span><span>✳</span></div>
          <div class="stat-value">{{ fmt(grandTotals.total) }}</div>
          <div class="stat-label">Total Translations</div>
          <div
            v-if="monthOverMonth.hasPrevious"
            class="stat-delta"
            :class="{ up: monthOverMonth.total.delta >= 0, down: monthOverMonth.total.delta < 0 }"
          >
            {{ formatDelta(monthOverMonth.total.delta, monthOverMonth.total.pct) }} vs prev month
          </div>
        </div>
        <div class="stat-card">
          <div class="stat-topline"><span>THE TIMELINE</span><span>◷</span></div>
          <div class="stat-value">{{ filteredMonths.length }}</div>
          <div class="stat-label">Months Shown</div>
        </div>
      </section>

      <!-- Line chart: translation trends over time -->
      <section class="section">
        <div class="chart-card">
          <div class="chart-kicker"><span>01 / THE BIG PICTURE</span><span>↗</span></div>
          <h2 class="chart-title">Translation Trends Over Time</h2>
          <p class="chart-desc">Every line is a conversation in motion.</p>
          <div class="chart-area tall">
            <ChartsLineChart />
          </div>
        </div>
      </section>

      <!-- Bar + Donut side by side -->
      <section class="section two-col">
        <div class="chart-card">
          <div class="chart-kicker"><span>02 / THE COMMUNITIES</span><span>↗</span></div>
          <h2 class="chart-title">Translations per Channel</h2>
          <p class="chart-desc">Total in selected period, sorted by volume</p>
          <div class="chart-area medium">
            <ChartsBarChart />
          </div>
        </div>

        <div class="chart-card">
          <div class="chart-kicker"><span>03 / THE MIX</span><span>◉</span></div>
          <h2 class="chart-title">Translation Split</h2>
          <p class="chart-desc">Share by channel or language in selected period</p>
          <div class="chart-area medium">
            <ChartsDonutChart />
          </div>
        </div>
      </section>

      <!-- Stacked bar: channel composition per month -->
      <section class="section">
        <div class="chart-card">
          <div class="chart-kicker"><span>04 / MONTH BY MONTH</span><span>✳</span></div>
          <h2 class="chart-title">Monthly Channel Composition</h2>
          <p class="chart-desc">Combined selected-language translations, stacked by channel</p>
          <div class="chart-area tall">
            <ChartsStackedBarChart />
          </div>
        </div>
      </section>

    </template>

    <footer class="dash-footer"><span>MADE FOR THE MESSAGES IN BETWEEN <span aria-hidden="true">✳</span></span><span>HANASUAI / STATS</span></footer>
  </div>
</template>

<style>
.dashboard {
  max-width: 1400px;
  margin: 0 auto;
  padding: 24px 20px 48px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.dash-header { padding: 4px 0 8px; }

.profile-banner {
  display: flex;
  align-items: center;
  gap: 20px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 20px 24px;
}

.profile-avatar-link { flex-shrink: 0; }
.profile-avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  border: 2px solid #9147ff;
  display: block;
  transition: transform 0.2s;
}
.profile-avatar:hover { transform: scale(1.05); }

.profile-info {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 0;
}

.profile-name-row {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.twitch-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  background: #9147ff;
  color: #fff;
  font-size: 11px;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: 20px;
  text-decoration: none;
  transition: background 0.15s;
  white-space: nowrap;
}
.twitch-badge:hover { background: #772ce8; }

.profile-about {
  font-size: 13px;
  color: var(--text);
  line-height: 1.5;
  margin: 0;
}
.profile-about-jp {
  font-size: 12px;
  color: var(--text-muted);
}

.header-inner {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 16px;
}
.dash-title {
  font-size: 26px;
  font-weight: 700;
  color: var(--text-bright);
  letter-spacing: -0.02em;
}
.dash-subtitle {
  font-size: 13px;
  color: var(--text-muted);
  margin-top: 2px;
}

.status-card {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 40px;
  color: var(--text-muted);
  font-size: 15px;
}
.status-card.error { color: #e06060; }

.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid var(--border);
  border-top-color: var(--accent-primary);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

.summary-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
  gap: 12px;
}
.stat-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 16px 20px;
  text-align: center;
}
.stat-value {
  font-size: 28px;
  font-weight: 700;
  color: var(--text-bright);
  line-height: 1.2;
  letter-spacing: -0.03em;
}
.stat-value.lang-0 { color: hsl(205, 80%, 62%); }
.stat-value.lang-1 { color: hsl(26, 85%, 62%); }
.stat-value.lang-2 { color: hsl(142, 65%, 55%); }
.stat-value.lang-3 { color: hsl(292, 70%, 66%); }
.stat-value.lang-4 { color: hsl(348, 78%, 63%); }
.stat-value.lang-5 { color: hsl(52, 85%, 60%); }
.stat-value.lang-6 { color: hsl(180, 62%, 58%); }
.stat-value.lang-7 { color: hsl(255, 75%, 68%); }
.stat-label {
  font-size: 11px;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-top: 4px;
}
.stat-delta {
  margin-top: 6px;
  font-size: 11px;
}
.stat-delta.up { color: #6ad27d; }
.stat-delta.down { color: #ff8b8b; }

.section { width: 100%; }
.two-col {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  align-items: start;
}

.chart-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 20px 20px 16px;
}
.chart-title {
  font-size: 15px;
  font-weight: 600;
  color: var(--text-bright);
  margin-bottom: 2px;
}
.chart-desc {
  font-size: 11px;
  color: var(--text-muted);
  margin-bottom: 14px;
}
.chart-area {
  position: relative;
  width: 100%;
  height: 340px;
}
.chart-area.tall   { height: 420px; }
.chart-area.medium { height: 380px; }

@media (max-width: 900px) {
  .summary-row { grid-template-columns: 1fr 1fr; }
  .two-col     { grid-template-columns: 1fr; }
}
@media (max-width: 600px) {
  .profile-banner { flex-direction: column; align-items: flex-start; gap: 14px; }
  .profile-avatar { width: 64px; height: 64px; }
}
@media (max-width: 540px) {
  .stat-value { font-size: 22px; }
}

/* A chat-inspired visual layer around the existing statistics. */
.dashboard { max-width: 1440px; padding: 0 32px 32px; gap: 20px; }
.dashboard > :not(.glyph-rain):not(.mouse-trail) { position: relative; z-index: 1; }
.mouse-trail { position: fixed; inset: 0; z-index: 5; overflow: hidden; pointer-events: none; }
.mouse-trail span { position: absolute; color: #dec6ff; font-size: 15px; font-weight: 700; text-shadow: 0 0 10px #a970ff; animation: trail-fade .8s ease-out forwards; }
@keyframes trail-fade {
  from { opacity: .85; transform: translate(-50%, -50%) scale(.8); }
  to { opacity: 0; transform: translate(-50%, 18px) rotate(20deg) scale(1.2); }
}
.topline {
  min-height: 76px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}
.wordmark { display: inline-flex; align-items: center; gap: 10px; color: var(--text-bright); text-decoration: none; font-size: 15px; font-weight: 900; letter-spacing: .04em; }
.wordmark-avatar { display: block; width: 36px; height: 36px; border: 2px solid #b48aff; border-radius: 50%; object-fit: cover; }
.wordmark-accent { color: #c3a0ff; }
.wordmark small { color: var(--text-muted); font-size: 9px; letter-spacing: .12em; }
.topline-note { color: #aaa0b2; font-size: 9px; font-weight: 700; letter-spacing: .16em; }
.topline-dot { display: inline-block; width: 6px; height: 6px; margin-right: 7px; border-radius: 50%; background: #bc9aff; }
.dash-header { padding: 0; }
.profile-banner {
  position: relative;
  min-height: 280px;
  overflow: hidden;
  align-items: stretch;
  justify-content: space-between;
  gap: 20px;
  padding: 26px 36px;
  border-color: #514064;
  border-radius: 20px;
  background: radial-gradient(circle at 75% 45%, #53366c 0, transparent 37%), linear-gradient(115deg, #261c34 0%, #21192d 55%, #30203d 100%);
  box-shadow: var(--shadow);
}
.profile-banner::before {
  content: '';
  position: absolute;
  inset: 0;
  pointer-events: none;
  opacity: .16;
  background-image: linear-gradient(#c9aaf5 1px, transparent 1px), linear-gradient(90deg, #c9aaf5 1px, transparent 1px);
  background-size: 54px 54px;
  mask-image: linear-gradient(90deg, transparent 30%, #000);
}
.hero-copy { position: relative; z-index: 1; max-width: 620px; }
.eyebrow, .section-kicker, .chart-kicker, .stat-topline, .bubble-label, .art-caption, .dash-footer {
  font-size: 10px;
  font-weight: 800;
  letter-spacing: .13em;
}
.eyebrow { display: flex; align-items: center; gap: 9px; color: #d7bcff; }
.eyebrow-line { width: 25px; height: 2px; background: #caaaff; }
.dash-title { margin: 10px 0 8px; font-size: clamp(32px, 3.4vw, 48px); line-height: 1.04; letter-spacing: -.055em; font-weight: 800; }
.dash-title span { color: #d3b3ff; }
.hero-description { max-width: 420px; color: #d3c7d9; font-size: 13px; line-height: 1.5; }
.profile-info { flex-direction: row; align-items: center; gap: 11px; margin-top: 13px; }
.profile-avatar { width: 40px; height: 40px; border-color: #c4a0ff; }
.profile-name-row { gap: 8px; line-height: 1.3; }
.profile-name-row strong { color: #fff; font-size: 12px; }
.profile-name-row span { color: #bb9bd1; font-size: 9px; font-weight: 700; letter-spacing: .08em; }
.profile-about { color: #c9bfd0; font-size: 11px; }
.profile-about span { color: #a99bb5; }
.twitch-badge { gap: 9px; margin-top: 13px; padding: 8px 12px; border-radius: 8px; background: #a970ff; color: #160e20; font-size: 11px; }
.twitch-badge:hover { background: #c49aff; }
.twitch-badge span { font-size: 15px; }
.hero-art { position: relative; flex: 0 1 490px; min-width: 360px; }
.hero-mascot { position: absolute; z-index: 1; bottom: -26px; left: 50%; height: calc(100% + 24px); max-width: 70%; object-fit: contain; object-position: bottom; transform: translateX(-50%); filter: drop-shadow(0 10px 24px #10071980); animation: mascot-float 6s ease-in-out infinite; }
.orbit { position: absolute; top: 50%; left: 52%; width: 220px; height: 220px; border: 1px solid rgba(222, 194, 255, .2); border-radius: 50%; transform: translate(-50%, -50%); }
.orbit-two { width: 300px; height: 300px; border-style: dashed; opacity: .55; }
.glyph-rain { position: fixed; inset: 0; z-index: 0; overflow: hidden; pointer-events: none; }
.glyph-rain span { position: absolute; top: -25px; color: #d7bcff; font-size: 14px; font-weight: 700; opacity: 0; animation: glyph-fall 18s linear infinite; }
.glyph-rain span:nth-child(1) { left: 8%; animation-delay: -2s; }
.glyph-rain span:nth-child(2) { left: 22%; animation-delay: -7s; animation-duration: 12s; }
.glyph-rain span:nth-child(3) { left: 38%; animation-delay: -4s; animation-duration: 14s; }
.glyph-rain span:nth-child(4) { left: 50%; animation-delay: -9s; }
.glyph-rain span:nth-child(5) { left: 64%; animation-delay: -1s; animation-duration: 13s; }
.glyph-rain span:nth-child(6) { left: 76%; animation-delay: -6s; animation-duration: 11s; }
.glyph-rain span:nth-child(7) { left: 88%; animation-delay: -3s; animation-duration: 15s; }
.glyph-rain span:nth-child(8) { left: 96%; animation-delay: -8s; animation-duration: 12s; }
.glyph-rain span:nth-child(9) { left: 13%; animation-delay: -11s; animation-duration: 20s; }
.glyph-rain span:nth-child(10) { left: 28%; animation-delay: -15s; animation-duration: 17s; }
.glyph-rain span:nth-child(11) { left: 34%; animation-delay: -8s; animation-duration: 21s; }
.glyph-rain span:nth-child(12) { left: 46%; animation-delay: -13s; animation-duration: 19s; }
.glyph-rain span:nth-child(13) { left: 58%; animation-delay: -4s; animation-duration: 22s; }
.glyph-rain span:nth-child(14) { left: 70%; animation-delay: -17s; animation-duration: 20s; }
.glyph-rain span:nth-child(15) { left: 82%; animation-delay: -12s; animation-duration: 18s; }
.glyph-rain span:nth-child(16) { left: 93%; animation-delay: -6s; animation-duration: 23s; }
.art-caption { position: absolute; top: 2px; right: 0; color: #cbb2db; text-align: right; line-height: 1.7; font-size: 9px; }
.art-caption span { color: #a98eb8; letter-spacing: .08em; }
.chat-bubble { position: absolute; z-index: 2; min-width: 190px; padding: 13px 17px; border: 1px solid #aa83c4; border-radius: 12px 12px 12px 3px; background: #382545; color: #fff7ff; box-shadow: 0 12px 30px #130a1b66; font-size: 19px; font-weight: 700; animation: float-chat 6s ease-in-out infinite; }
.bubble-label { display: block; margin-bottom: 4px; color: #c2a8d1; font-size: 8px; }
.bubble-one { top: 19%; left: 4%; transform: rotate(-5deg); }
.bubble-two { right: 3%; bottom: 14%; border-color: #cbb7e3; border-radius: 12px 12px 3px 12px; background: #e7d9f4; color: #332140; transform: rotate(4deg); animation-delay: -3s; }
.bubble-two .bubble-label { color: #785f88; }
.bubble-spark { float: right; color: #e6bbff; }
.bubble-heart { float: right; color: #b2679b; }
.translate-mark { position: absolute; z-index: 2; bottom: 8%; left: 9%; display: grid; place-items: center; width: 52px; height: 52px; border: 1px solid #c5a6e3; border-radius: 16px; background: #a970ff; color: #291b39; font-size: 18px; font-weight: 800; transform: rotate(-10deg); box-shadow: 0 0 35px #aa70ff66; }
.translate-mark span { position: absolute; top: 8px; right: 11px; font-size: 14px; }
.art-star { position: absolute; color: #e6cbff; }
.star-one { top: 19%; right: 20%; font-size: 24px; animation: twinkle 4s ease-in-out infinite; }
.star-two { bottom: 15%; left: 17%; font-size: 18px; animation: twinkle 4s ease-in-out -2s infinite; }
@keyframes float-chat { 50% { translate: 0 -9px; } }
@keyframes mascot-float { 50% { translate: 0 -5px; } }
@keyframes twinkle { 50% { opacity: .4; transform: scale(.75); } }
@keyframes glyph-fall {
  0% { opacity: 0; transform: translateY(0) rotate(-12deg); }
  15%, 80% { opacity: .22; }
  100% { opacity: 0; transform: translateY(calc(100vh + 50px)) rotate(18deg); }
}
.section-heading { display: flex; justify-content: space-between; align-items: end; gap: 16px; margin: 25px 0 0; }
.section-heading h2 { color: var(--text-bright); font-size: 28px; letter-spacing: -.04em; line-height: 1.2; }
.section-heading h2 span { color: #b88aff; }
.section-heading > p { color: var(--text-muted); font-size: 12px; }
.section-kicker { color: #b595d2; margin-bottom: 7px; }
.empty-state { display: flex; align-items: center; gap: 20px; min-height: 120px; padding: 14px 24px 0; overflow: hidden; border: 1px solid #594164; border-radius: var(--radius); background: linear-gradient(110deg, #30223a, var(--bg-card)); box-shadow: var(--shadow); }
.empty-mascot { align-self: end; width: 95px; height: 105px; object-fit: cover; object-position: top; }
.empty-state > div { padding-bottom: 14px; }
.empty-kicker { margin-bottom: 4px; color: #d3b3ff; font-size: 9px; font-weight: 800; letter-spacing: .13em; }
.empty-state h2 { color: var(--text-bright); font-size: 17px; }
.empty-state p:last-child { margin-top: 3px; color: var(--text-muted); font-size: 12px; }
.summary-row { gap: 12px; }
.stat-card { min-width: 0; padding: 16px 18px 19px; text-align: left; box-shadow: var(--shadow); }
.stat-card-total { border-color: #765c93; background: linear-gradient(135deg, #352443, #241b30); }
.stat-topline { display: flex; justify-content: space-between; gap: 8px; margin-bottom: 18px; color: #a79bb0; font-size: 9px; }
.stat-topline span:last-child { color: #c5a2ed; font-size: 14px; line-height: 1; }
.stat-value { font-size: clamp(22px, 2.2vw, 30px); overflow-wrap: anywhere; }
.stat-label { margin-top: 7px; color: #c7bdcd; font-size: 10px; font-weight: 700; }
.two-col { gap: 20px; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); }
.chart-card { min-width: 0; padding: 22px; box-shadow: var(--shadow); }
.chart-kicker { display: flex; justify-content: space-between; margin-bottom: 13px; color: #b497ca; font-size: 9px; }
.chart-kicker span:last-child { color: #d3b4f4; font-size: 14px; }
.chart-title { font-size: 19px; letter-spacing: -.025em; }
.chart-desc { color: var(--text-muted); font-size: 12px; margin: 3px 0 18px; }
.dash-footer { display: flex; justify-content: space-between; gap: 15px; padding: 20px 2px 0; border-top: 1px solid var(--border); color: #8e8298; font-size: 9px; }
.dash-footer span span { color: #c59df2; }
@media (max-width: 900px) {
  .profile-banner { padding: 26px; }
  .hero-art { min-width: 290px; }
  .orbit-two { width: 300px; height: 300px; }
  .two-col { grid-template-columns: 1fr; }
}
@media (max-width: 700px) {
  .dashboard { padding: 0 16px 26px; gap: 16px; }
  .topline { min-height: 65px; }
  .topline-note { display: none; }
  .profile-banner { flex-direction: column; padding: 24px 20px 14px; }
  .hero-art { flex: none; width: 100%; min-width: 0; height: 150px; overflow: hidden; }
  .hero-mascot { bottom: 0; height: 155px; }
  .orbit { width: 200px; height: 200px; }
  .orbit-two { width: 260px; height: 260px; }
  .art-caption { top: 5px; }
  .chat-bubble { min-width: 0; width: 120px; padding: 7px 9px; font-size: 12px; }
  .bubble-one { top: 12%; left: 0; }
  .bubble-two { right: 1%; bottom: 5%; }
  .translate-mark { width: 42px; height: 42px; border-radius: 13px; font-size: 15px; }
  .star-two { bottom: 12%; }
  .section-heading { margin-top: 18px; }
  .section-heading > p { display: none; }
  .chart-card { padding: 18px 15px; }
  .chart-area.tall { height: 350px; }
  .empty-state { gap: 12px; padding: 12px 14px 0; }
  .empty-mascot { width: 65px; height: 85px; flex-shrink: 0; }
}
@media (max-width: 400px) {
  .profile-name-row span { display: none; }
  .summary-row { grid-template-columns: 1fr 1fr; }
  .stat-card { padding: 14px; }
  .dash-footer { flex-direction: column; }
}
@media (prefers-reduced-motion: reduce) {
  .glyph-rain, .mouse-trail { display: none; }
}
</style>
