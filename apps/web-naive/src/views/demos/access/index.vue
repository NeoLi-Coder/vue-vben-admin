<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NSpace } from 'naive-ui';

// 模拟用户角色数据
const accounts = {
  admin: {
    password: '123456',
    username: 'admin',
    roles: ['admin'],
  },
  super: {
    password: '123456',
    username: 'vben',
    roles: ['super'],
  },
  user: {
    password: '123456',
    username: 'jack',
    roles: ['user'],
  },
};

// 当前用户角色状态
const currentUser = ref({
  username: 'admin',
  roles: ['admin'],
});

function roleButtonType(role: string) {
  return currentUser.value.roles.includes(role) ? 'primary' : 'default';
}

function changeAccount(role: string) {
  if (currentUser.value.roles.includes(role)) {
    return;
  }

  const account = accounts[role];
  if (account) {
    currentUser.value = {
      username: account.username,
      roles: account.roles,
    };
  }
}
</script>

<template>
  <Page title="权限控制示例">
    <NCard title="用户角色切换" class="mb-4">
      <div class="space-y-4">
        <div>
          <p class="mb-2">当前用户: {{ currentUser.username }}</p>
          <p class="mb-4">当前角色: {{ currentUser.roles.join(', ') }}</p>
        </div>

        <NSpace>
          <NButton
            :type="roleButtonType('admin')"
            @click="changeAccount('admin')"
          >
            切换为管理员
          </NButton>
          <NButton
            :type="roleButtonType('super')"
            @click="changeAccount('super')"
          >
            切换为超级用户
          </NButton>
          <NButton
            :type="roleButtonType('user')"
            @click="changeAccount('user')"
          >
            切换为普通用户
          </NButton>
        </NSpace>

        <div class="mt-4 rounded bg-gray-50 p-4">
          <h4 class="mb-2 font-semibold">权限说明:</h4>
          <ul class="list-inside list-disc space-y-1">
            <li>管理员 (admin): 拥有所有权限</li>
            <li>超级用户 (super): 拥有大部分权限</li>
            <li>普通用户 (user): 拥有基础权限</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
