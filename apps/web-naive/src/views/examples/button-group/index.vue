<script setup lang="ts">
import { reactive, ref } from 'vue';

import { Page, VbenButtonGroup, VbenCheckButtonGroup } from '@vben/common-ui';

import { NButton, NCard, useMessage } from 'naive-ui';

const message = useMessage();

const radioValue = ref<string | undefined>('a');
const checkValue = ref(['a', 'b']);

const options = [
  { label: '选项1', value: 'a' },
  { label: '选项2', value: 'b', num: 999 },
  { label: '选项3', value: 'c' },
  { label: '选项4', value: 'd' },
  { label: '选项5', value: 'e' },
  { label: '选项6', value: 'f' },
];

function resetValues() {
  radioValue.value = undefined;
  checkValue.value = [];
}

function beforeChange(v: any, isChecked: boolean) {
  return new Promise<boolean>((resolve) => {
    const loadingMessage = message.loading(
      `正在设置${v}为${isChecked ? '选中' : '未选中'}...`,
      {
        duration: 0,
      },
    );
    setTimeout(() => {
      loadingMessage.destroy();
      message.success(`${v} 已设置成功`);
      resolve(true);
    }, 2000);
  });
}

interface CompProps {
  beforeChange?: ((v: any, isChecked: boolean) => Promise<boolean>) | undefined;
}

const compProps = reactive<CompProps>({
  beforeChange: undefined,
});
</script>

<template>
  <Page>
    <NCard title="按钮组示例" class="mb-4">
      <div class="space-y-4">
        <div>
          <div class="mb-2 text-sm font-medium">单选按钮组</div>
          <VbenButtonGroup v-model:value="radioValue" :options="options" />
        </div>

        <div>
          <div class="mb-2 text-sm font-medium">多选按钮组</div>
          <VbenCheckButtonGroup v-model:value="checkValue" :options="options" />
        </div>

        <div>
          <div class="mb-2 text-sm font-medium">带加载状态的按钮组</div>
          <VbenButtonGroup
            v-model:value="radioValue"
            :options="options"
            :loading="true"
            loading-icon="LoaderCircle"
          />
        </div>

        <div>
          <div class="mb-2 text-sm font-medium">自定义图标</div>
          <VbenButtonGroup
            v-model:value="radioValue"
            :options="options"
            checked-icon="SquareCheckBig"
            unchecked-icon="Square"
          />
        </div>

        <div>
          <div class="mb-2 text-sm font-medium">带前置操作的按钮组</div>
          <VbenCheckButtonGroup
            v-model:value="checkValue"
            :options="options"
            v-bind="compProps"
          />
          <div class="mt-2">
            <NButton
              size="small"
              @click="compProps.beforeChange = beforeChange"
            >
              开启前置操作
            </NButton>
            <NButton
              size="small"
              @click="compProps.beforeChange = undefined"
              class="ml-2"
            >
              关闭前置操作
            </NButton>
          </div>
        </div>

        <div>
          <NButton @click="resetValues">重置</NButton>
        </div>
      </div>
    </NCard>
  </Page>
</template>
