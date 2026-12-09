<script lang="ts">
/*
 * Spatial course thumbnail.
 *
 * Courses with layered art get a small 3D stage: the clean background plate sits at
 * translateZ(-30px), Dan's cutout at 45px and the HTML title at 80px. Each layer is scaled
 * by (1 - z / perspective) so the flat, resting card lines up exactly like the original cover.
 * Dan's head rises above the frame: his layer is clipped at the sides and bottom only.
 * Courses without layered art fall back to the plain cover image.
 *
 * Motion: cards swing up as they scroll in and Dan rises into the featured card, both on a
 * view() timeline. Browsers without scroll-driven animations get the same keyframes, paused
 * and scrubbed by a --t value that one shared scroll listener writes. Reduced motion turns
 * all of it off and shows the finished composition.
 */
const fallbackHosts = new Set<HTMLElement>()
let listening = false
let ticking = false

// Same range as the CSS: entry 0% to entry 100%, so the art is settled once it is fully in view.
function progress(el: HTMLElement) {
  const r = el.getBoundingClientRect()
  const t = (innerHeight - r.top) / Math.max(1, r.height)
  return Math.min(1, Math.max(0, t)).toFixed(4)
}

function frame() {
  ticking = false
  fallbackHosts.forEach(el => el.style.setProperty('--t', progress(el)))
}

function onScroll() {
  if (!ticking) {
    ticking = true
    requestAnimationFrame(frame)
  }
}

function watchScroll(el: HTMLElement) {
  el.style.setProperty('--t', progress(el))
  fallbackHosts.add(el)
  if (!listening) {
    listening = true
    addEventListener('scroll', onScroll, { passive: true })
    addEventListener('resize', onScroll, { passive: true })
  }
}

function unwatchScroll(el: HTMLElement) {
  fallbackHosts.delete(el)
  if (listening && fallbackHosts.size === 0) {
    listening = false
    removeEventListener('scroll', onScroll)
    removeEventListener('resize', onScroll)
  }
}

interface SpatialArt {
  bg: string
  dan: string
  danWidth: number
  danHeight: number
  /** Cutout box as a fraction of the cover, measured from the original thumbnail. */
  left: number
  width: number
  /** How much bigger than the cover Dan is drawn, so his head clears the top edge. */
  scale: number
  origin: string
}

const DIR = '/images/courses/spatial'

const ART: Record<string, SpatialArt> = {
  'spring-boot-4-crash-course': {
    bg: `${DIR}/sb4-bg.webp`, dan: `${DIR}/sb4-dan.webp`, danWidth: 824, danHeight: 960,
    left: 0, width: 0.462, scale: 1.16, origin: '45% 100%'
  },
  'ai-for-java-developers': {
    bg: `${DIR}/ai-java-bg.webp`, dan: `${DIR}/ai-java-dan.webp`, danWidth: 518, danHeight: 560,
    left: 0.4807, width: 0.5193, scale: 1.12, origin: '62% 100%'
  },
  'graphql-for-java-developers': {
    bg: `${DIR}/graphql-bg.webp`, dan: `${DIR}/graphql-dan.webp`, danWidth: 350, danHeight: 560,
    left: 0.6621, width: 0.3379, scale: 1.15, origin: '100% 100%'
  },
  'spring-boot-3-tutorial': {
    bg: `${DIR}/spring-boot-3-bg.webp`, dan: `${DIR}/spring-boot-3-dan.webp`, danWidth: 478, danHeight: 560,
    left: 0.5117, width: 0.4773, scale: 1.12, origin: '62% 100%'
  }
}
</script>

<script setup lang="ts">
import type { Course } from '~/types/ui'

const props = defineProps({
  course: { type: Object as PropType<Course>, required: true },
  featured: { type: Boolean, default: false },
  eager: { type: Boolean, default: false }
})

const art = computed(() => ART[props.course.slug])
const danStyle = computed(() => art.value && {
  left: `${art.value.left * 100}%`,
  width: `${art.value.width * 100}%`,
  '--s': art.value.scale,
  transformOrigin: art.value.origin
})

const root = ref<HTMLElement>()
const stage = ref<HTMLElement>()
const fallback = ref(false)
let cleanup: (() => void) | undefined

onMounted(() => {
  const el = root.value
  if (!el) return
  const reduced = matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduced) return

  const sda = CSS.supports('animation-timeline: view()') && CSS.supports('view-timeline: --a block')
  if (!sda) {
    watchScroll(el)
    fallback.value = true
  }

  // Tilt toward the pointer. Layers sit at different depths, so they slide past each other.
  const st = stage.value
  if (!art.value || !st || !matchMedia('(pointer: fine)').matches) return
  const target = (el.closest('a') as HTMLElement | null) ?? el
  const thumb = st.parentElement as HTMLElement
  const max = props.featured ? 9 : 12
  const move = (e: PointerEvent) => {
    const r = thumb.getBoundingClientRect()
    const px = Math.min(1, Math.max(0, (e.clientX - r.left) / r.width)) - 0.5
    const py = Math.min(1, Math.max(0, (e.clientY - r.top) / r.height)) - 0.5
    st.style.setProperty('--ry', `${(px * max).toFixed(2)}deg`)
    st.style.setProperty('--rx', `${(py * -max * 0.85).toFixed(2)}deg`)
  }
  const enter = () => { st.style.transitionDuration = '.15s' }
  const leave = () => {
    st.style.transitionDuration = ''
    st.style.setProperty('--ry', '0deg')
    st.style.setProperty('--rx', '0deg')
  }
  target.addEventListener('pointerenter', enter)
  target.addEventListener('pointermove', move)
  target.addEventListener('pointerleave', leave)
  cleanup = () => {
    target.removeEventListener('pointerenter', enter)
    target.removeEventListener('pointermove', move)
    target.removeEventListener('pointerleave', leave)
  }
})

onBeforeUnmount(() => {
  if (root.value) unwatchScroll(root.value)
  cleanup?.()
})
</script>

<template>
  <div
    ref="root"
    class="sp"
    :class="[art ? 'sp--layered' : 'sp--plain', featured ? 'sp--featured' : 'sp--card', { 'sp--fallback': fallback }]"
  >
    <div class="sp-thumb">
      <div v-if="art" ref="stage" class="sp-stage">
        <NuxtImg
          class="sp-bg"
          :src="art.bg"
          :alt="course.title"
          width="1280"
          height="720"
          format="webp"
          :sizes="featured ? 'sm:100vw lg:560px' : 'sm:100vw md:50vw lg:330px'"
          :loading="featured || eager ? 'eager' : 'lazy'"
          :fetchpriority="featured ? 'high' : undefined"
        />

        <!-- Spring Boot 3 Crash Course: the pale band sits just in front of the plate -->
        <div v-if="course.slug === 'spring-boot-3-tutorial'" class="sp-layer sp-z1" aria-hidden="true">
          <div class="sb3-band" />
        </div>

        <div class="sp-dan-wrap">
          <NuxtImg
            class="sp-dan"
            :src="art.dan"
            alt=""
            :width="art.danWidth"
            :height="art.danHeight"
            format="webp"
            :sizes="featured ? 'sm:60vw lg:320px' : 'sm:60vw md:30vw lg:200px'"
            :loading="featured || eager ? 'eager' : 'lazy'"
            :style="danStyle"
          />
        </div>

        <div class="sp-layer sp-z3" aria-hidden="true">
          <template v-if="course.slug === 'spring-boot-4-crash-course'">
            <p class="sb4-title">
              <span class="sb4-line1">Spring<img class="sb4-leaf" src="/images/logos/spring.svg" alt="" width="108" height="108"></span>
              <span class="sb4-line2">Boot 4</span>
            </p>
          </template>

          <template v-else-if="course.slug === 'ai-for-java-developers'">
            <p class="ai-title">AI for Java<br>Developers</p>
            <p class="ai-chip">
              <img src="/images/courses/spatial/spring-ai-mark.webp" alt="" width="160" height="134">
              <span>spring</span><b>AI</b>
            </p>
          </template>

          <template v-else-if="course.slug === 'graphql-for-java-developers'">
            <p class="gql-title">
              <svg viewBox="0 0 100 100" class="gql-logo" aria-hidden="true">
                <g fill="none" stroke="currentColor" stroke-width="5" stroke-linejoin="round">
                  <path d="M50 9 85.5 29.5v41L50 91 14.5 70.5v-41Z" />
                  <path d="M50 9 85.5 70.5h-71Z" />
                </g>
                <g fill="currentColor">
                  <circle cx="50" cy="9" r="8" /><circle cx="85.5" cy="29.5" r="8" /><circle cx="85.5" cy="70.5" r="8" />
                  <circle cx="50" cy="91" r="8" /><circle cx="14.5" cy="70.5" r="8" /><circle cx="14.5" cy="29.5" r="8" />
                </g>
              </svg>
              <span>GraphQL</span>
            </p>
            <p class="gql-sub"><span>for</span>Java Developers</p>
            <p class="gql-chip">Full Course</p>
          </template>

          <template v-else-if="course.slug === 'spring-boot-3-tutorial'">
            <p class="sb3-title"><span>Spring Boot</span><span class="sb3-line2">Crash Course</span></p>
            <img class="sb3-leaf" src="/images/logos/spring.svg" alt="" width="108" height="108">
          </template>
        </div>
      </div>

      <div v-else class="sp-cover">
        <NuxtImg
          :src="`/images/courses/${course.cover}`"
          :alt="course.title"
          width="325"
          height="183"
          sizes="sm:100vw md:50vw lg:330px"
          :loading="eager ? 'eager' : 'lazy'"
          class="h-full w-full object-cover transition-transform duration-300 group-hover:scale-105"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.sp {
  --r: 0.5rem;
  position: relative;
  container-type: inline-size;
  view-timeline: --sp block;
  transform-origin: 50% 0%;
}
.sp--featured { --r: 0.75rem; }

.sp-thumb {
  position: relative;
  aspect-ratio: 16 / 9;
  perspective: 1000px;
}

/* Frame: the plate (or the plain cover) carries the rounded corners, ring and shadow. */
.sp-bg,
.sp-cover {
  border-radius: var(--r);
  box-shadow:
    0 0 0 1px rgb(24 24 27 / 0.08),
    0 22px 40px -22px rgb(24 24 27 / 0.45);
}
:global(.dark) .sp-bg,
:global(.dark) .sp-cover {
  box-shadow:
    0 0 0 1px rgb(255 255 255 / 0.1),
    0 22px 44px -20px rgb(0 0 0 / 0.8);
}
.sp-cover {
  position: absolute;
  inset: 0;
  overflow: hidden;
  background: rgb(244 244 245);
}

.sp-stage {
  position: absolute;
  inset: 0;
  transform-style: preserve-3d;
  transform: rotateX(var(--rx, 0deg)) rotateY(var(--ry, 0deg));
  transition: transform 0.6s cubic-bezier(0.2, 0.7, 0.2, 1);
}

/* Depth layers. scale = 1 - z / 1000 keeps the resting card registered. */
.sp-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transform: translateZ(-30px) scale(1.03);
}
.sp-layer {
  position: absolute;
  inset: 0;
  pointer-events: none;
}
.sp-z1 { transform: translateZ(-10px) scale(1.01); }
.sp-z3 { transform: translateZ(80px) scale(0.92); }

/* Dan: clipped to the card at the sides and bottom, free above it. */
.sp-dan-wrap {
  position: absolute;
  inset: 0;
  pointer-events: none;
  transform: translateZ(45px) scale(0.955);
  clip-path: inset(-45% 0 0 0 round 0 0 var(--r) var(--r));
}
.sp-dan {
  position: absolute;
  bottom: 0;
  height: auto;
  max-width: none;
  scale: var(--s, 1);
  filter: drop-shadow(0 1.2cqw 1.6cqw rgb(0 0 0 / 0.35));
}

/* ---------- titles (sized in container units so they track the card) ---------- */
.sp-z3 p { margin: 0; position: absolute; }

.sb4-title {
  left: 39%;
  top: 15%;
  display: flex;
  flex-direction: column;
  font-size: 12.6cqw;
  font-weight: 900;
  line-height: 0.95;
  letter-spacing: -0.035em;
  color: #f3ebd3;
  text-shadow: 0 0.4cqw 1.8cqw rgb(0 0 0 / 0.45);
}
/* The leaf sits in the line after "Spring", so it can never cover the words,
   whatever font the browser picks. */
.sb4-line1 { display: flex; align-items: center; gap: 0.14em; }
.sb4-line2 { margin-left: 0.95em; }
.sb4-leaf {
  width: 1.05em;
  height: auto;
  flex: none;
  filter: drop-shadow(0 0.6cqw 1.4cqw rgb(0 0 0 / 0.4));
}

.ai-title {
  left: 3.6%;
  top: 7%;
  font-size: 8.4cqw;
  font-weight: 900;
  line-height: 1.02;
  letter-spacing: -0.01em;
  text-transform: uppercase;
  color: #fff;
  text-shadow: 0 0.5cqw 1.6cqw rgb(0 60 20 / 0.35);
}
.ai-chip {
  left: 3.6%;
  top: 47%;
  display: flex;
  align-items: center;
  gap: 1.4cqw;
  padding: 1.6cqw 3cqw 1.6cqw 2cqw;
  border-radius: 1.2cqw;
  background: #fff;
  color: #6db33f;
  font-size: 7cqw;
  font-weight: 600;
  line-height: 1;
  letter-spacing: -0.03em;
  box-shadow: 0 1cqw 3cqw -1cqw rgb(0 60 20 / 0.5);
}
.ai-chip img { width: 8.5cqw; height: auto; }
.ai-chip b { font-weight: 700; color: #5c6670; margin-left: 0.15em; }

.gql-title {
  left: 3%;
  top: 7%;
  display: flex;
  align-items: center;
  gap: 1.6cqw;
  color: #e535ab;
  font-size: 10.6cqw;
  font-weight: 900;
  line-height: 1;
  letter-spacing: -0.03em;
}
.gql-title span {
  background: linear-gradient(180deg, #ff6fd4, #e535ab 70%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  filter: drop-shadow(0 0.3cqw 0 #fff) drop-shadow(0 0.6cqw 1.6cqw rgb(0 0 0 / 0.5));
}
.gql-logo { width: 13cqw; height: 13cqw; flex: none; filter: drop-shadow(0 0.5cqw 1.4cqw rgb(0 0 0 / 0.5)); }
.gql-sub {
  left: 3%;
  top: 34%;
  width: 62%;
  text-align: center;
  color: #fff;
  font-size: 5.2cqw;
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  text-shadow: 0 0 1.4cqw rgb(110 255 160 / 0.45), 0 0.4cqw 1.2cqw rgb(0 0 0 / 0.5);
}
.gql-sub span { display: block; font-size: 0.86em; }
/* Opaque on purpose: it sits in front of Dan's arm, where the original badge tinted his sleeve. */
.gql-chip {
  left: 5%;
  top: 57%;
  width: 66.5%;
  height: 26%;
  display: flex;
  align-items: center;
  padding-left: 4.5%;
  border-radius: 1.4cqw;
  background: linear-gradient(90deg, #3d1f52, #5a2c6e);
  color: #fff;
  font-size: 7.2cqw;
  font-weight: 800;
  letter-spacing: 0.01em;
  text-transform: uppercase;
  box-shadow: 0 1.2cqw 3cqw -1cqw rgb(0 0 0 / 0.6);
}

.sb3-band {
  position: absolute;
  left: 0;
  top: 28%;
  width: 72%;
  height: 22%;
  background: linear-gradient(90deg, rgb(255 255 255 / 0.8), rgb(255 255 255 / 0.55) 70%, rgb(255 255 255 / 0));
}
.sb3-title {
  left: 3%;
  top: 11.5%;
  display: flex;
  flex-direction: column;
  font-size: 8.7cqw;
  font-weight: 900;
  font-style: italic;
  line-height: 1;
  letter-spacing: -0.02em;
  text-transform: uppercase;
  color: #2f6e33;
}
.sb3-line2 {
  margin-top: 0.12em;
  font-style: normal;
  font-size: 0.82em;
  letter-spacing: -0.035em;
  color: #111;
}
.sb3-leaf {
  position: absolute;
  left: 2.5%;
  top: 64%;
  width: 14%;
  height: auto;
  opacity: 0.9;
}

/* ---------- scroll motion ---------- */
@keyframes sp-swing {
  from { opacity: 0.2; transform: perspective(1400px) rotateX(24deg) translateY(32px) scale(0.95); }
  to { opacity: 1; transform: none; }
}
@keyframes sp-rise {
  from { translate: 0 16%; }
  to { translate: 0 0; }
}
/* Copies for the JS fallback: a new name starts a fresh, paused animation. */
@keyframes sp-swing-fb {
  from { opacity: 0.2; transform: perspective(1400px) rotateX(24deg) translateY(32px) scale(0.95); }
  to { opacity: 1; transform: none; }
}
@keyframes sp-rise-fb {
  from { translate: 0 16%; }
  to { translate: 0 0; }
}

@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .sp--card {
      animation: sp-swing linear both;
      animation-timeline: --sp;
      animation-range: entry 0% entry 100%;
    }
    .sp--featured .sp-dan {
      animation: sp-rise linear both;
      animation-timeline: --sp;
      animation-range: entry 0% entry 100%;
    }
  }

  /* No scroll timelines: same keyframes, scrubbed by --t from the shared scroll listener. */
  .sp--fallback.sp--card,
  .sp--fallback.sp--featured .sp-dan {
    animation-timeline: auto;
    animation-duration: 1s;
    animation-timing-function: linear;
    animation-fill-mode: both;
    animation-play-state: paused;
    animation-delay: calc(var(--t, 1) * -0.999s);
  }
  .sp--fallback.sp--card { animation-name: sp-swing-fb; }
  .sp--fallback.sp--featured .sp-dan { animation-name: sp-rise-fb; }
}

@media (prefers-reduced-motion: reduce) {
  .sp-stage { transition: none; }
}
</style>
