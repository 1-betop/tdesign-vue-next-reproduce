<script setup lang="ts">
import { computed, ref } from "vue";
import { Select } from "tdesign-vue-next/esm";
import "tdesign-vue-next/esm/common/style/web/_global.less";
import "tdesign-vue-next/esm/common/style/web/theme/_index.less";

defineProps<{ msg: string }>();

const modelValue = ref(1);
const data = ref([{ label: 1, value: 1 }]);
const options = computed(() =>
  data.value.map((x) => {
    return { ...x, label: `${x.label}-A` };
  }),
);
const keyword = ref("");
</script>

<template>
  <h1>{{ msg }}</h1>

  <div class="card">
    <Select
      ref="selectRef"
      filterable
      @blur="keyword = ''"
      @search="(v: string) => (keyword = v)"
      v-model="modelValue"
      :options
    />
    <button @click="() => (data[0]!.label += 1)">修改 label</button>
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
