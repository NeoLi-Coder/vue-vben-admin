<script setup lang="ts">
import { useRouter } from 'vue-router';

import { Page } from '@vben/common-ui';

import { NButton, NCard } from 'naive-ui';

const router = useRouter();

function goBack() {
  router.push('/demos/nested/menu-2-1');
}

function goToRoot() {
  router.push('/demos/nested/menu-1');
}
</script>

<template>
  <Page title="嵌套菜单 - 第三级">
    <NCard title="第三级菜单" class="mb-4">
      <div class="space-y-4">
        <div>
          <h3 class="mb-2 text-lg font-semibold">当前位置: 第三级菜单</h3>
          <p class="text-gray-600">
            这是嵌套菜单的第三级页面，您可以返回上级菜单或直接跳转到根菜单。
          </p>
        </div>

        <div class="flex space-x-4">
          <NButton type="primary" @click="goBack"> 返回第二级 </NButton>
          <NButton type="info" @click="goToRoot"> 返回第一级 </NButton>
        </div>

        <div class="mt-4 rounded bg-purple-50 p-4">
          <h4 class="mb-2 font-semibold text-purple-800">第三级菜单特性</h4>
          <ul class="list-inside list-disc space-y-1 text-purple-600">
            <li>支持深层级的菜单导航</li>
            <li>提供快速返回任意上级菜单的功能</li>
            <li>支持面包屑导航显示当前位置</li>
            <li>菜单结构清晰，易于维护</li>
          </ul>
        </div>

        <div class="mt-4 rounded bg-yellow-50 p-4">
          <h4 class="mb-2 font-semibold text-yellow-800">深层菜单最佳实践</h4>
          <ul class="list-inside list-disc space-y-1 text-yellow-600">
            <li>建议菜单层级不超过4级，避免用户迷失</li>
            <li>为深层菜单提供快速返回功能</li>
            <li>使用面包屑导航显示完整路径</li>
            <li>考虑移动端的菜单显示方式</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
