<script setup lang="ts">
/**
 * 臺大醫 AP／DB 分機：
 * 0 原本一包、同一台主機走標準流程，AP 以 compose service name 連 db
 * 1 分機 → service name 連不到
 * 2 ① SQL 等實體檔案怎麼到 DB
 * 3 ② 標準流程在 AP 跑，又要更新到 DB
 * 4 直覺做法：寫新工具改遠端執行 → 幾乎重寫，不採用
 * 5 拆包工具：拆成 AP 包、DB 包，兩包各走標準流程
 */
import { computed } from 'vue'
import Arrow from './DrawArrow.vue'

const props = defineProps<{ frame: number }>()
const C = {
  line: '#64748b', box: '#f8fafc', stroke: '#94a3b8', text: '#334155', sub: '#64748b',
  red: '#dc2626', teal: '#0d9488', amber: '#d97706',
}

const frames = [
  { step: '原本：從打包開始就是一包，在廠商主機走標準流程；SQL 檔跟著包走，AP 用 compose 的 service name 連 db' },
  { step: '規格要求 AP、DB 分機 → AP 再也找不到 db' },
  { step: '① SQL 等實體檔案，要怎麼移到 DB 主機？', tone: 'warn' },
  { step: '② 在 AP 執行標準流程，又要能更新到 DB？', tone: 'warn' },
  { step: '直覺做法：寫新工具，把 DB 操作改成遠端執行 → 幾乎全部重寫，不想新寫工具', tone: 'warn' },
  { step: '所以只做一個拆包工具：拆成 AP 包、DB 包，兩包都走原本的標準流程', tone: 'key' },
]
const f = computed(() => Math.min(props.frame, frames.length - 1))
const step = computed(() => frames[f.value].step)
const tone = computed(() => (frames[f.value] as any).tone ?? '')

const show = (cond: boolean, delay = 0) => ({ opacity: cond ? 1 : 0, transition: `opacity 400ms ease ${delay}ms` })
const linkColor = computed(() => (f.value >= 5 ? C.teal : f.value >= 1 ? C.red : C.line))
</script>

<template>
  <div>
    <svg viewBox="0 0 880 340" class="w-full" style="height: 330px">
      <!-- ── 主機：同一台 → 分兩台 ── -->
      <g :style="show(f === 0)">
        <rect x="430" y="20" width="420" height="300" rx="10" fill="#f1f5f9" :stroke="C.stroke" />
        <text x="446" y="44" :fill="C.sub" style="font-size: 13px; font-weight: 700">廠商主機（AP、DB 同一台）</text>
      </g>
      <g :style="show(f >= 1)">
        <rect x="430" y="20" width="420" height="130" rx="10" fill="#f1f5f9" :stroke="C.stroke" />
        <text x="446" y="44" :fill="C.sub" style="font-size: 13px; font-weight: 700">AP 主機</text>
        <rect x="430" y="190" width="420" height="130" rx="10" fill="#f1f5f9" :stroke="C.stroke" />
        <text x="446" y="214" :fill="C.sub" style="font-size: 13px; font-weight: 700">DB 主機</text>
      </g>

      <!-- AP、DB 服務 -->
      <rect x="470" y="64" width="150" height="56" rx="8" :fill="C.box" :stroke="C.text" />
      <text x="545" y="98" text-anchor="middle" :fill="C.text" style="font-size: 16px; font-weight: 700">AP</text>
      <rect x="470" y="244" width="150" height="56" rx="8" :fill="C.box" :stroke="C.text" />
      <text x="545" y="278" text-anchor="middle" :fill="C.text" style="font-size: 16px; font-weight: 700">DB</text>

      <!-- AP → DB 連線 -->
      <line x1="545" y1="122" x2="545" y2="242" :stroke="linkColor" stroke-width="2"
            :stroke-dasharray="f >= 1 && f < 5 ? '6 5' : 'none'" style="transition: stroke 400ms" />
      <polygon points="539,234 545,243 551,234" :fill="linkColor" style="transition: fill 400ms" />
      <text x="556" y="176" :fill="C.sub" style="font-size: 12px" :style="show(f === 0)">以 compose service name「db」連線</text>
      <text x="556" y="176" :fill="C.red" style="font-size: 12px" :style="show(f >= 1 && f < 5)">✕ 分機後 service name 連不到</text>
      <text x="556" y="176" :fill="C.teal" style="font-size: 12px" :style="show(f >= 5)">✓ 改連 DB 主機位址</text>

      <!-- SQL 等實體檔：跟著包在 AP 這邊，拆包後跟著 DB 包到 DB 主機 -->
      <g :style="{ transform: `translateY(${f >= 5 ? 180 : 0}px)`, transition: 'transform 700ms ease' }">
        <rect x="660" y="72" width="150" height="40" rx="6" fill="#fffbeb" :stroke="C.amber" />
        <text x="735" y="97" text-anchor="middle" fill="#92400e" style="font-size: 13px">SQL 等實體檔案</text>
      </g>
      <Arrow d="M735 114 C735 200 680 270 624 272" tip="632,266 623,272 632,278" :on="f === 0" :color="C.line" />
      <Arrow d="M735 114 C735 200 680 270 624 272" tip="632,266 623,272 632,278" :on="f >= 2 && f < 5" :color="C.red" :opacity="0.8" />

      <!-- ① ② 標記 -->
      <g :style="show(f >= 2 && f < 5)">
        <circle cx="742" cy="200" r="13" :fill="C.red" />
        <text x="742" y="205" text-anchor="middle" fill="#fff" style="font-size: 14px; font-weight: 700">1</text>
      </g>
      <g :style="show(f >= 3 && f < 5)">
        <circle cx="530" cy="150" r="13" :fill="C.red" />
        <text x="530" y="155" text-anchor="middle" fill="#fff" style="font-size: 14px; font-weight: 700">2</text>
      </g>

      <!-- ── 左：原本的一包 ── -->
      <g :style="show(f < 5)">
        <rect x="40" y="42" width="250" height="116" rx="10" fill="#fff" :stroke="C.text" stroke-width="1.5" />
        <text x="56" y="68" :fill="C.text" style="font-size: 14px; font-weight: 700">完整安裝包（一包）</text>
        <rect x="56" y="84" width="48" height="28" rx="5" :fill="C.box" :stroke="C.stroke" />
        <text x="80" y="103" text-anchor="middle" :fill="C.text" style="font-size: 12px">AP</text>
        <rect x="112" y="84" width="48" height="28" rx="5" :fill="C.box" :stroke="C.stroke" />
        <text x="136" y="103" text-anchor="middle" :fill="C.text" style="font-size: 12px">DB</text>
        <rect x="168" y="84" width="106" height="28" rx="5" fill="#fffbeb" :stroke="C.amber" />
        <text x="221" y="103" text-anchor="middle" fill="#92400e" style="font-size: 12px">SQL 等實體檔案</text>
        <text x="56" y="140" :fill="C.sub" style="font-size: 12px">compose：AP ↔ db</text>
      </g>
      <Arrow d="M292 92 H466" tip="460,87 468,92 460,97" :on="f < 5" :color="C.line" />
      <text x="380" y="82" text-anchor="middle" :fill="C.sub" style="font-size: 12px" :style="show(f < 5)">標準流程</text>

      <!-- 直覺做法：不採用 -->
      <g :style="show(f === 4)">
        <rect x="40" y="200" width="250" height="84" rx="10" fill="#fef2f2" :stroke="C.red" stroke-dasharray="6 4" />
        <text x="165" y="232" text-anchor="middle" fill="#7f1d1d" style="font-size: 14px">寫新工具，DB 操作改遠端執行</text>
        <line x1="62" y1="227" x2="268" y2="227" :stroke="C.red" stroke-width="2" />
        <text x="165" y="264" text-anchor="middle" :fill="C.red" style="font-size: 13px; font-weight: 700">幾乎全部重寫 → 不採用</text>
      </g>

      <!-- ── 左：拆包之後 ── -->
      <g :style="show(f >= 5)">
        <rect x="20" y="148" width="104" height="50" rx="8" fill="#fff" :stroke="C.text" />
        <text x="72" y="178" text-anchor="middle" :fill="C.text" style="font-size: 13px">完整安裝包</text>
        <text x="186" y="178" text-anchor="middle" :fill="C.teal" style="font-size: 11.5px; font-weight: 700">eps-ap-db-splitter</text>
        <rect x="250" y="64" width="128" height="56" rx="8" fill="#f0fdfa" :stroke="C.teal" stroke-width="1.5" />
        <text x="314" y="98" text-anchor="middle" :fill="C.text" style="font-size: 14px; font-weight: 700">AP 包</text>
        <rect x="250" y="244" width="128" height="56" rx="8" fill="#f0fdfa" :stroke="C.teal" stroke-width="1.5" />
        <text x="314" y="268" text-anchor="middle" :fill="C.text" style="font-size: 14px; font-weight: 700">DB 包</text>
        <text x="314" y="288" text-anchor="middle" fill="#92400e" style="font-size: 11px">含 SQL 等實體檔案</text>
      </g>
      <Arrow d="M126 160 C180 150 190 92 246 92" tip="240,87 248,92 240,97" :on="f >= 5" :color="C.teal" :opacity="0.8" :delay="200" />
      <Arrow d="M126 186 C180 196 190 272 246 272" tip="240,267 248,272 240,277" :on="f >= 5" :color="C.teal" :opacity="0.8" :delay="200" />
      <Arrow d="M380 92 H466" tip="460,87 468,92 460,97" :on="f >= 5" :color="C.teal" :opacity="0.8" :delay="800" />
      <Arrow d="M380 272 H466" tip="460,267 468,272 460,277" :on="f >= 5" :color="C.teal" :opacity="0.8" :delay="800" />
      <text x="423" y="82" text-anchor="middle" :fill="C.teal" style="font-size: 11.5px" :style="show(f >= 5, 800)">標準流程</text>
      <text x="423" y="262" text-anchor="middle" :fill="C.teal" style="font-size: 11.5px" :style="show(f >= 5, 800)">標準流程</text>
    </svg>
    <div class="text-center" style="min-height: 30px; line-height: 30px; font-size: 15px"
         :style="{ color: tone === 'key' ? C.teal : tone === 'warn' ? C.red : '#475569', fontWeight: tone === 'key' ? 700 : 400 }">{{ step }}</div>
  </div>
</template>
