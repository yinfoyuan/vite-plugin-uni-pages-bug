<script setup lang="ts">
definePage({
  type: 'home',
})

onMounted(() => {
  uni.redirectTo({
    url: '/pages/login',
  })
})
</script>

<template>
  <AppLogos />
  <InputEntry />
</template>

<style></style>
