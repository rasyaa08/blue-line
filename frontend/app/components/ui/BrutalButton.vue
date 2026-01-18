<script setup>
defineEmits(['click'])
</script>

<template>
  <button
    @click="$emit('click')"
    class="
      w-64 py-4
      rounded-lg
      font-bold
      bg-neutral-50 text-black
      border-4 border-black
      shadow-[6px_6px_0_0_#000]
      active:translate-x-[4px]
      active:translate-y-[4px]
      active:bg-[#008CFE]
      active:text-white
      active:shadow-none
      transition
      inline-flex items-center justify-center
    "
  >
    <slot />
  </button>
</template>