<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NForm, NFormItem, NInput, NModal } from 'naive-ui';

// 登录状态
const loginState = ref({
  isLoggedIn: true,
  username: 'demo_user',
  loginTime: new Date(),
  expiresIn: 30 * 60 * 1000, // 30分钟
});

const showLoginModal = ref(false);
const loginForm = ref({
  username: '',
  password: '',
});

// 模拟登录过期检测
function checkLoginStatus() {
  const currentTime = Date.now();
  const loginTime = loginState.value.loginTime.getTime();
  const elapsedTime = currentTime - loginTime;

  if (elapsedTime > loginState.value.expiresIn) {
    loginState.value.isLoggedIn = false;
    showLoginModal.value = true;
    return false;
  }

  const remainingTime = loginState.value.expiresIn - elapsedTime;
  console.warn(`登录状态正常，剩余时间: ${Math.floor(remainingTime / 1000)}秒`);
  return true;
}

// 模拟 API 调用
function simulateApiCall() {
  if (!checkLoginStatus()) {
    console.warn('API调用失败：登录已过期');
    return;
  }

  console.warn('API调用成功');
  // 模拟 API 调用成功后的操作
}

// 登录功能
function handleLogin() {
  if (!loginForm.value.username || !loginForm.value.password) {
    console.warn('请输入用户名和密码');
    return;
  }

  // 模拟登录成功
  loginState.value = {
    isLoggedIn: true,
    username: loginForm.value.username,
    loginTime: new Date(),
    expiresIn: 30 * 60 * 1000, // 重新设置30分钟
  };

  showLoginModal.value = false;
  loginForm.value = { username: '', password: '' };

  console.warn('登录成功');
}

// 手动触发登录过期
function triggerLoginExpired() {
  loginState.value.isLoggedIn = false;
  loginState.value.loginTime = new Date(Date.now() - 31 * 60 * 1000); // 设置为31分钟前
  showLoginModal.value = true;
}

// 自动检测登录状态（每10秒检测一次）
setInterval(() => {
  if (loginState.value.isLoggedIn) {
    checkLoginStatus();
  }
}, 10_000);
</script>

<template>
  <Page title="登录过期处理示例">
    <NCard title="登录状态监控" class="mb-4">
      <div class="space-y-4">
        <div>
          <h3 class="mb-2 text-lg font-semibold">当前登录状态:</h3>
          <div
            class="rounded border p-3"
            :class="[
              loginState.isLoggedIn
                ? 'border-green-200 bg-green-50 text-green-800'
                : 'border-red-200 bg-red-50 text-red-800',
            ]"
          >
            <p v-if="loginState.isLoggedIn">
              ✅ 已登录 - 用户: {{ loginState.username }}
            </p>
            <p v-else>❌ 未登录 - 请重新登录</p>
          </div>
        </div>

        <div class="flex space-x-4">
          <NButton type="primary" @click="simulateApiCall">
            模拟 API 调用
          </NButton>
          <NButton type="warning" @click="triggerLoginExpired">
            手动触发登录过期
          </NButton>
          <NButton v-if="!loginState.isLoggedIn" @click="showLoginModal = true">
            立即登录
          </NButton>
        </div>

        <div class="rounded bg-blue-50 p-4">
          <h4 class="mb-2 font-semibold text-blue-800">登录信息:</h4>
          <ul class="space-y-1 text-blue-600">
            <li>登录时间: {{ loginState.loginTime.toLocaleString() }}</li>
            <li>会话有效期: 30分钟</li>
            <li>自动检测间隔: 10秒</li>
          </ul>
        </div>
      </div>
    </NCard>

    <NCard title="登录过期处理流程" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">检测机制:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>定时检查登录状态（每10秒）</li>
            <li>基于登录时间戳和有效期计算</li>
            <li>API调用前自动验证登录状态</li>
            <li>支持手动触发测试</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">处理流程:</h4>
          <ol class="list-inside list-decimal space-y-1 text-gray-600">
            <li>检测到登录过期</li>
            <li>自动显示登录模态框</li>
            <li>阻止后续的API调用</li>
            <li>用户重新登录后恢复状态</li>
            <li>重置登录时间戳</li>
          </ol>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">用户体验优化:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>友好的登录提示界面</li>
            <li>保留用户输入的数据（可选）</li>
            <li>提供清晰的错误信息</li>
            <li>支持自动跳转到登录页</li>
          </ul>
        </div>
      </div>
    </NCard>

    <!-- 登录模态框 -->
    <NModal v-model:show="showLoginModal" :mask-closable="false">
      <NCard
        style="width: 400px"
        title="登录已过期"
        :bordered="false"
        size="huge"
        role="dialog"
        aria-modal="true"
      >
        <div class="space-y-4">
          <p class="text-gray-600">
            您的登录会话已过期，请重新登录以继续使用。
          </p>

          <NForm :model="loginForm" label-placement="left" label-width="80">
            <NFormItem label="用户名">
              <NInput
                v-model:value="loginForm.username"
                placeholder="请输入用户名"
              />
            </NFormItem>
            <NFormItem label="密码">
              <NInput
                v-model:value="loginForm.password"
                type="password"
                placeholder="请输入密码"
              />
            </NFormItem>
          </NForm>

          <div class="flex justify-end space-x-2">
            <NButton @click="showLoginModal = false">取消</NButton>
            <NButton type="primary" @click="handleLogin">登录</NButton>
          </div>
        </div>
      </NCard>
    </NModal>

    <div class="mt-4 rounded bg-gray-50 p-4">
      <h4 class="mb-2 font-semibold">安全最佳实践:</h4>
      <ul class="list-inside list-disc space-y-1 text-gray-600">
        <li>设置合理的会话过期时间</li>
        <li>使用安全的令牌存储机制</li>
        <li>实现自动刷新令牌功能</li>
        <li>提供安全的退出登录机制</li>
        <li>记录登录日志用于安全审计</li>
      </ul>
    </div>
  </Page>
</template>
