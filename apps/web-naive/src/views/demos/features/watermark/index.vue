<script setup lang="ts">
import { onUnmounted, ref } from 'vue';

import { Page } from '@vben/common-ui';

import {
  NButton,
  NCard,
  NColorPicker,
  NInput,
  NSlider,
  NSpace,
} from 'naive-ui';

// 水印配置
const watermarkConfig = ref({
  text: 'Vue Vben Admin',
  fontSize: 16,
  color: 'rgba(0, 0, 0, 0.1)',
  angle: -30,
  density: 100,
});

const watermarkEnabled = ref(false);
let watermarkObserver: MutationObserver | null = null;

function createWatermark() {
  removeWatermark();

  const canvas = document.createElement('canvas');
  const ctx = canvas.getContext('2d');
  if (!ctx) return;

  // 设置 canvas 尺寸
  canvas.width = 200;
  canvas.height = 150;

  // 绘制水印文字
  ctx.font = `${watermarkConfig.value.fontSize}px Arial`;
  ctx.fillStyle = watermarkConfig.value.color;
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';

  // 旋转画布
  ctx.translate(canvas.width / 2, canvas.height / 2);
  ctx.rotate((watermarkConfig.value.angle * Math.PI) / 180);

  // 绘制文字
  ctx.fillText(watermarkConfig.value.text, 0, 0);

  // 创建水印容器
  const watermarkDiv = document.createElement('div');
  watermarkDiv.id = 'watermark-container';
  watermarkDiv.style.cssText = `
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 9999;
    background-image: url(${canvas.toDataURL()});
    background-repeat: repeat;
    background-size: ${watermarkConfig.value.density}px ${watermarkConfig.value.density}px;
  `;

  document.body.append(watermarkDiv);

  // 监听 DOM 变化，防止水印被移除
  watermarkObserver = new MutationObserver((mutations) => {
    mutations.forEach((mutation) => {
      mutation.removedNodes.forEach((node) => {
        if (node === watermarkDiv) {
          createWatermark(); // 重新创建水印
        }
      });
    });
  });

  watermarkObserver.observe(document.body, {
    childList: true,
    subtree: false,
  });
}

function removeWatermark() {
  const existingWatermark = document.querySelector('#watermark-container');
  if (existingWatermark) {
    existingWatermark.remove();
  }
  if (watermarkObserver) {
    watermarkObserver.disconnect();
    watermarkObserver = null;
  }
}

function toggleWatermark() {
  if (watermarkEnabled.value) {
    createWatermark();
  } else {
    removeWatermark();
  }
}

// 监听配置变化，实时更新水印
function updateWatermark() {
  if (watermarkEnabled.value) {
    createWatermark();
  }
}

onUnmounted(() => {
  removeWatermark();
});
</script>

<template>
  <Page title="水印功能示例">
    <NCard title="水印配置" class="mb-4">
      <div class="space-y-4">
        <NSpace vertical>
          <div class="flex items-center">
            <span class="w-24">启用水印:</span>
            <NButton
              :type="watermarkEnabled ? 'primary' : 'default'"
              @click="
                watermarkEnabled = !watermarkEnabled;
                toggleWatermark();
              "
            >
              {{ watermarkEnabled ? '已启用' : '未启用' }}
            </NButton>
          </div>

          <div class="flex items-center">
            <span class="w-24">水印文字:</span>
            <NInput
              v-model:value="watermarkConfig.text"
              placeholder="输入水印文字"
              style="width: 200px"
              @blur="updateWatermark"
            />
          </div>

          <div class="flex items-center">
            <span class="w-24">字体大小:</span>
            <NSlider
              v-model:value="watermarkConfig.fontSize"
              :min="12"
              :max="36"
              style="width: 200px"
              @update:value="updateWatermark"
            />
            <span class="ml-2 w-8">{{ watermarkConfig.fontSize }}px</span>
          </div>

          <div class="flex items-center">
            <span class="w-24">颜色:</span>
            <NColorPicker
              v-model:value="watermarkConfig.color"
              @update:value="updateWatermark"
            />
          </div>

          <div class="flex items-center">
            <span class="w-24">旋转角度:</span>
            <NSlider
              v-model:value="watermarkConfig.angle"
              :min="-90"
              :max="90"
              style="width: 200px"
              @update:value="updateWatermark"
            />
            <span class="ml-2 w-8">{{ watermarkConfig.angle }}°</span>
          </div>

          <div class="flex items-center">
            <span class="w-24">密度:</span>
            <NSlider
              v-model:value="watermarkConfig.density"
              :min="50"
              :max="200"
              style="width: 200px"
              @update:value="updateWatermark"
            />
            <span class="ml-2 w-8">{{ watermarkConfig.density }}px</span>
          </div>
        </NSpace>
      </div>
    </NCard>

    <NCard title="水印预览" class="mb-4">
      <div class="space-y-4">
        <div class="rounded border border-dashed border-gray-300 p-4">
          <p class="mb-2 text-gray-600">
            水印将显示在整个页面上，包括这个预览区域
          </p>
          <div class="rounded bg-gray-50 p-4">
            <p>这是一个内容区域，水印会覆盖在所有内容之上</p>
            <p>水印具有防删除保护，即使被移除也会自动恢复</p>
          </div>
        </div>
      </div>
    </NCard>

    <div class="mt-4 rounded bg-gray-50 p-4">
      <h4 class="mb-2 font-semibold">水印功能说明:</h4>
      <ul class="list-inside list-disc space-y-1 text-gray-600">
        <li>水印会覆盖在整个页面上，防止内容被截图盗用</li>
        <li>支持自定义文字、颜色、大小、角度和密度</li>
        <li>具有防删除保护机制</li>
        <li>不影响页面正常交互操作</li>
      </ul>
    </div>
  </Page>
</template>
