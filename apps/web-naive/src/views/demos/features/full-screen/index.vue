<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard } from 'naive-ui';

const isFullscreen = ref(false);

function toggleFullscreen() {
  if (document.fullscreenElement) {
    // 退出全屏
    if (document.exitFullscreen) {
      document.exitFullscreen();
      isFullscreen.value = false;
    }
  } else {
    // 进入全屏
    document.documentElement.requestFullscreen().catch((error) => {
      console.error('全屏请求失败:', error);
    });
    isFullscreen.value = true;
  }
}

// 监听全屏变化事件
document.addEventListener('fullscreenchange', () => {
  isFullscreen.value = !!document.fullscreenElement;
});
</script>

<template>
  <Page title="全屏功能示例">
    <NCard title="全屏控制" class="mb-4">
      <div class="space-y-4">
        <div>
          <p class="mb-2">
            当前状态:
            <span
              :class="{
                'text-green-600': isFullscreen,
                'text-gray-600': !isFullscreen,
              }"
            >
              {{ isFullscreen ? '全屏模式' : '普通模式' }}
            </span>
          </p>
        </div>

        <div class="flex space-x-4">
          <NButton
            :type="isFullscreen ? 'warning' : 'primary'"
            @click="toggleFullscreen"
          >
            {{ isFullscreen ? '退出全屏' : '进入全屏' }}
          </NButton>

          <div class="rounded border border-dashed border-gray-300 p-4">
            <h4 class="mb-2 font-semibold">全屏区域预览</h4>
            <p class="text-gray-600">点击上方按钮可以切换整个页面的全屏状态</p>
            <div class="mt-2 rounded bg-blue-50 p-3">
              <p class="text-blue-700">
                这是一个在全屏模式下会占据整个屏幕的区域
              </p>
            </div>
          </div>
        </div>
      </div>
    </NCard>

    <NCard title="全屏功能说明" class="mb-4">
      <div class="space-y-2">
        <h4 class="font-semibold">浏览器支持:</h4>
        <ul class="list-inside list-disc space-y-1 text-gray-600">
          <li>Chrome 15+</li>
          <li>Firefox 10+</li>
          <li>Safari 5.1+</li>
          <li>Edge 12+</li>
        </ul>

        <h4 class="mt-4 font-semibold">使用场景:</h4>
        <ul class="list-inside list-disc space-y-1 text-gray-600">
          <li>视频播放器全屏观看</li>
          <li>图片查看器全屏展示</li>
          <li>演示文稿全屏播放</li>
          <li>游戏应用全屏体验</li>
        </ul>
      </div>
    </NCard>
  </Page>
</template>
