<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NInput, NSpace } from 'naive-ui';

const downloadUrl = ref('https://example.com/sample.pdf');
const fileName = ref('sample.pdf');

function downloadFile() {
  if (!downloadUrl.value) return;

  const link = document.createElement('a');
  link.href = downloadUrl.value;
  link.download = fileName.value || 'download';
  link.target = '_blank';
  document.body.append(link);
  link.click();
  link.remove();
}

function downloadBase64File() {
  // 模拟 base64 文件下载
  const base64Data = 'data:text/plain;base64,SGVsbG8gV29ybGQh'; // Hello World!
  const link = document.createElement('a');
  link.href = base64Data;
  link.download = 'hello.txt';
  document.body.append(link);
  link.click();
  link.remove();
}

function downloadBlobFile() {
  // 模拟 blob 文件下载
  const blob = new Blob(['Hello World!'], { type: 'text/plain' });
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = 'hello-blob.txt';
  document.body.append(link);
  link.click();
  URL.revokeObjectURL(url);
  link.remove();
}
</script>

<template>
  <Page title="文件下载示例">
    <NCard title="URL 文件下载" class="mb-4">
      <div class="space-y-4">
        <NSpace vertical>
          <div>
            <label class="mb-1 block text-sm font-medium">下载链接:</label>
            <NInput
              v-model:value="downloadUrl"
              placeholder="输入文件下载链接"
              style="width: 400px"
            />
          </div>
          <div>
            <label class="mb-1 block text-sm font-medium">文件名:</label>
            <NInput
              v-model:value="fileName"
              placeholder="输入保存的文件名"
              style="width: 200px"
            />
          </div>
          <NButton type="primary" @click="downloadFile"> 下载文件 </NButton>
        </NSpace>
      </div>
    </NCard>

    <NCard title="Base64 文件下载" class="mb-4">
      <div class="space-y-4">
        <p class="text-gray-600">演示从 Base64 数据下载文件</p>
        <NButton type="info" @click="downloadBase64File">
          下载 Base64 文件
        </NButton>
      </div>
    </NCard>

    <NCard title="Blob 文件下载" class="mb-4">
      <div class="space-y-4">
        <p class="text-gray-600">演示从 Blob 数据下载文件</p>
        <NButton type="success" @click="downloadBlobFile">
          下载 Blob 文件
        </NButton>
      </div>
    </NCard>

    <div class="mt-4 rounded bg-gray-50 p-4">
      <h4 class="mb-2 font-semibold">下载方式说明:</h4>
      <ul class="list-inside list-disc space-y-1">
        <li><strong>URL 下载</strong>: 从网络链接直接下载文件</li>
        <li><strong>Base64 下载</strong>: 从 Base64 编码数据生成文件下载</li>
        <li><strong>Blob 下载</strong>: 从二进制数据生成文件下载</li>
      </ul>
    </div>
  </Page>
</template>
