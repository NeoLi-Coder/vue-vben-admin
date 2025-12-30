<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NAlert, NButton, NCard, NCode, NInput } from 'naive-ui';

// JSON 数据示例
const jsonExamples = ref({
  bigintExample: `{
  "id": 12345678901234567890,
  "name": "大数据ID示例",
  "timestamp": 1640995200000,
  "bigNumber": 999999999999999999999n
}`,

  normalExample: `{
  "id": 123,
  "name": "普通数据示例",
  "timestamp": 1640995200,
  "number": 999999
}`,

  complexExample: `{
  "users": [
    {
      "id": 9007199254740991,
      "name": "用户1",
      "balance": 12345678901234567890n
    },
    {
      "id": 9007199254740992,
      "name": "用户2", 
      "balance": 98765432109876543210n
    }
  ],
  "total": 111111111111111111100n
}`,
});

const inputJson = ref('');
const parsedResult = ref<any>(null);
const errorMessage = ref('');

function parseJson() {
  errorMessage.value = '';
  parsedResult.value = null;

  if (!inputJson.value.trim()) {
    errorMessage.value = '请输入JSON数据';
    return;
  }

  try {
    // 使用 JSON.parse 的 reviver 函数处理 BigInt
    parsedResult.value = JSON.parse(inputJson.value, (_key, value) => {
      // 检测大数字并转换为 BigInt
      if (typeof value === 'string' && /^\d+n$/.test(value)) {
        return BigInt(value.slice(0, -1));
      }
      return value;
    });
  } catch (error) {
    const err = error as Error;
    errorMessage.value = `JSON解析错误: ${err.message}`;
  }
}

function stringifyJson() {
  if (!parsedResult.value) {
    errorMessage.value = '没有可序列化的数据';
    return;
  }

  try {
    // 使用自定义的序列化函数处理 BigInt
    inputJson.value = JSON.stringify(
      parsedResult.value,
      (_key, value) => {
        if (typeof value === 'bigint') {
          return `${value.toString()}n`;
        }
        return value;
      },
      2,
    );
    errorMessage.value = '';
  } catch (error) {
    const err = error as Error;
    errorMessage.value = `JSON序列化错误: ${err.message}`;
  }
}

function loadExample(exampleKey: keyof typeof jsonExamples.value) {
  inputJson.value = jsonExamples.value[exampleKey];
  parseJson();
}

function clearAll() {
  inputJson.value = '';
  parsedResult.value = null;
  errorMessage.value = '';
}
</script>

<template>
  <Page title="JSON BigInt 处理示例">
    <NCard title="JSON 数据处理" class="mb-4">
      <div class="space-y-4">
        <div>
          <label class="mb-2 block text-sm font-medium">输入 JSON 数据:</label>
          <NInput
            v-model:value="inputJson"
            type="textarea"
            placeholder="请输入 JSON 数据..."
            :rows="8"
            class="font-mono text-sm"
          />
        </div>

        <div class="flex space-x-2">
          <NButton type="primary" @click="parseJson">解析 JSON</NButton>
          <NButton @click="stringifyJson" :disabled="!parsedResult">
            序列化 JSON
          </NButton>
          <NButton @click="clearAll">清空</NButton>
        </div>

        <div class="flex space-x-2">
          <NButton size="small" @click="loadExample('bigintExample')">
            加载 BigInt 示例
          </NButton>
          <NButton size="small" @click="loadExample('normalExample')">
            加载普通示例
          </NButton>
          <NButton size="small" @click="loadExample('complexExample')">
            加载复杂示例
          </NButton>
        </div>

        <NAlert v-if="errorMessage" type="error" title="错误">
          {{ errorMessage }}
        </NAlert>

        <div v-if="parsedResult">
          <label class="mb-2 block text-sm font-medium">解析结果:</label>
          <NCode
            :code="
              JSON.stringify(
                parsedResult,
                (_key, value) => {
                  if (typeof value === 'bigint') {
                    return `BigInt(${value})`;
                  }
                  return value;
                },
                2,
              )
            "
            language="json"
            :rows="10"
            class="rounded bg-gray-50 p-3"
          />

          <div class="mt-2 text-sm text-gray-600">
            <p>数据类型检测:</p>
            <ul class="ml-4 list-inside list-disc">
              <li v-if="typeof parsedResult === 'object'">
                根节点类型: Object
              </li>
              <li v-for="(value, _key) in parsedResult" :key="_key">
                {{ _key }}: {{ typeof value }}
                {{ typeof value === 'bigint' ? `(${value})` : '' }}
              </li>
            </ul>
          </div>
        </div>
      </div>
    </NCard>

    <NCard title="BigInt 处理说明" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">问题背景:</h4>
          <p class="text-gray-600">
            JavaScript 的 Number 类型能够安全表示的最大整数是 2^53 - 1
            (9007199254740991)。 当处理超过这个范围的数字时，需要使用 BigInt
            类型。
          </p>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">解决方案:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>使用 JSON.parse 的 reviver 参数检测和转换大数字</li>
            <li>使用 JSON.stringify 的 replacer 参数处理 BigInt 序列化</li>
            <li>自定义序列化格式（如后缀 'n'）来标识 BigInt</li>
            <li>提供错误处理和类型检测</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">使用场景:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>金融应用中的大额金额计算</li>
            <li>分布式系统中的唯一标识符</li>
            <li>科学计算中的大数字处理</li>
            <li>区块链应用中的哈希值处理</li>
          </ul>
        </div>
      </div>
    </NCard>

    <NCard title="示例数据" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">BigInt 示例:</h4>
          <NCode :code="jsonExamples.bigintExample" language="json" :rows="6" />
        </div>

        <div>
          <h4 class="mb-2 font-semibold">复杂结构示例:</h4>
          <NCode
            :code="jsonExamples.complexExample"
            language="json"
            :rows="12"
          />
        </div>
      </div>
    </NCard>
  </Page>
</template>
