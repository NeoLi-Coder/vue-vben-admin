<script setup lang="ts">
import { useRouter } from 'vue-router';

import { Page } from '@vben/common-ui';

import { NButton, NCard } from 'naive-ui';

const router = useRouter();

function goToMenu2() {
  router.push('/demos/nested/menu-2-1');
}

function goToMenu3() {
  router.push('/demos/nested/menu-3-1');
}
</script>

<template>
  <Page title="嵌套菜单 - 第一级">
    <NCard title="第一级菜单" class="mb-4">
      <div class="space-y-4">
        <div>
          <h3 class="mb-2 text-lg font-semibold">当前位置: 第一级菜单</h3>
          <p class="text-gray-600">
            这是嵌套菜单的第一级页面，您可以继续深入导航到下级菜单。
          </p>
        </div>

        <div class="flex space-x-4">
          <NButton type="primary" @click="goToMenu2"> 前往第二级菜单 </NButton>
          <NButton type="info" @click="goToMenu3"> 前往第三级菜单 </NButton>
        </div>

        <div class="mt-4 rounded bg-blue-50 p-4">
          <h4 class="mb-2 font-semibold text-blue-800">嵌套菜单说明</h4>
          <ul class="list-inside list-disc space-y-1 text-blue-600">
            <li>支持无限层级的菜单嵌套</li>
            <li>每个菜单级别都有独立的页面</li>
            <li>提供清晰的导航路径</li>
            <li>支持快速跳转到任意层级</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
