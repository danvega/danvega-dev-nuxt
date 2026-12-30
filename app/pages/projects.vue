<script lang="ts" setup>
import type { Project, ProjectGroup } from '~/types/ui'
import { ArrowRightIcon } from '@heroicons/vue/20/solid'
import { projects, groupLabels } from '~/data/projects'

useHead({
  title: 'Dan Vega - Projects',
  meta: [
    { name: 'title', content: 'Dan Vega - Projects' },
    { name: 'description', content: 'The projects I have built and the stories behind them, from Mac apps and developer tools to an O\'Reilly book and a weekly Spring show.' },
    { property: 'og:title', content: 'Dan Vega - Projects' },
    { property: 'og:description', content: 'The projects I have built and the stories behind them.' }
  ]
});

const earliest = Math.min(...projects.map(p => Number(p.since)))
const pickSlugs = ['wrap', 'beansprout', 'elf-hunt', 'mcp-rig', 'jvm-wire', 'release-party']
const picks = pickSlugs.map(slug => projects.find(p => p.slug === slug)).filter((p): p is Project => !!p)
const categories: ProjectGroup[] = ['apps', 'tools', 'games', 'websites', 'books-and-shows']
const myPicks = { key: 'picks', label: 'My picks', projects: picks }
const filters = [
  myPicks,
  ...categories.map(key => ({
    key,
    label: groupLabels[key],
    projects: projects.filter(p => p.group === key)
  }))
]
const activeFilter = shallowRef(myPicks)
const gallery = computed(() => activeFilter.value.projects)

// Shared links can point to projects outside My picks. Show their category when the story closes.
const selectedSlug = ref<string | null>(null)
onMounted(() => {
  const slug = new URLSearchParams(window.location.search).get('p')
  const filter = filters.find(f => f.projects.some(p => p.slug === slug))
  if (filter) {
    activeFilter.value = filter
    selectedSlug.value = slug
  }
})

const selected = computed(() => gallery.value.find(p => p.slug === selectedSlug.value) ?? null)
const position = computed(() => selected.value ? gallery.value.indexOf(selected.value) + 1 : 0)

const morphSlug = ref<string | null>(null)

function withTransition(update: () => Promise<unknown>) {
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (!document.startViewTransition || reduceMotion) {
    update()
    return
  }
  document.startViewTransition(async () => {
    await update()
    await nextTick()
  })
}

// Update the address bar directly instead of going through the router. Production serves
// /projects/ with a trailing slash, and a router navigation resolves to /projects. Nuxt treats
// that as a new page: it remounts the page and starts its own view transition, which aborts ours
// and freezes the screen. A query change here never needs a navigation.
function setProject(slug: string | null) {
  const url = new URL(window.location.href)
  if (slug) url.searchParams.set('p', slug)
  else url.searchParams.delete('p')
  window.history.replaceState(window.history.state, '', url)
  selectedSlug.value = slug
  return Promise.resolve()
}

// Warm the modal's screenshot on hover or focus so it is usually cached by the time the card is clicked.
// The options mirror the NuxtImg in ProjectFrame so the browser picks the same srcset candidate.
const $img = useImage()
const prefetched = new Set<string>()

function prefetch(project: Project) {
  if (prefetched.has(project.slug)) return
  prefetched.add(project.slug)
  const { src, srcset, sizes } = $img.getSizes(`/images/projects/${project.image}`, {
    sizes: '100vw lg:960px',
    modifiers: { width: '1920', quality: $img.options.quality }
  })
  const image = new Image()
  if (sizes) image.sizes = sizes
  if (srcset) image.srcset = srcset
  image.src = src
}

function close() {
  withTransition(() => setProject(null))
}

function show(slug: string) {
  morphSlug.value = slug
  withTransition(() => setProject(slug))
}

function step(offset: number) {
  if (!selected.value) return
  const list = gallery.value
  const next = list[(position.value - 1 + offset + list.length) % list.length]
  if (next) show(next.slug)
}
</script>

<template>
  <Container class="mt-12 grow sm:mt-20">
    <header>
      <p class="font-mono text-sm text-emerald-700 dark:text-emerald-400">$ ls ~/projects</p>
      <h1 class="mt-3 text-4xl font-bold tracking-tight text-zinc-800 dark:text-zinc-100 sm:text-5xl">
        Things I’ve built.
      </h1>
      <p class="mt-3 text-pretty text-base text-zinc-600 dark:text-zinc-400 sm:text-lg">
        {{ projects.length }} projects since {{ earliest }}. Pick one to see how I built it.
      </p>
    </header>

    <div role="group" aria-label="Filter projects" class="mt-6 flex flex-wrap gap-x-5 border-b border-zinc-200 dark:border-zinc-700 sm:gap-x-7">
      <button
        v-for="filter in filters"
        :key="filter.key"
        type="button"
        :aria-pressed="activeFilter.key === filter.key"
        class="-mb-px border-b-2 border-transparent py-2.5 text-sm font-medium text-zinc-600 hover:text-zinc-900 aria-pressed:border-emerald-700 aria-pressed:text-emerald-700 dark:text-zinc-400 dark:hover:text-zinc-100 dark:aria-pressed:border-emerald-400 dark:aria-pressed:text-emerald-400"
        @click="activeFilter = filter"
      >
        {{ filter.label }}
      </button>
    </div>
    <p class="sr-only" role="status">{{ activeFilter.label }}, {{ gallery.length }} projects</p>

    <!-- Share one grid cell so switching filters preserves the tallest gallery's height.
         Only load screenshots for the visible category. -->
    <div class="grid items-start sm:mt-6">
      <ul
        v-for="filter in filters"
        :key="filter.key"
        role="list"
        :class="{ invisible: filter.key !== activeFilter.key }"
        class="col-start-1 row-start-1 min-w-0 divide-y divide-zinc-200 dark:divide-zinc-800 sm:grid sm:grid-cols-2 sm:gap-x-6 sm:gap-y-9 sm:divide-y-0 lg:grid-cols-3"
      >
        <li v-for="project in filter.projects" :key="project.slug">
          <button
            type="button"
            class="group flex w-full items-center gap-4 rounded-xl py-4 text-left focus-visible:outline-offset-4 sm:flex-col sm:items-stretch sm:gap-3 sm:py-0"
            :style="filter.key === activeFilter.key && morphSlug === project.slug && !selected ? { viewTransitionName: 'project-card' } : undefined"
            @pointerenter="prefetch(project)"
            @focus="prefetch(project)"
            @click="show(project.slug)"
          >
            <span
              class="w-1/3 shrink-0 self-start overflow-hidden rounded-xl bg-zinc-100 outline outline-1 -outline-offset-1 outline-black/10 dark:bg-zinc-800 dark:outline-white/10 sm:w-full"
              :class="project.group === 'books-and-shows' ? 'aspect-[16/10]' : 'aspect-[6/5] sm:aspect-[16/10]'"
            >
              <NuxtImg
                v-if="filter.key === activeFilter.key"
                :src="`/images/projects/${project.image}`"
                alt=""
                sizes="33vw sm:50vw md:330px lg:33vw xl:330px"
                loading="lazy"
                class="size-full object-cover motion-safe:transition-transform motion-safe:duration-300 motion-safe:group-hover:scale-105"
              />
            </span>
            <span class="min-w-0 flex-1">
              <span class="flex items-center justify-between gap-2 text-base font-semibold leading-snug tracking-tight text-zinc-800 group-hover:text-emerald-700 dark:text-zinc-100 dark:group-hover:text-emerald-400 sm:text-lg">
                {{ project.title }}
                <ArrowRightIcon class="size-4 shrink-0" aria-hidden="true" />
              </span>
              <span class="mt-1 block text-pretty text-sm leading-relaxed text-zinc-600 dark:text-zinc-400">
                {{ project.tagline }}
              </span>
            </span>
          </button>
        </li>
      </ul>
    </div>

    <ProjectsProjectModal
      :project="selected"
      :position="position"
      :total="gallery.length"
      :morph="morphSlug === selected?.slug"
      @close="close"
      @prev="step(-1)"
      @next="step(1)"
      @open="show"
    />
  </Container>
</template>
