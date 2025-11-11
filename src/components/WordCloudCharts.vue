<template>
  <div :class="className" :style="{ height, width }" ref="chartRef"/>
</template>

<script setup>
import {ref, onMounted, onBeforeUnmount, watch, nextTick} from 'vue';
import * as echarts from 'echarts';
import 'echarts-wordcloud';

const props = defineProps({
  className: {
    type: String,
    default: 'chart'
  },
  width: {
    type: String,
    default: '100%'
  },
  height: {
    type: String,
    default: '100%'
  },
  chartName: {
    type: String,
    default: '平台统计词云图' // 新增图表名称 prop
  },
  chartData: {
    type: Array,
    default: () => [
      {name: '微信', value: 3328},
      {name: '南方+', value: 1045},
      {name: '东莞时间网', value: 834},
      {name: 'i东莞', value: 804},
      {name: '新浪微博', value: 532},
      {name: '今日头条', value: 493},
      {name: '腾讯新闻', value: 479},
      {name: '东莞阳光网', value: 387},
      {name: '东莞日报', value: 289},
      {name: '一点资讯', value: 287},
      {name: '东方头条网', value: 233},
      {name: '南方都市报', value: 228},
      {name: '新粤网', value: 207},
      {name: '南方plus', value: 206},
      {name: '网易新闻', value: 201},
      {name: '东方头条', value: 180},
      {name: '趣头条', value: 178},
      {name: '羊城派', value: 151},
      {name: '东莞时报', value: 143},
      {name: '莞讯网', value: 139},
      {name: '广州日报', value: 137},
      {name: '东莞阳光台', value: 132},
      {name: '搜狐新闻', value: 129},
      {name: '今日头条.APP', value: 116},
      {name: '东莞阳光平台', value: 108},
      {name: '腾讯新闻.APP', value: 107},
      {name: '南方网', value: 103},
      {name: 'UC头条', value: 98},
      {name: '凤凰新闻', value: 93},
      {name: '报告诉', value: 77},
      {name: '网易新闻.APP', value: 74},
      {name: '中国小康网', value: 64},
      {name: '东莞万江', value: 63},
      {name: '信息时报', value: 59},
      {name: '中国文明网', value: 58},
      {name: '东莞网', value: 57},
      {name: '搜狐新闻（自媒体）', value: 54},
      {name: '南方日报', value: 54},
      {name: '搜狐焦点', value: 53},
      {name: '阳光社区', value: 52},
      {name: '南方plus.APP', value: 47},
      {name: '阳光望牛墩', value: 46},
      {name: '中国报道', value: 43},
      {name: '新浪新闻', value: 43},
      {name: '房掌柜', value: 39},
      {name: '广州日报网', value: 38},
      {name: 'ZAKER', value: 38},
      {name: '一点资讯.APP', value: 35},
      {name: '聚焦东莞', value: 35},
      {name: '广州新闻网', value: 35},
      {name: '新浪', value: 31},
      {name: '东莞服务热线12345', value: 31},
      {name: '人民网', value: 29},
      {name: '阳光热线问政平台', value: 26},
      {name: '党报头条', value: 26},
      {name: '羊城晚报地方版', value: 24},
      {name: '网易房产', value: 23},
      {name: '中国网', value: 22},
      {name: '金羊网', value: 21},
      {name: '东莞长安', value: 21},
      {name: '百家号', value: 21},
      {name: '澎湃新闻', value: 20},
      {name: '读特', value: 19},
      {name: '东方头条.APP', value: 17},
      {name: '阳光石排', value: 16},
      {name: '新浪乐居', value: 16},
      {name: '微信邦', value: 16},
      {name: '搜狐新闻.APP', value: 16},
      {name: '人民日报', value: 16},
      {name: '百度新闻', value: 16},
      {name: '南方都市报.APP', value: 15},
      {name: '荔枝网', value: 15},
      {name: '华人头条', value: 15},
      {name: '广东建设报', value: 15},
      {name: '中国', value: 14},
      {name: '阳光黄江', value: 14},
      {name: '东方网', value: 14},
      {name: '网易', value: 12},
      {name: '搜狐网', value: 12},
      {name: '和讯', value: 12},
      {name: '文化莞城', value: 11},
      {name: '聊聊网', value: 11},
      {name: '58同镇', value: 11},
      {name: '凤凰网', value: 10},
      {name: '新浪网', value: 9},
      {name: '趣头条.APP', value: 9},
      {name: '凤岗网', value: 9},
      {name: '新快网_新快报', value: 8},
      {name: '上游新闻', value: 8},
      {name: '东莞市城市综合管理局', value: 8},
      {name: '大众网', value: 8},
      {name: '中国新闻网', value: 7},
      {name: '第一推', value: 7},
      {name: '大洋网', value: 7},
      {name: '新浪网', value: 6},
      {name: '新浪看点', value: 6},
      {name: '手机和讯网', value: 6},
    ]
  },
  sizeRange: {
    type: Array,
    default: () => [12, 50] // 字体大小范围 [最小, 最大]
  },
  rotationRange: {
    type: Array,
    default: () => [0, 0] // 词语旋转角度范围
  },
  gridSize: {
    type: Number,
    default: 20 // 词语之间的间距
  }
});

const chart = ref(null); // 图表实例
const chartRef = ref(null); // DOM 引用

// 随机颜色函数，参考您提供的 JS 逻辑
const randcolor = () => {
  let r = 100 + ~~(Math.random() * 100);
  let g = 135 + ~~(Math.random() * 100);
  let b = 100 + ~~(Math.random() * 100);
  return `rgb(${r}, ${g}, ${b})`
};

// 初始化图表
const initChart = (data) => {
  if (!data || data.length === 0) {
    // 销毁旧实例并防止初始化空图表
    if (chart.value) {
      chart.value.dispose();
      chart.value = null;
    }
    return;
  }

  // 确保 DOM 元素存在，并初始化 ECharts 实例
  if (!chart.value) {
    chart.value = echarts.init(chartRef.value);
  } else {
    chart.value.clear(); // 清除旧配置
  }

  const option = {
    // 1. 标题 (参考 Vue 模板中的新增)
    title: {
      show: true,
      text: props.chartName,
      textStyle: {
        fontSize: 16,
        color: '#ffffff',
      },
      top: '5%',
      left: '5%',
    },

    // 2. 背景颜色 (参考您提供的 JS 逻辑)
    // backgroundColor: 'rgba(0,0,0,.5)',

    // 3. Tooltip (参考您提供的 JS 逻辑)
    tooltip: {
      trigger: 'item',
      padding: [10, 15],
      textStyle: {
        fontSize: 14 ,// 调整字体大小以适应常规需求
        color: 'white',
      },
      backgroundColor: 'transparent', // 使用 backgroundColor 而不是 background
      borderColor: 'transparent',     // 同时设置边框透明

      formatter: params => {
        const {name, value} = params
        return `
          ${name} <br/>
          ${value}
        `
      }
    },

    // 4. Series (词云图核心配置)
    series: [{
      type: 'wordCloud', // 核心类型

      // 样式和布局配置 (使用 props 或默认值)
      gridSize: props.gridSize,
      sizeRange: props.sizeRange,
      rotationRange: props.rotationRange,
      shape: 'circle',

      // 确保词云图在容器内居中
      center: ['50%', '50%'],
      // 词云图的宽高比，可根据实际需求调整，例如：
      // width: '90%',
      // height: '90%',

      // 文本样式
      textStyle: {
        normal: {
          color: params => {
            // 使用随机颜色函数
            return randcolor()
          }
        },
        emphasis: {
          shadowBlur: 10,
          shadowColor: '#333'
        }
      },

      // 数据
      data: data
    }]
  };

  chart.value.setOption(option);
};

// 处理窗口大小变化
const handleResize = () => {
  chart.value?.resize();
};

onMounted(() => {
  nextTick(() => {
    initChart(props.chartData);
    window.addEventListener('resize', handleResize);
  });
});

onBeforeUnmount(() => {
  if (chart.value) {
    chart.value.dispose();
    chart.value = null;
  }
  window.removeEventListener('resize', handleResize);
});

// 监听数据变化，重新渲染图表
watch(
    () => props.chartData,
    (newData) => {
      initChart(newData);
    },
    {deep: true}
);

// 监听其他配置变化 (如 sizeRange, rotationRange)，重新渲染图表
watch(
    () => [props.sizeRange, props.rotationRange, props.gridSize, props.chartName],
    () => {
      initChart(props.chartData);
    },
    {deep: true}
);
</script>

<style scoped>
.chart {
  /* 确保 padding 被包含在宽度和高度内，并防止图表内容被遮挡 */
  padding: 10px;
  box-sizing: border-box;
  min-height: 200px; /* 确保有一个最小高度 */
}
</style>
