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

function goToPrevious() {
  router.push('/demos/nested/menu-3-1');
}
</script>

<template>
  <Page title="嵌套菜单 - 第三级（子菜单）">
    <NCard title="第三级子菜单" class="mb-4">
      <div class="space-y-4">
        <div>
          <h3 class="mb-2 text-lg font-semibold">
            当前位置: 第三级子菜单 (3-2-1)
          </h3>
          <p class="text-gray-600">
            这是嵌套菜单的第三级子菜单页面，展示了更复杂的菜单结构。
          </p>
        </div>

        <div class="flex space-x-4">
          <NButton type="primary" @click="goBack"> 返回第二级 </NButton>
          <NButton type="info" @click="goToRoot"> 返回第一级 </NButton>
          <NButton @click="goToPrevious"> 前往同级菜单 (3-1) </NButton>
        </div>

        <div class="mt-4 rounded bg-red-50 p-4">
          <h4 class="mb-2 font-semibold text-red-800">复杂菜单结构</h4>
          <ul class="list-inside list-disc space-y-1 text-red-600">
            <li>支持多分支的菜单结构</li>
            <li>每个分支可以有独立的子菜单</li>
            <li>提供同级菜单间的快速切换</li>
            <li>支持任意层级的菜单组合</li>
          </ul>
        </div>

        <div class="mt-4 rounded bg-indigo-50 p-4">
          <h4 class="mb-2 font-semibold text-indigo-800">菜单导航路径</h4>
          <div class="text-indigo-600">
            <p>当前路径: 第一级 → 第二级 → 第三级子菜单 (3-2-1)</p>
            <p class="mt-2">可选路径:</p>
            <ul class="ml-4 mt-1 list-inside list-disc">
              <li>返回第二级菜单</li>
              <li>返回第一级菜单</li>
              <li>切换到同级菜单 (3-1)</li>
            </ul>
          </div>
        </div>

        <div class="mt-4 rounded bg-teal-50 p-4">
          <h4 class="mb-2 font-semibold text-teal-800">用户体验优化</h4>
          <ul class="list-inside list-disc space-y-1 text-teal-600">
            <li>提供清晰的导航指示</li>
            <li>支持快捷键操作</li>
            <li>记住用户的导航历史</li>
            <li>提供搜索功能快速定位菜单</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
