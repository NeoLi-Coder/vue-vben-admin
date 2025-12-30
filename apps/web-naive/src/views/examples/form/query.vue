<script lang="ts" setup>
import { reactive } from 'vue';

import { Page } from '@vben/common-ui';

import {
  NButton,
  NCard,
  NDatePicker,
  NForm,
  NFormItem,
  NInput,
  NMessageProvider,
  NSelect,
  useMessage,
} from 'naive-ui';

const message = useMessage();

const formValue = reactive({
  keyword: '',
  category: '',
  status: '',
  dateRange: null,
});

const categoryOptions = [
  { label: '全部', value: '' },
  { label: '技术', value: 'tech' },
  { label: '生活', value: 'life' },
  { label: '娱乐', value: 'entertainment' },
];

const statusOptions = [
  { label: '全部', value: '' },
  { label: '启用', value: 'active' },
  { label: '禁用', value: 'inactive' },
];

function handleQuery() {
  message.success('查询成功！');
  console.warn('查询条件:', formValue);
}

function handleReset() {
  Object.assign(formValue, {
    keyword: '',
    category: '',
    status: '',
    dateRange: null,
  });
}
</script>

<template>
  <Page>
    <NMessageProvider>
      <NCard title="查询表单示例" class="mb-4">
        <NForm :model="formValue" label-placement="left" :label-width="80">
          <div class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-4">
            <NFormItem label="关键词">
              <NInput
                v-model:value="formValue.keyword"
                placeholder="请输入关键词"
              />
            </NFormItem>

            <NFormItem label="分类">
              <NSelect
                v-model:value="formValue.category"
                :options="categoryOptions"
              />
            </NFormItem>

            <NFormItem label="状态">
              <NSelect
                v-model:value="formValue.status"
                :options="statusOptions"
              />
            </NFormItem>

            <NFormItem label="日期范围">
              <NDatePicker
                v-model:value="formValue.dateRange"
                type="daterange"
              />
            </NFormItem>
          </div>

          <NFormItem>
            <div class="flex space-x-2">
              <NButton type="primary" @click="handleQuery"> 查询 </NButton>
              <NButton @click="handleReset"> 重置 </NButton>
            </div>
          </NFormItem>
        </NForm>
      </NCard>
    </NMessageProvider>
  </Page>
</template>
