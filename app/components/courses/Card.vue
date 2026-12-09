<script setup lang="ts">
import type { Course } from '~/types/ui'

defineProps({
  course: { type: Object as PropType<Course>, required: true },
  eager: { type: Boolean, default: false }
});
</script>

<template>
  <a :href="course.link" class="group block">
    <CoursesSpatialThumb :course="course" :eager="eager" />

    <div class="mt-5">
      <div class="flex items-center gap-2 text-sm text-zinc-500 dark:text-zinc-400">
        <span v-if="course.topic">{{ course.topic }}</span>
        <span v-if="course.topic && course.platform">&middot;</span>
        <span v-if="course.platform">{{ course.platform }}</span>
      </div>

      <h3 class="mt-2 text-base font-semibold text-zinc-800 dark:text-zinc-100 line-clamp-2 group-hover:text-blue-600 dark:group-hover:text-blue-400 transition-colors">
        {{ course.title }}
      </h3>

      <p class="mt-2 text-sm text-zinc-600 dark:text-zinc-400 line-clamp-2">
        {{ course.description }}
      </p>
    </div>
  </a>
</template>
