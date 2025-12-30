<script lang="ts" setup>
import type {
  OnActionClickParams,
  VxeTableGridOptions,
} from '#/adapter/vxe-table';
import type { SystemMenuApi } from '#/api/system/menu';

import { Page, useVbenDrawer } from '@vben/common-ui';
import { IconifyIcon, Plus } from '@vben/icons';

import { createDiscreteApi, NButton } from 'naive-ui';

import { useVbenVxeGrid } from '#/adapter/vxe-table';
import { deleteMenu, getMenuList } from '#/api/system/menu';

import { useColumns } from './data';
import Form from './modules/form.vue';

// 简单的标题翻译映射
const titleMap: Record<string, string> = {
  'common.create': '新增',
  'common.delete': '删除',
  'common.edit': '编辑',
  'page.dashboard.workspace': '工作台',
  'system.dept.title': '部门管理',
  'system.menu.title': '菜单管理',
  'system.role.title': '角色管理',
  'system.title': '系统管理',
};

function translateTitle(key?: string) {
  if (!key) return '';
  return titleMap[key] || key;
}

// 徽标颜色映射
function getBadgeClass(variants?: string) {
  const variantsMap: Record<string, string> = {
    default: 'bg-green-500',
    destructive: 'bg-red-500',
    primary: 'bg-primary',
    success: 'bg-green-500',
    warning: 'bg-yellow-500',
  };
  return variantsMap[variants || 'default'] || 'bg-green-500';
}

const { message } = createDiscreteApi(['message']);

const [FormDrawer, formDrawerApi] = useVbenDrawer({
  connectedComponent: Form,
  destroyOnClose: true,
});

const [Grid, gridApi] = useVbenVxeGrid({
  gridOptions: {
    columns: useColumns(onActionClick),
    height: 'auto',
    keepSource: true,
    pagerConfig: {
      enabled: false,
    },
    proxyConfig: {
      ajax: {
        query: async () => {
          return await getMenuList();
        },
      },
    },
    rowConfig: {
      keyField: 'id',
    },
    toolbarConfig: {
      custom: true,
      export: false,
      refresh: true,
      zoom: true,
    },
    treeConfig: {
      parentField: 'pid',
      rowField: 'id',
      transform: false,
    },
  } as VxeTableGridOptions,
});

function onActionClick({
  code,
  row,
}: OnActionClickParams<SystemMenuApi.SystemMenu>) {
  switch (code) {
    case 'append': {
      onAppend(row);
      break;
    }
    case 'delete': {
      onDelete(row);
      break;
    }
    case 'edit': {
      onEdit(row);
      break;
    }
    default: {
      break;
    }
  }
}

function onRefresh() {
  gridApi.query();
}

function onEdit(row: SystemMenuApi.SystemMenu) {
  formDrawerApi.setData(row).open();
}

function onCreate() {
  formDrawerApi.setData({}).open();
}

function onAppend(row: SystemMenuApi.SystemMenu) {
  formDrawerApi.setData({ pid: row.id }).open();
}

function onDelete(row: SystemMenuApi.SystemMenu) {
  const hideLoading = message.loading(`正在删除 ${row.name}...`, {
    duration: 0,
  });
  deleteMenu(row.id)
    .then(() => {
      message.success(`删除 ${row.name} 成功`);
      onRefresh();
    })
    .catch(() => {
      hideLoading.destroy();
    });
}
</script>

<template>
  <Page auto-content-height>
    <FormDrawer @success="onRefresh" />
    <Grid>
      <template #toolbar-tools>
        <NButton type="primary" @click="onCreate">
          <Plus class="size-5" />
          新增菜单
        </NButton>
      </template>
      <template #title="{ row }">
        <div class="flex w-full items-center gap-1">
          <div class="size-5 flex-shrink-0">
            <IconifyIcon
              v-if="row.type === 'button'"
              icon="carbon:security"
              class="size-full"
            />
            <IconifyIcon
              v-else-if="row.meta?.icon"
              :icon="row.meta?.icon || 'carbon:circle-dash'"
              class="size-full"
            />
          </div>
          <span class="flex-auto">{{ translateTitle(row.meta?.title) }}</span>
        </div>
        <div v-if="row.meta?.badgeType" class="menu-badge">
          <!-- dot类型徽标 -->
          <span
            v-if="row.meta.badgeType === 'dot'"
            class="relative mr-1 flex size-1.5"
          >
            <span
              class="absolute inline-flex h-full w-full animate-ping rounded-full opacity-75"
              :class="getBadgeClass(row.meta.badgeVariants)"
            ></span>
            <span
              class="relative inline-flex size-1.5 rounded-full"
              :class="getBadgeClass(row.meta.badgeVariants)"
            ></span>
          </span>
          <!-- normal类型徽标 -->
          <div
            v-else
            class="flex items-center justify-center rounded-xl px-1.5 py-0.5 text-[10px] text-white"
            :class="getBadgeClass(row.meta.badgeVariants)"
          >
            {{ row.meta.badge }}
          </div>
        </div>
      </template>
    </Grid>
  </Page>
</template>

<style lang="scss" scoped>
.menu-badge {
  position: absolute;
  top: 50%;
  right: 0;
  transform: translateY(-50%);
}
</style>
