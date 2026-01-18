<template>
  <div class="h-[100svh] grid place-items-center">
    <div class="w-72 flex flex-col">

      <!-- Title -->
      <div class="flex items-center gap-2 justify-center mb-6">
        <img src="/logo.svg" class="w-26" />
        <h1 class="text-2xl font-bold">Login</h1>
      </div>

      <!-- Form -->
      <UiBrutalInput
        label="Email"
        placeholder="email@contoh.com"
        v-model="email"
        class="mb-4"
      />

      <UiBrutalInput
        label="Password"
        type="password"
        placeholder="••••••••"
        v-model="password"
      />
      <p class="text-sm font-bold mt-2 ml-2 ">Lupa password? <span class="text-[#008CFE]">Tekan disini</span></p>
<div class="w-full h-[2px] bg-black my-6"></div>
      <!-- Submit -->
      <UiBrutalButton class="w-full" @click="submit">
        Login
      </UiBrutalButton>

      <!-- Link -->
      <p class="text-sm text-center font-bold mt-6">
        Belum punya akun?
        <NuxtLink to="/auth/register" class="text-[#008CFE]">
          Daftar
        </NuxtLink>
        dulu ya! ^^
      </p>

    </div>
  </div>
</template>

<script setup>
const email = ref('')
const password = ref('')
const remember = ref(false)

const submit = () => {
  console.log({ email, password, remember })
}
</script>