<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import {
  NButton,
  NCard,
  NDrawer,
  NDrawerContent,
  NInput,
  NSelect,
} from 'naive-ui';

const drawerVisible = ref(false);
const drawerPlacement = ref<'bottom' | 'left' | 'right' | 'top'>('right');
const drawerTitle = ref('抽屉标题');

function openDrawer() {
  drawerVisible.value = true;
}

function closeDrawer() {
  drawerVisible.value = false;
}
</script>

<template>
  <Page>
    <NCard title="抽屉组件示例" class="mb-4">
      <div class="space-y-4">
        <div>
          <div class="mb-2 text-sm font-medium">抽屉位置</div>
          <NSelect
            v-model:value="drawerPlacement"
            :options="[
              { label: '右侧', value: 'right' },
              { label: '顶部', value: 'top' },
              { label: '底部', value: 'bottom' },
              { label: '左侧', value: 'left' },
            ]"
          />
        </div>

        <div>
          <div class="mb-2 text-sm font-medium">抽屉标题</div>
          <NInput v-model:value="drawerTitle" placeholder="请输入抽屉标题" />
        </div>

        <div>
          <NButton type="primary" @click="openDrawer"> 打开抽屉 </NButton>
        </div>

        <div class="rounded bg-gray-50 p-3">
          <div class="text-sm text-gray-600">
            这是一个抽屉组件示例，展示了不同位置和配置的抽屉效果。
          </div>
        </div>
      </div>
    </NCard>

    <NDrawer
      v-model:show="drawerVisible"
      :placement="drawerPlacement"
      :width="400"
    >
      <NDrawerContent :title="drawerTitle" closable @close="closeDrawer">
        <div class="space-y-4">
          <div>
            <div class="mb-2 text-sm font-medium">抽屉内容区域</div>
            <div class="text-gray-600">
              这里是抽屉的内容区域，可以放置各种表单、列表或其他组件。
            </div>
          </div>

          <div>
            <div class="mb-2 text-sm font-medium">示例输入</div>
            <NInput placeholder="请输入内容" />
          </div>

          <div>
            <NButton type="primary" @click="closeDrawer"> 确认 </NButton>
            <NButton class="ml-2" @click="closeDrawer"> 取消 </NButton>
          </div>
        </div>
      </NDrawerContent>
    </NDrawer>
  </Page>
</template>
