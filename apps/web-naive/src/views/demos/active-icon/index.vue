<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NCard, NSpace } from 'naive-ui';

// 活动图标状态
const activeStates = ref({
  home: false,
  heart: false,
  star: false,
  bell: false,
  settings: false,
});

// 图标配置
const iconConfig = ref({
  size: 24,
  color: '#1890ff',
  activeColor: '#ff4d4f',
  animation: 'scale',
});

const animations = [
  { label: '缩放', value: 'scale' },
  { label: '旋转', value: 'rotate' },
  { label: '跳动', value: 'bounce' },
  { label: '闪烁', value: 'blink' },
];

function toggleIcon(iconName: keyof typeof activeStates.value) {
  activeStates.value[iconName] = !activeStates.value[iconName];
}

function getIconClass(iconName: keyof typeof activeStates.value) {
  const isActive = activeStates.value[iconName];
  const baseClass = 'transition-all duration-300 cursor-pointer';

  switch (iconConfig.value.animation) {
    case 'blink': {
      return `${baseClass} ${isActive ? 'animate-pulse' : ''}`;
    }
    case 'bounce': {
      return `${baseClass} ${isActive ? 'animate-bounce' : ''}`;
    }
    case 'rotate': {
      return `${baseClass} ${isActive ? 'rotate-180' : 'rotate-0'}`;
    }
    case 'scale': {
      return `${baseClass} ${isActive ? 'scale-125' : 'scale-100'}`;
    }
    default: {
      return baseClass;
    }
  }
}

function getIconColor(iconName: keyof typeof activeStates.value) {
  return activeStates.value[iconName]
    ? iconConfig.value.activeColor
    : iconConfig.value.color;
}
</script>

<template>
  <Page title="活动图标示例">
    <NCard title="图标配置" class="mb-4">
      <div class="space-y-4">
        <div class="grid grid-cols-2 gap-4">
          <div>
            <label class="mb-1 block text-sm font-medium">图标大小:</label>
            <input
              v-model="iconConfig.size"
              type="range"
              min="16"
              max="48"
              class="w-full"
            />
            <span class="text-sm text-gray-600">{{ iconConfig.size }}px</span>
          </div>

          <div>
            <label class="mb-1 block text-sm font-medium">动画效果:</label>
            <select
              v-model="iconConfig.animation"
              class="w-full rounded border p-2"
            >
              <option
                v-for="anim in animations"
                :key="anim.value"
                :value="anim.value"
              >
                {{ anim.label }}
              </option>
            </select>
          </div>

          <div>
            <label class="mb-1 block text-sm font-medium">默认颜色:</label>
            <input
              v-model="iconConfig.color"
              type="color"
              class="h-10 w-full"
            />
          </div>

          <div>
            <label class="mb-1 block text-sm font-medium">激活颜色:</label>
            <input
              v-model="iconConfig.activeColor"
              type="color"
              class="h-10 w-full"
            />
          </div>
        </div>
      </div>
    </NCard>

    <NCard title="活动图标演示" class="mb-4">
      <div class="space-y-6">
        <div>
          <h4 class="mb-4 font-semibold">点击图标切换状态:</h4>
          <NSpace>
            <div
              v-for="(isActive, iconName) in activeStates"
              :key="iconName"
              class="flex flex-col items-center rounded border p-4 transition-shadow hover:shadow-md"
              @click="toggleIcon(iconName)"
            >
              <div
                :class="getIconClass(iconName)"
                :style="{
                  width: `${iconConfig.size}px`,
                  height: `${iconConfig.size}px`,
                  color: getIconColor(iconName),
                }"
              >
                <!-- 模拟图标 -->
                <div class="h-full w-full rounded bg-current"></div>
              </div>
              <span class="mt-2 text-sm capitalize">{{ iconName }}</span>
              <span class="text-xs text-gray-500">{{
                isActive ? '已激活' : '未激活'
              }}</span>
            </div>
          </NSpace>
        </div>

        <div class="rounded bg-blue-50 p-4">
          <h4 class="mb-2 font-semibold text-blue-800">当前配置:</h4>
          <ul class="space-y-1 text-blue-600">
            <li>图标大小: {{ iconConfig.size }}px</li>
            <li>
              动画效果:
              {{
                animations.find((a) => a.value === iconConfig.animation)?.label
              }}
            </li>
            <li>
              默认颜色:
              <span :style="{ color: iconConfig.color }">{{
                iconConfig.color
              }}</span>
            </li>
            <li>
              激活颜色:
              <span :style="{ color: iconConfig.activeColor }">{{
                iconConfig.activeColor
              }}</span>
            </li>
          </ul>
        </div>
      </div>
    </NCard>

    <NCard title="使用场景" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">常见应用:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>收藏按钮的状态切换</li>
            <li>喜欢/点赞功能的视觉反馈</li>
            <li>设置项的启用/禁用状态</li>
            <li>通知图标的活动状态</li>
            <li>导航菜单的选中状态</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">动画效果说明:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li><strong>缩放</strong>: 图标在激活时放大，提供明显的视觉反馈</li>
            <li><strong>旋转</strong>: 图标在激活时旋转，适合开关类操作</li>
            <li><strong>跳动</strong>: 图标在激活时跳动，吸引用户注意力</li>
            <li><strong>闪烁</strong>: 图标在激活时闪烁，适合重要状态变化</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
