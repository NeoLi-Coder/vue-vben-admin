<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NInput } from 'naive-ui';

const jsonInput = ref(
  '{\n  "name": "示例数据",\n  "version": "1.0.0",\n  "data": {\n    "users": [\n      {\n        "id": 1,\n        "name": "张三",\n        "age": 25\n      },\n      {\n        "id": 2,\n        "name": "李四",\n        "age": 30\n      }\n    ]\n  }\n}',
);

const parsedJson = ref({});

function parseJson() {
  try {
    parsedJson.value = JSON.parse(jsonInput.value);
  } catch (error) {
    console.error('JSON 解析错误:', error);
  }
}

function resetJson() {
  jsonInput.value =
    '{\n  "name": "示例数据",\n  "version": "1.0.0",\n  "data": {\n    "users": [\n      {\n        "id": 1,\n        "name": "张三",\n        "age": 25\n      },\n      {\n        "id": 2,\n        "name": "李四",\n        "age": 30\n      }\n    ]\n  }\n}';
  parseJson();
}

parseJson();
</script>

<template>
  <Page>
    <NCard title="JSON 查看器示例" class="mb-4">
      <div class="space-y-4">
        <div>
          <div class="mb-2 text-sm font-medium">JSON 输入</div>
          <NInput
            v-model:value="jsonInput"
            type="textarea"
            :rows="10"
            placeholder="请输入 JSON 数据"
            @blur="parseJson"
          />
        </div>

        <div>
          <div class="mb-2 text-sm font-medium">解析结果</div>
          <div class="rounded border border-gray-300 bg-gray-50 p-4">
            <pre class="overflow-auto text-sm">{{
              JSON.stringify(parsedJson, null, 2)
            }}</pre>
          </div>
        </div>

        <div>
          <NButton type="primary" @click="parseJson"> 解析 JSON </NButton>
          <NButton @click="resetJson" class="ml-2"> 重置 </NButton>
        </div>

        <div class="rounded bg-gray-50 p-3">
          <div class="text-sm text-gray-600">
            这是一个 JSON 查看器示例，展示了 JSON 数据的解析和格式化显示。
          </div>
        </div>
      </div>
    </NCard>
  </Page>
</template>
