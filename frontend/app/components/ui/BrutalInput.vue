<template>
  <div class="flex flex-col gap-0.5">
    <label v-if="label" class="text-sm font-bold">
      {{ label }}
    </label>

    <input
      :type="type"
      :placeholder="placeholder"
      v-model="model"
      class="
        px-4 py-3
        rounded-lg
        bg-white
        border-4 border-black
        font-bold
        shadow-[6px_6px_0_0_#000]
        focus:outline-none
        focus:translate-x-[4px]
        focus:translate-y-[4px]
        focus:shadow-none
        transition
      "
    />
  </div>
</template>

<script setup>
const model = defineModel()

defineProps({
  label: String,
  placeholder: String,
  type: {
    type: String,
    default: 'text'
  }
})
</script>