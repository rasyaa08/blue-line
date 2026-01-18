<template>
  <div class="h-[100svh] grid place-items-center">
    <div class="flex flex-col items-center">

      <!-- Logo + Title -->
      <img
        src="/logo.svg"
        alt="Logo"
        class="w-30 object-contain mb-6"
      />

      <!-- Buttons wrapper -->
      <div class="flex flex-col gap-0.5">
        <UiBrutalButton @click="$router.push('/auth/register-form')">
          Daftar dengan Email
        </UiBrutalButton>

        <UiBrutalButton>
          Daftar dengan Google
        </UiBrutalButton>

      </div>

      <h2 class="mt-6 text-sm font-bold">Sudah punya akun? <NuxtLink class="text-[#008CFE] active:bg-[#008CFE] active:text-white" to="/auth/login">Login</NuxtLink> disini! ^^</h2>
    </div>
  </div>
</template>