<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NForm, NFormItem, NInput, NModal } from 'naive-ui';

const showModal = ref(false);
const modalTitle = ref('默认标题');
const modalContent = ref('这是模态框的内容区域');

const formData = ref({
  name: '',
  email: '',
  message: '',
});

function openModal() {
  showModal.value = true;
}

function closeModal() {
  showModal.value = false;
}

function submitForm() {
  console.warn('表单数据:', formData.value);
  closeModal();
}
</script>

<template>
  <Page>
    <NCard title="模态框示例" class="mb-4">
      <div class="space-y-4">
        <div>
          <NButton type="primary" @click="openModal">打开模态框</NButton>
        </div>

        <div class="rounded bg-gray-50 p-4">
          <div class="text-sm text-gray-600">
            点击按钮打开模态框，展示模态框的基本用法和表单交互。
          </div>
        </div>
      </div>
    </NCard>

    <NModal v-model:show="showModal" :mask-closable="false">
      <NCard
        style="width: 600px"
        :title="modalTitle"
        :bordered="false"
        size="huge"
        role="dialog"
        aria-modal="true"
      >
        <template #header-extra>
          <NButton quaternary circle @click="closeModal">
            <template #icon>
              <span>×</span>
            </template>
          </NButton>
        </template>

        <div class="space-y-4">
          <div>{{ modalContent }}</div>

          <NForm :model="formData" label-placement="left" label-width="80">
            <NFormItem label="姓名">
              <NInput v-model:value="formData.name" placeholder="请输入姓名" />
            </NFormItem>
            <NFormItem label="邮箱">
              <NInput v-model:value="formData.email" placeholder="请输入邮箱" />
            </NFormItem>
            <NFormItem label="留言">
              <NInput
                v-model:value="formData.message"
                type="textarea"
                placeholder="请输入留言"
                :rows="3"
              />
            </NFormItem>
          </NForm>
        </div>

        <template #footer>
          <div class="flex justify-end space-x-2">
            <NButton @click="closeModal">取消</NButton>
            <NButton type="primary" @click="submitForm">提交</NButton>
          </div>
        </template>
      </NCard>
    </NModal>
  </Page>
</template>
