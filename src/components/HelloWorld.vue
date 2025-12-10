<script setup lang="ts">
import { ref } from "vue";
// import "tdesign-vue-next/dist/tdesign.min.css";
// import { DateRangePicker } from "tdesign-vue-next";
import { DateRangePicker } from "tdesign-vue-next/esm";
import "tdesign-vue-next/esm/common/style/web/_global.less";
import "tdesign-vue-next/esm/common/style/web/theme/_index.less";

defineProps<{ msg: string }>();

const date = ref(["2025-12-10 00:00:00", "2025-12-10 23:59:59"]);
</script>

<template>
  <h1>{{ msg }}</h1>

  <div class="card">
    <DateRangePicker v-model="date" enable-time-picker allow-input />
    <p>
      Edit
      <code>components/HelloWorld.vue</code> to test HMR
    </p>
  </div>
  <p class="read-the-docs">Click on the Vite and Vue logos to learn more</p>
</template>

<style scoped>
.read-the-docs {
  color: #888;
}
</style>
