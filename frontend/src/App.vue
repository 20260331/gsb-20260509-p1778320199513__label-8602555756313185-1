<template>
  <div class="app-container">
    <UserManagement />
  </div>
</template>

<script setup>
import UserManagement from './components/UserManagement.vue'
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding-top: 20px;
  background: radial-gradient(circle at 10% 20%, rgb(242, 243, 247) 0%, rgb(228, 233, 242) 90.1%);
}
</style>
