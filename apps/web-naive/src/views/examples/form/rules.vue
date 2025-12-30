<script lang="ts" setup>
import { reactive, ref } from 'vue';

import { Page } from '@vben/common-ui';

import {
  NButton,
  NCard,
  NForm,
  NFormItem,
  NInput,
  NMessageProvider,
  useMessage,
} from 'naive-ui';

const message = useMessage();
const formRef = ref<InstanceType<typeof NForm> | null>(null);

const formValue = reactive({
  username: '',
  email: '',
  password: '',
  confirmPassword: '',
  phone: '',
});

const rules = {
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    {
      min: 3,
      max: 10,
      message: '用户名长度在 3 到 10 个字符',
      trigger: 'blur',
    },
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '邮箱格式不正确', trigger: 'blur' },
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' },
    { min: 6, message: '密码长度不能少于 6 个字符', trigger: 'blur' },
  ],
  confirmPassword: [
    { required: true, message: '请确认密码', trigger: 'blur' },
    {
      validator: (rule: any, value: string) => {
        return value === formValue.password;
      },
      message: '两次输入的密码不一致',
      trigger: 'blur',
    },
  ],
  phone: [
    { required: true, message: '请输入手机号', trigger: 'blur' },
    { pattern: /^1[3-9]\d{9}$/, message: '手机号格式不正确', trigger: 'blur' },
  ],
};

async function handleSubmit() {
  if (!formRef.value) return;

  try {
    await formRef.value.validate();
    message.success('表单验证成功！');
    console.warn('表单数据:', formValue);
  } catch {
    message.error('表单验证失败，请检查输入');
  }
}

function handleReset() {
  formRef.value?.restoreValidation();
  Object.assign(formValue, {
    username: '',
    email: '',
    password: '',
    confirmPassword: '',
    phone: '',
  });
}
</script>

<template>
  <Page>
    <NMessageProvider>
      <NCard title="表单验证示例" class="mb-4">
        <NForm
          ref="formRef"
          :model="formValue"
          :rules="rules"
          label-placement="left"
          :label-width="120"
        >
          <NFormItem label="用户名" path="username">
            <NInput
              v-model:value="formValue.username"
              placeholder="请输入用户名"
            />
          </NFormItem>

          <NFormItem label="邮箱" path="email">
            <NInput v-model:value="formValue.email" placeholder="请输入邮箱" />
          </NFormItem>

          <NFormItem label="密码" path="password">
            <NInput
              v-model:value="formValue.password"
              type="password"
              placeholder="请输入密码"
            />
          </NFormItem>

          <NFormItem label="确认密码" path="confirmPassword">
            <NInput
              v-model:value="formValue.confirmPassword"
              type="password"
              placeholder="请再次输入密码"
            />
          </NFormItem>

          <NFormItem label="手机号" path="phone">
            <NInput
              v-model:value="formValue.phone"
              placeholder="请输入手机号"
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
