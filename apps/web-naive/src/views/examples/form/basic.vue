<script lang="ts" setup>
import { reactive } from 'vue';

import { Page } from '@vben/common-ui';

import {
  NButton,
  NCard,
  NCheckbox,
  NCheckboxGroup,
  NDatePicker,
  NForm,
  NFormItem,
  NInput,
  NMessageProvider,
  NRadio,
  NRadioGroup,
  useMessage,
} from 'naive-ui';

const message = useMessage();

const formValue = reactive({
  name: '',
  email: '',
  gender: '',
  hobbies: [],
  birthday: null,
  description: '',
});

const genderOptions = [
  { label: '男', value: 'male' },
  { label: '女', value: 'female' },
  { label: '其他', value: 'other' },
];

const hobbyOptions = ['阅读', '运动', '音乐', '旅行', '编程', '游戏'];

function handleSubmit() {
  if (!formValue.name || !formValue.email) {
    message.error('请填写必填字段');
    return;
  }

  message.success('表单提交成功！');
  console.warn('表单数据:', formValue);
}

function handleReset() {
  Object.assign(formValue, {
    name: '',
    email: '',
    gender: '',
    hobbies: [],
    birthday: null,
    description: '',
  });
}
</script>

<template>
  <Page>
    <NMessageProvider>
      <NCard title="基础表单示例" class="mb-4">
        <NForm :model="formValue" label-placement="left" :label-width="100">
          <NFormItem label="姓名" required>
            <NInput v-model:value="formValue.name" placeholder="请输入姓名" />
          </NFormItem>

          <NFormItem label="邮箱" required>
            <NInput v-model:value="formValue.email" placeholder="请输入邮箱" />
          </NFormItem>

          <NFormItem label="性别">
            <NRadioGroup v-model:value="formValue.gender">
              <NRadio
                v-for="option in genderOptions"
                :key="option.value"
                :value="option.value"
              >
                {{ option.label }}
              </NRadio>
            </NRadioGroup>
          </NFormItem>

          <NFormItem label="兴趣爱好">
            <NCheckboxGroup v-model:value="formValue.hobbies">
              <NCheckbox
                v-for="hobby in hobbyOptions"
                :key="hobby"
                :value="hobby"
                :label="hobby"
              />
            </NCheckboxGroup>
          </NFormItem>

          <NFormItem label="生日">
            <NDatePicker v-model:value="formValue.birthday" type="date" />
          </NFormItem>

          <NFormItem label="个人描述">
            <NInput
              v-model:value="formValue.description"
              type="textarea"
              :rows="3"
              placeholder="请输入个人描述"
            />
          </NFormItem>

          <NFormItem>
            <div class="flex space-x-2">
              <NButton type="primary" @click="handleSubmit"> 提交 </NButton>
              <NButton @click="handleReset"> 重置 </NButton>
            </div>
          </NFormItem>
        </NForm>
      </NCard>
    </NMessageProvider>
  </Page>
</template>
