<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NBreadcrumb, NBreadcrumbItem, NButton, NCard } from 'naive-ui';

// 面包屑数据
const breadcrumbData = ref([
  { label: '首页', path: '/' },
  { label: '演示页面', path: '/demos' },
  { label: '面包屑示例', path: '/demos/breadcrumb' },
]);

const lateralBreadcrumb = ref([
  { label: '系统管理', path: '/system' },
  { label: '用户管理', path: '/system/user' },
  { label: '用户详情', path: '/system/user/detail' },
]);

const levelBreadcrumb = ref([
  { label: '一级菜单', path: '/level1' },
  { label: '二级菜单', path: '/level1/level2' },
  { label: '三级菜单', path: '/level1/level2/level3' },
  { label: '当前页面', path: '/level1/level2/level3/current' },
]);

function handleBreadcrumbClick(item: any, index: number) {
  // 在实际应用中，这里可以处理路由跳转
  console.warn(`点击了面包屑项 ${item.label}，索引为 ${index}`);
}

function addBreadcrumbItem() {
  const newItem = {
    label: `新项目${breadcrumbData.value.length}`,
    path: `/new${breadcrumbData.value.length}`,
  };
  breadcrumbData.value.push(newItem);
}

function removeBreadcrumbItem() {
  if (breadcrumbData.value.length > 1) {
    breadcrumbData.value.pop();
  }
}
</script>

<template>
  <Page title="面包屑示例">
    <NCard title="基础面包屑" class="mb-4">
      <div class="space-y-4">
        <div>
          <NBreadcrumb>
            <NBreadcrumbItem
              v-for="(item, index) in breadcrumbData"
              :key="index"
              @click="handleBreadcrumbClick(item, index)"
            >
              {{ item.label }}
            </NBreadcrumbItem>
          </NBreadcrumb>
        </div>

        <NSpace>
          <NButton @click="addBreadcrumbItem">添加面包屑项</NButton>
          <NButton @click="removeBreadcrumbItem">移除面包屑项</NButton>
        </NSpace>
      </div>
    </NCard>

    <NCard title="横向面包屑" class="mb-4">
      <div class="space-y-4">
        <div class="rounded border border-gray-200 p-4">
          <NBreadcrumb>
            <NBreadcrumbItem
              v-for="(item, index) in lateralBreadcrumb"
              :key="index"
              @click="handleBreadcrumbClick(item, index)"
            >
              {{ item.label }}
            </NBreadcrumbItem>
          </NBreadcrumb>

          <div class="mt-4 rounded bg-gray-50 p-4">
            <h4 class="font-semibold">用户详情页面</h4>
            <p class="mt-2 text-gray-600">这是用户详情页面的内容区域</p>
          </div>
        </div>
      </div>
    </NCard>

    <NCard title="多级面包屑" class="mb-4">
      <div class="space-y-4">
        <div class="rounded border border-gray-200 p-4">
          <NBreadcrumb>
            <NBreadcrumbItem
              v-for="(item, index) in levelBreadcrumb"
              :key="index"
              @click="handleBreadcrumbClick(item, index)"
            >
              {{ item.label }}
            </NBreadcrumbItem>
          </NBreadcrumb>

          <div class="mt-4 rounded bg-blue-50 p-4">
            <h4 class="font-semibold text-blue-800">多级菜单示例</h4>
            <p class="mt-2 text-blue-600">这个示例展示了深层级的面包屑导航</p>
            <ul class="mt-2 list-inside list-disc text-blue-600">
              <li>支持任意层级的导航</li>
              <li>点击面包屑项可以快速跳转</li>
              <li>自动处理超长面包屑的显示</li>
            </ul>
          </div>
        </div>
      </div>
    </NCard>

    <NCard title="面包屑功能说明" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">主要特性:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>显示当前页面在网站结构中的位置</li>
            <li>提供快速导航到上级页面的功能</li>
            <li>支持自定义分隔符和样式</li>
            <li>响应式设计，适配不同屏幕尺寸</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">使用场景:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>多层级的管理系统</li>
            <li>电商网站的商品分类导航</li>
            <li>文档系统的目录导航</li>
            <li>任何需要显示当前位置的页面</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">最佳实践:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>保持面包屑层级清晰，不超过4级</li>
            <li>为每个面包屑项提供有意义的标签</li>
            <li>确保点击面包屑能够正确跳转</li>
            <li>在移动端考虑面包屑的显示方式</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
