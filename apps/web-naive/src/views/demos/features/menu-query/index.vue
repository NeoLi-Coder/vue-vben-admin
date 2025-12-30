<script setup lang="ts">
import { computed, h, ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NDataTable, NInput, NTag, NTree } from 'naive-ui';

// 模拟菜单数据
const menuData = ref([
  {
    key: '1',
    label: '系统管理',
    path: '/system',
    icon: 'settings',
    children: [
      {
        key: '1-1',
        label: '用户管理',
        path: '/system/user',
        icon: 'user',
        permissions: ['admin', 'user:read'],
      },
      {
        key: '1-2',
        label: '角色管理',
        path: '/system/role',
        icon: 'team',
        permissions: ['admin', 'role:read'],
      },
      {
        key: '1-3',
        label: '菜单管理',
        path: '/system/menu',
        icon: 'menu',
        permissions: ['admin'],
      },
    ],
  },
  {
    key: '2',
    label: '业务管理',
    path: '/business',
    icon: 'appstore',
    children: [
      {
        key: '2-1',
        label: '订单管理',
        path: '/business/order',
        icon: 'shopping',
        permissions: ['admin', 'user'],
      },
      {
        key: '2-2',
        label: '商品管理',
        path: '/business/product',
        icon: 'gift',
        permissions: ['admin', 'user'],
      },
    ],
  },
  {
    key: '3',
    label: '数据分析',
    path: '/analytics',
    icon: 'bar-chart',
    permissions: ['admin', 'analyst'],
  },
]);

const searchQuery = ref('');
const expandedKeys = ref(['1', '2']);
const selectedKeys = ref<string[]>([]);

// 计算菜单项总数
const menuItemCount = computed(() => {
  let count = 0;
  for (const menu of filteredMenuData.value) {
    count += 1; // 当前菜单项
    if (menu.children) {
      count += menu.children.length; // 子菜单项
    }
  }
  return count;
});

// 扁平化菜单数据用于表格显示
const flatMenuData = computed(() => {
  const flatten = (menus: any[], level = 0, parent = '') => {
    const result: any[] = [];
    for (const menu of menus) {
      const item = {
        ...menu,
        level,
        parent,
        hasChildren: !!menu.children,
      };
      result.push(item);
      if (menu.children) {
        result.push(...flatten(menu.children, level + 1, menu.label));
      }
    }
    return result;
  };
  return flatten(menuData.value);
});

// 过滤后的菜单数据
const filteredMenuData = computed(() => {
  if (!searchQuery.value.trim()) return menuData.value;

  const filterMenus = (menus: any[]) => {
    return menus
      .map((menu) => {
        const matches = menu.label
          .toLowerCase()
          .includes(searchQuery.value.toLowerCase());
        const children = menu.children ? filterMenus(menu.children) : undefined;

        if (matches || (children && children.length > 0)) {
          return {
            ...menu,
            children,
          };
        }
        return null;
      })
      .filter(Boolean);
  };

  return filterMenus(menuData.value);
});

// 表格列定义
const columns = [
  {
    title: '菜单名称',
    key: 'label',
    render: (row: any) => {
      const indent = '  '.repeat(row.level);
      return `${indent}${row.label}`;
    },
  },
  {
    title: '路径',
    key: 'path',
  },
  {
    title: '图标',
    key: 'icon',
  },
  {
    title: '权限',
    key: 'permissions',
    render: (row: any) => {
      if (!row.permissions) return '-';
      return h(
        'div',
        { class: 'flex space-x-1' },
        row.permissions.map((perm: string) =>
          h(NTag, { size: 'small', type: 'info' }, { default: () => perm }),
        ),
      );
    },
  },
  {
    title: '层级',
    key: 'level',
  },
];

function clearSearch() {
  searchQuery.value = '';
}

function expandAll() {
  expandedKeys.value = getAllKeys(menuData.value);
}

function collapseAll() {
  expandedKeys.value = [];
}

function getAllKeys(menus: any[]): string[] {
  const keys: string[] = [];
  for (const menu of menus) {
    keys.push(menu.key);
    if (menu.children) {
      keys.push(...getAllKeys(menu.children));
    }
  }
  return keys;
}
</script>

<template>
  <Page title="菜单查询示例">
    <NCard title="菜单搜索" class="mb-4">
      <div class="space-y-4">
        <div class="flex space-x-4">
          <NInput
            v-model:value="searchQuery"
            placeholder="输入菜单名称进行搜索..."
            clearable
            style="width: 300px"
          />
          <NButton @click="clearSearch">清空</NButton>
          <NButton @click="expandAll">展开全部</NButton>
          <NButton @click="collapseAll">折叠全部</NButton>
        </div>

        <div class="text-sm text-gray-600">
          找到 {{ menuItemCount }} 个菜单项
        </div>
      </div>
    </NCard>

    <div class="grid grid-cols-1 gap-6 lg:grid-cols-2">
      <NCard title="树形菜单视图" class="mb-4">
        <div class="h-96 overflow-auto">
          <NTree
            :data="filteredMenuData"
            :expanded-keys="expandedKeys"
            :selected-keys="selectedKeys"
            :render-label="({ option }) => option.label"
            :render-switcher-icon="({ expanded }) => (expanded ? '📂' : '📁')"
            @update:expanded-keys="(keys) => (expandedKeys = keys)"
            @update:selected-keys="(keys) => (selectedKeys = keys)"
          />
        </div>
      </NCard>

      <NCard title="表格视图" class="mb-4">
        <div class="h-96 overflow-auto">
          <NDataTable
            :columns="columns"
            :data="flatMenuData"
            :pagination="false"
            bordered
            size="small"
          />
        </div>
      </NCard>
    </div>

    <NCard title="菜单操作" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">当前选中菜单:</h4>
          <div v-if="selectedKeys.length > 0" class="rounded bg-blue-50 p-3">
            <p class="text-blue-700">
              选中菜单键: {{ selectedKeys.join(', ') }}
            </p>
          </div>
          <div v-else class="rounded bg-gray-50 p-3">
            <p class="text-gray-600">未选中任何菜单</p>
          </div>
        </div>

        <div class="flex space-x-4">
          <NButton
            :disabled="selectedKeys.length === 0"
            @click="selectedKeys = []"
          >
            清除选择
          </NButton>
        </div>
      </div>
    </NCard>

    <NCard title="菜单查询功能说明" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">主要特性:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>实时搜索菜单名称</li>
            <li>树形结构和表格两种视图</li>
            <li>支持菜单展开/折叠操作</li>
            <li>显示菜单路径和权限信息</li>
            <li>响应式设计，适配不同屏幕</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">使用场景:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>系统管理中的菜单配置</li>
            <li>权限管理系统的菜单浏览</li>
            <li>大型应用的导航菜单管理</li>
            <li>多层级菜单的快速查找</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">技术实现:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>使用 NTree 组件实现树形菜单</li>
            <li>使用 NDataTable 实现表格视图</li>
            <li>递归算法处理多层级菜单数据</li>
            <li>计算属性实现实时搜索过滤</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
