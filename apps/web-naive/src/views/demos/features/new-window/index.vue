<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NInput, NSelect, useMessage } from 'naive-ui';

const message = useMessage();

// 新窗口配置
const windowConfig = ref({
  url: 'https://example.com',
  name: 'newWindow',
  width: '800',
  height: '600',
  features:
    'menubar=no,toolbar=no,location=no,status=no,resizable=yes,scrollbars=yes',
});

const featureOptions = [
  {
    label: '基础窗口',
    value:
      'menubar=no,toolbar=no,location=no,status=no,resizable=yes,scrollbars=yes',
  },
  { label: '全屏窗口', value: 'fullscreen=yes' },
  { label: '居中窗口', value: 'width=800,height=600,left=100,top=100' },
  { label: '无边框窗口', value: 'menubar=no,toolbar=no,location=no,status=no' },
];

function openNewWindow() {
  if (!windowConfig.value.url) {
    message.warning('请输入要打开的URL');
    return;
  }

  const features = `${
    windowConfig.value.features
  },width=${Number.parseInt(windowConfig.value.width)},height=${Number.parseInt(windowConfig.value.height)}`;

  window.open(windowConfig.value.url, windowConfig.value.name, features);
}

function openPopupWindow() {
  const width = 400;
  const height = 300;
  const left = (screen.width - width) / 2;
  const top = (screen.height - height) / 2;

  const popup = window.open(
    '',
    'popupWindow',
    `width=${width},height=${height},left=${left},top=${top},menubar=no,toolbar=no`,
  );

  if (popup) {
    popup.document.write(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>弹出窗口示例</title>
        <style>
          body { font-family: Arial, sans-serif; padding: 20px; }
          .content { text-align: center; margin-top: 50px; }
        </style>
      </head>
      <body>
        <div class="content">
          <h2>这是一个弹出窗口</h2>
          <p>窗口尺寸: ${width} x ${height}</p>
          <button onclick="window.close()">关闭窗口</button>
        </div>
      </body>
      </html>
    `);
    popup.document.close();
  }
}

function openWithPostMessage() {
  const width = 600;
  const height = 400;
  const left = (screen.width - width) / 2;
  const top = (screen.height - height) / 2;

  const messageWindow = window.open(
    '',
    'messageWindow',
    `width=${width},height=${height},left=${left},top=${top}`,
  );

  if (messageWindow) {
    messageWindow.document.write(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>消息通信窗口</title>
        <style>
          body { font-family: Arial, sans-serif; padding: 20px; }
          .message { margin: 10px 0; padding: 10px; border: 1px solid #ccc; }
        </style>
      </head>
      <body>
        <h3>消息通信示例</h3>
        <div id="messages"></div>
        <input type="text" id="messageInput" placeholder="输入消息">
        <button onclick="sendMessage()">发送消息</button>

        <script>
          function sendMessage() {
            const message = document.getElementById('messageInput').value;
            if (message) {
              window.opener.postMessage({ type: 'fromChild', message: message }, '*');
              addMessage('发送: ' + message);
              document.getElementById('messageInput').value = '';
            }
          }

          function addMessage(text) {
            const div = document.createElement('div');
            div.className = 'message';
            div.textContent = text;
            document.getElementById('messages').appendChild(div);
          }

          window.addEventListener('message', function(event) {
            if (event.data.type === 'fromParent') {
              addMessage('收到: ' + event.data.message);
            }
          });
        <script>
      </body>
      </html>
    `);
    messageWindow.document.close();

    // 监听来自子窗口的消息
    window.addEventListener('message', (event) => {
      if (event.data.type === 'fromChild') {
        console.warn('收到子窗口消息:', event.data.message);
        // 可以发送回复消息
        if (event.source) {
          event.source.postMessage(
            {
              type: 'fromParent',
              message: `收到你的消息: ${event.data.message}`,
            },
            { targetOrigin: event.origin },
          );
        }
      }
    });
  }
}
</script>

<template>
  <Page title="新窗口功能示例">
    <NCard title="新窗口配置" class="mb-4">
      <div class="space-y-4">
        <div class="grid grid-cols-1 gap-4 md:grid-cols-2">
          <div>
            <label class="mb-1 block text-sm font-medium">URL地址:</label>
            <NInput
              v-model:value="windowConfig.url"
              placeholder="输入要打开的URL"
            />
          </div>
          <div>
            <label class="mb-1 block text-sm font-medium">窗口名称:</label>
            <NInput
              v-model:value="windowConfig.name"
              placeholder="输入窗口名称"
            />
          </div>
          <div>
            <label class="mb-1 block text-sm font-medium">窗口宽度:</label>
            <NInput v-model:value="windowConfig.width" />
          </div>
          <div>
            <label class="mb-1 block text-sm font-medium">窗口高度:</label>
            <NInput v-model:value="windowConfig.height" />
          </div>
          <div class="md:col-span-2">
            <label class="mb-1 block text-sm font-medium">窗口特性:</label>
            <NSelect
              v-model:value="windowConfig.features"
              :options="featureOptions"
              placeholder="选择窗口特性"
            />
          </div>
        </div>

        <NButton type="primary" @click="openNewWindow"> 打开新窗口 </NButton>
      </div>
    </NCard>

    <NCard title="弹出窗口示例" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">基础弹出窗口:</h4>
          <NButton @click="openPopupWindow"> 打开弹出窗口 </NButton>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">消息通信窗口:</h4>
          <NButton @click="openWithPostMessage"> 打开消息通信窗口 </NButton>
          <p class="mt-2 text-sm text-gray-600">
            打开窗口后，可以在控制台查看消息通信日志
          </p>
        </div>
      </div>
    </NCard>

    <NCard title="窗口特性说明" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">常用窗口特性:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li><strong>menubar</strong>: 是否显示菜单栏</li>
            <li><strong>toolbar</strong>: 是否显示工具栏</li>
            <li><strong>location</strong>: 是否显示地址栏</li>
            <li><strong>status</strong>: 是否显示状态栏</li>
            <li><strong>resizable</strong>: 是否可调整大小</li>
            <li><strong>scrollbars</strong>: 是否显示滚动条</li>
            <li><strong>width/height</strong>: 窗口尺寸</li>
            <li><strong>left/top</strong>: 窗口位置</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">使用场景:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>登录/注册弹窗</li>
            <li>图片/视频预览</li>
            <li>第三方授权窗口</li>
            <li>支付确认窗口</li>
            <li>消息通知窗口</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">安全注意事项:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>避免打开不受信任的URL</li>
            <li>使用合适的窗口特性限制用户操作</li>
            <li>处理窗口被阻止的情况</li>
            <li>确保跨窗口通信的安全性</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
