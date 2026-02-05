<script lang="ts" setup>
import type { VbenFormProps } from '#/adapter/form';
import type { VxeTableGridOptions } from '#/adapter/vxe-table';

import { Page } from '@vben/common-ui';

import { message } from 'ant-design-vue';
import dayjs from 'dayjs';

import { useVbenVxeGrid } from '#/adapter/vxe-table';
import { getExampleTableApi } from '#/api';

interface RowType {
  category: string;
  color: string;
  id: string;
  price: string;
  productName: string;
  releaseDate: string;
}

const formOptions: VbenFormProps = {
  // 默认展开
  collapsed: false,
  fieldMappingTime: [['date', ['start', 'end']]],
  schema: [
    {
      component: 'Input',
      fieldName: '预定开播',
      label: '预定开播',
    },
    {
      component: 'Input',
      fieldName: '直播标题',
      label: '直播标题',
    },
    {
      component: 'RangePicker',
      defaultValue: [dayjs().subtract(7, 'days'), dayjs()],
      fieldName: '预定开播',
      label: '预定开播',
    },
  ],
  // 控制表单是否显示折叠按钮
  showCollapseButton: true,
  // 是否在字段值改变时提交表单
  submitOnChange: true,
  // 按下回车时是否提交表单
  submitOnEnter: false,
};

const gridOptions: VxeTableGridOptions<RowType> = {
  checkboxConfig: {
    highlight: true,
    labelField: 'name',
  },
  columns: [
    { title: '序号', type: 'seq', width: 50 },
    { align: 'left', title: '直播信息', type: 'checkbox', width: 100 },
    { field: 'category', title: '直播模式' },
    { field: 'category', title: '上架状态' },
    { field: 'color', title: '分辨率' },
    { field: 'productName', title: '直播状态' },
    { field: 'price', title: '推流开始时间' },
    {
      field: 'releaseDate',
      formatter: 'formatDateTime',
      title: '推流结束时间',
    },
    { field: 'releaseDate', formatter: 'formatDateTime', title: '创建时间' },
    {
      title: '操作',
      width: 100,
      fixed: 'right',
      cellRender: {
        name: 'CellLiveAction',
        attrs: {
          onClick: ({ code, row }: { code: string; row: RowType }) => {
            const actionMap: Record<string, string> = {
              terminate: '结束直播',
              duplicate: '复制直播',
              'miniprogram-share': '小程序分享',
              'go-live': '去直播',
              'basic-settings': '基本设置',
              'viewer-settings': '观看页设置',
              'signin-settings': '签到设置',
              'viewing-records': '观看明细',
              'comment-admin': '评论管理',
              unpublish: '下架',
            };
            message.info(`${actionMap[code] ?? code}：${row.productName ?? row.id}`);
          },
        },
      },
    },
  ],
  exportConfig: {},
  height: 'auto',
  keepSource: true,
  pagerConfig: {},
  proxyConfig: {
    ajax: {
      query: async ({ page }, formValues) => {
        message.success(`Query params: ${JSON.stringify(formValues)}`);
        return await getExampleTableApi({
          page: page.currentPage,
          pageSize: page.pageSize,
          ...formValues,
        });
      },
    },
  },
  toolbarConfig: {
    custom: true,
    export: true,
    refresh: true,
    resizable: true,
    search: true,
    zoom: true,
  },
};

const [Grid] = useVbenVxeGrid({
  formOptions,
  gridOptions,
});
</script>

<template>
  <Page auto-content-height>
    <Grid />
  </Page>
</template>
