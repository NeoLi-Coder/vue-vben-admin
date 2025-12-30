<script setup lang="ts">
import { useRouter } from 'vue-router';

import { Page } from '@vben/common-ui';

import { NButton, NCard } from 'naive-ui';

const router = useRouter();

function goToMenu3() {
  router.push('/demos/nested/menu-3-1');
}

function goToMenu32() {
  router.push('/demos/nested/menu-3-2-1');
}

function goBack() {
  router.push('/demos/nested/menu-1');
}
</script>

<template>
  <Page title="嵌套菜单 - 第二级">
    <NCard title="第二级菜单" class="mb-4">
      <div class="space-y-4">
        <div>
          <h3 class="mb-2 text-lg font-semibold">当前位置: 第二级菜单</h3>
          <p class="text-gray-600">
            这是嵌套菜单的第二级页面，您可以继续深入导航到下级菜单或返回上级菜单。
          </p>
        </div>

        <div class="flex space-x-4">
          <NButton type="primary" @click="goToMenu3">
            前往第三级菜单 (3-1)
          </NButton>
          <NButton type="info" @click="goToMenu32">
            前往第三级菜单 (3-2-1)
          </NButton>
          <NButton @click="goBack"> 返回第一级 </NButton>
        </div>

        <div class="mt-4 rounded bg-green-50 p-4">
          <h4 class="mb-2 font-semibold text-green-800">第二级菜单特性</h4>
          <ul class="list-inside list-disc space-y-1 text-green-600">
            <li>支持多个同级菜单项</li>
            <li>每个菜单项可以有不同的子菜单结构</li>
            <li>提供返回上级菜单的功能</li>
            <li>支持横向和纵向的菜单布局</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
