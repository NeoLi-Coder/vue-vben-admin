<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NInput, NSpace } from 'naive-ui';

const source = ref('Hello');
const copiedText = ref('');

function copyToClipboard() {
  if (navigator.clipboard && window.isSecureContext) {
    navigator.clipboard
      .writeText(source.value)
      .then(() => {
        copiedText.value = source.value;
      })
      .catch((error) => {
        console.error('复制失败:', error);
        fallbackCopy();
      });
  } else {
    fallbackCopy();
  }
}

function fallbackCopy() {
  const textArea = document.createElement('textarea');
  textArea.value = source.value;
  textArea.style.position = 'fixed';
  textArea.style.opacity = '0';
  document.body.append(textArea);
  textArea.select();

  try {
    const successful = document.execCommand('copy');
    if (successful) {
      copiedText.value = source.value;
    }
  } catch (error) {
    console.error('复制失败:', error);
  }

  textArea.remove();
}
</script>

<template>
  <Page title="剪切板示例">
    <NCard title="基本使用" class="mb-4">
      <div class="space-y-4">
        <div>
          <p class="mb-2">
            当前复制的内容: <code>{{ copiedText || 'none' }}</code>
          </p>
        </div>

        <NSpace>
          <NInput
            v-model:value="source"
            placeholder="输入要复制的内容"
            style="width: 200px"
          />
          <NButton type="primary" @click="copyToClipboard"> 复制 </NButton>
        </NSpace>

        <div class="mt-4 rounded bg-gray-50 p-4">
          <h4 class="mb-2 font-semibold">使用说明:</h4>
          <ul class="list-inside list-disc space-y-1">
            <li>在输入框中输入要复制的内容</li>
            <li>点击复制按钮将内容复制到剪贴板</li>
            <li>支持现代浏览器的 Clipboard API 和传统浏览器的兼容方案</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
