<template>
  <div class="app-container">
    <t-space class="adornment-select" direction="vertical">
      <t-button theme="primary" @click="visibleModelessDrag = true">非模态对话框</t-button>
      <t-input-adornment>
        <template #prepend>
          <t-select
            auto-width
            :options="
              ['http://', 'https://'].map((value) => ({
                label: value,
                value
              }))
            "
            default-value="http://"
          />
        </template>
        <t-input placeholder="请输入内容" />
      </t-input-adornment>

      <t-input-adornment>
        <template #append>
          <t-select
            auto-width
            :options="
              ['.com', '.cn', '.net', '.org'].map((value) => ({
                label: value,
                value
              }))
            "
            default-value=".cn"
          />
        </template>
        <t-tag-input placeholder="请输入内容" />
      </t-input-adornment>

      <t-input-adornment>
        <template #prepend>
          <t-select
            auto-width
            :options="
              ['http://', 'https://'].map((value) => ({
                label: value,
                value
              }))
            "
            default-value="http://"
          />
        </template>
        <template #append>
          <t-select
            auto-width
            :options="
              ['.com', '.cn', '.net', '.org'].map((value) => ({
                label: value,
                value
              }))
            "
            default-value=".cn"
          />
        </template>
        <t-select
          :options="['tencent', 'qq', 'cloud.tencent'].map((value) => ({ label: value, value }))"
          default-value="tencent"
        />
      </t-input-adornment>
    </t-space>
  </div>
  <t-dialog
    v-model:visible="visibleModelessDrag"
    header="非模态对话框"
    mode="modeless"
    draggable
    :on-confirm="() => (visibleModelessDrag = false)"
  >
    <template #body>
      <div>我是内容</div>
      <div>我是内容</div>
      <div>我是内容</div>
    </template>
  </t-dialog>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const visibleModelessDrag = ref(false)
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.adornment-select {
  width: 200px;
}
</style>
