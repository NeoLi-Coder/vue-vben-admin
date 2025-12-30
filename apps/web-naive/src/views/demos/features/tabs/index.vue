<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NInput, NTabPane, NTabs } from 'naive-ui';

// 标签页数据
const tabs = ref([
  { name: 'tab1', label: '标签一', content: '这是第一个标签页的内容' },
  { name: 'tab2', label: '标签二', content: '这是第二个标签页的内容' },
  { name: 'tab3', label: '标签三', content: '这是第三个标签页的内容' },
]);

const activeTab = ref('tab1');
const newTabLabel = ref('');
const newTabContent = ref('');

function addTab() {
  if (!newTabLabel.value.trim()) return;

  const newTabName = `tab${tabs.value.length + 1}`;
  tabs.value.push({
    name: newTabName,
    label: newTabLabel.value,
    content: newTabContent.value || '新标签页的内容',
  });

  newTabLabel.value = '';
  newTabContent.value = '';
  activeTab.value = newTabName;
}

function removeTab(tabName: string) {
  if (tabs.value.length <= 1) return;

  const index = tabs.value.findIndex((tab) => tab.name === tabName);
  if (index !== -1) {
    tabs.value.splice(index, 1);
    if (activeTab.value === tabName) {
      activeTab.value = tabs.value[0]?.name || '';
    }
  }
}

function updateTabContent() {
  const activeTabData = tabs.value.find((tab) => tab.name === activeTab.value);
  if (activeTabData) {
    activeTabData.content = `更新于 ${new Date().toLocaleTimeString()}`;
  }
}
</script>

<template>
  <Page title="标签页示例">
    <NCard title="基础标签页" class="mb-4">
      <div class="space-y-4">
        <NTabs v-model:value="activeTab" type="line">
          <NTabPane
            v-for="tab in tabs"
            :key="tab.name"
            :name="tab.name"
            :tab="tab.label"
          >
            <div class="p-4">
              <h4 class="mb-2 font-semibold">{{ tab.label }}</h4>
              <p>{{ tab.content }}</p>
              <div class="mt-4">
                <NButton
                  size="small"
                  @click="removeTab(tab.name)"
                  v-if="tabs.length > 1"
                >
                  删除此标签
                </NButton>
              </div>
            </div>
          </NTabPane>
        </NTabs>

        <div class="flex space-x-2">
          <NButton @click="updateTabContent">更新当前标签内容</NButton>
        </div>
      </div>
    </NCard>

    <NCard title="添加新标签页" class="mb-4">
      <div class="space-y-4">
        <div class="grid grid-cols-1 gap-4 md:grid-cols-2">
          <div>
            <label class="mb-1 block text-sm font-medium">标签名称:</label>
            <NInput v-model:value="newTabLabel" placeholder="输入新标签名称" />
          </div>
          <div>
            <label class="mb-1 block text-sm font-medium">标签内容:</label>
            <NInput
              v-model:value="newTabContent"
              placeholder="输入标签内容（可选）"
            />
          </div>
        </div>
        <NButton type="primary" @click="addTab" :disabled="!newTabLabel.trim()">
          添加新标签页
        </NButton>
      </div>
    </NCard>

    <NCard title="标签页类型" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">线型标签页:</h4>
          <NTabs type="line">
            <NTabPane name="line1" tab="标签一">线型标签页内容</NTabPane>
            <NTabPane name="line2" tab="标签二">线型标签页内容</NTabPane>
          </NTabs>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">卡片型标签页:</h4>
          <NTabs type="card">
            <NTabPane name="card1" tab="标签一">卡片型标签页内容</NTabPane>
            <NTabPane name="card2" tab="标签二">卡片型标签页内容</NTabPane>
          </NTabs>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">分段控制器:</h4>
          <NTabs type="segment">
            <NTabPane name="seg1" tab="选项一">分段控制器内容</NTabPane>
            <NTabPane name="seg2" tab="选项二">分段控制器内容</NTabPane>
          </NTabs>
        </div>
      </div>
    </NCard>

    <div class="mt-4 rounded bg-gray-50 p-4">
      <h4 class="mb-2 font-semibold">标签页功能说明:</h4>
      <ul class="list-inside list-disc space-y-1 text-gray-600">
        <li>支持动态添加和删除标签页</li>
        <li>提供多种标签页样式（线型、卡片型、分段控制器）</li>
        <li>支持标签页内容的动态更新</li>
        <li>响应式设计，适配不同屏幕尺寸</li>
        <li>支持键盘导航和快捷键操作</li>
      </ul>
    </div>
  </Page>
</template>
