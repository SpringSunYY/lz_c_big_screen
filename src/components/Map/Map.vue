<template>
  <div :class="className" :style="{ height, width }" ref="chartRef"/>
</template>

<script setup>
import {ref, onMounted, onBeforeUnmount, watch, nextTick} from 'vue';
import * as echarts from 'echarts';
import chinaGeoJson from './china.json';

const props = defineProps({
  className: {
    type: String,
    default: 'china-map-chart'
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
    default: '中国省份数据地图'
  },
  // 省份数据
  chartsData: {
    type: Array,
    default: () => [
      {"name": "上海", "value": 657302.9},
      {"name": "云南", "value": 1489763.6},
      {"name": "内蒙古", "value": 862482.3},
      {"name": "北京", "value": 663328.94},
      {"name": "吉林", "value": 779295.75},
      {"name": "四川", "value": 2048079.2},
      {"name": "天津", "value": 455043.28},
      {"name": "宁夏", "value": 222223.42},
      {"name": "安徽", "value": 1592868.6},
      {"name": "山东", "value": 2630549},
      {"name": "山西", "value": 1099772.9},
      {"name": "广东", "value": 2927660.8},
      {"name": "广西", "value": 1282567.5},
      {"name": "新疆", "value": 659506.8},
      {"name": "江苏", "value": 2354819},
      {"name": "江西", "value": 1150544.6},
      {"name": "河北", "value": 1965350.9},
      {"name": "河南", "value": 2470593.5},
      {"name": "浙江", "value": 2163092.8},
      {"name": "海南", "value": 397059.06},
      {"name": "湖北", "value": 1565900.9},
      {"name": "湖南", "value": 2092109.1},
      {"name": "甘肃", "value": 763275.5},
      {"name": "福建", "value": 1380749.4},
      {"name": "西藏", "value": 116266.336},
      {"name": "贵州", "value": 1310614.2},
      {"name": "辽宁", "value": 1078151},
      {"name": "重庆", "value": 917342.5},
      {"name": "陕西", "value": 1181931},
      {"name": "青海", "value": 187443.44},
      {"name": "黑龙江", "value": 879319.1}
    ]
  },
  // 动态分段数量（可自定义）
  segmentCount: {
    type: Number,
    default: 5 // 默认分成5段
  },
  initialZoom: {
    type: Number,
    default: 1.2
  },
  zoomLimit: {
    type: Object,
    default: () => ({min: 0.8, max: 3})
  }
});

const chart = ref(null);
const chartRef = ref(null);

// 处理数据：计算总和、百分比及动态分段
const processData = (data) => {
  // 过滤有效数据
  const validData = data.filter(item => item.name && item.value !== undefined && item.value !== null)
      .map(item => ({...item, value: Number(item.value)}));

  // 提取所有值用于计算分段
  const values = validData.map(item => item.value);
  const totalValue = values.reduce((sum, val) => sum + val, 0);

  // 计算动态分段（核心逻辑）
  let pieces = [];
  if (values.length > 0) {
    const minVal = Math.min(...values);
    const maxVal = Math.max(...values);
    const segmentSize = (maxVal - minVal) / props.segmentCount; // 每段间隔

    // 生成分段配置
    for (let i = 0; i < props.segmentCount; i++) {
      const start = minVal + i * segmentSize;
      const end = minVal + (i + 1) * segmentSize;

      // 处理边界值（第一段从0开始，最后一段包含最大值以上）
      const piece = i === 0
          ? {gt: 0, lte: end, label: `${formatNumber(0)}-${formatNumber(end)}`}
          : i === props.segmentCount - 1
              ? {gt: start, lte: maxVal, label: `${formatNumber(start)}-${formatNumber(maxVal)}`}
              : {gt: start, lte: end, label: `${formatNumber(start)}-${formatNumber(end)}`};

      pieces.push(piece);
    }
  }

  // 处理每项数据的百分比
  const processedData = validData.map(item => ({
    ...item,
    percent: totalValue ? ((item.value / totalValue) * 100).toFixed(2) : '0.00'
  }));

  return {processedData, totalValue, pieces};
};

// 格式化数字显示（添加单位）
const formatNumber = (num) => {
  if (num >= 10000) return (num / 10000).toFixed(1) + '万';
  return num.toFixed(0);
};

// 初始化图表
const initChart = () => {
  const {processedData, totalValue, pieces} = processData(props.chartsData);

  if (!chartRef.value) return;

  if (chart.value) chart.value.dispose();
  chart.value = echarts.init(chartRef.value);

  echarts.registerMap('china', chinaGeoJson);

  const option = {
    animation: false,
    backgroundColor: 'transparent',
    toolbox: {
      show: true,
      feature: {
        saveAsImage: {type: "png", backgroundColor: "transparent"},
        restore: {show: true, title: "重置地图"}
      }
    },
    tooltip: {
      trigger: "item",
      backgroundColor: 'rgba(255, 255, 255, 0.8)',
      borderColor: 'transparent',
      padding: 10,
      textStyle: {color: '#333'},
      formatter: function (params) {
        if (!params.data) return '';
        const {name, value, percent} = params.data;
        return `
          <div>${name || '未知省份'}</div>
          <div>数值：${value !== undefined ? value.toLocaleString() : '0'}</div>
          <div>占比：${percent || '0.00'}%</div>
          <div>总计：${totalValue.toLocaleString()}</div>
        `;
      }
    },
    textStyle: {
      fontFamily: "'Microsoft YaHei', sans-serif"
    },
    geo: {
      map: "china",
      label: {show: false},
      zoom: props.initialZoom,
      roam: true,
      zoomLimit: props.zoomLimit,
      itemStyle: {
        borderWidth: 0.3,
        shadowColor: "transparent"
      },
      emphasis: {
        itemStyle: {
          borderWidth: 0.8,
          shadowColor: "rgba(0, 0, 0, 0.5)",
          shadowBlur: 2
        }
      }
    },
    legend: {show: false},
    // 使用动态生成的分段
    visualMap: {
      seriesIndex: 0,
      type: "piecewise",
      left: "left",
      top: "66%",
      inverse: true,
      pieces: pieces, // 动态分段
      textStyle: {color: "#333", fontSize: 12},
      itemWidth: 20,
      itemHeight: 14,
      itemGap: 5,
      showLabel: true,
      inRange: {
        color: ["#eaf4f9", "#c5e1ee", "#94c6e0", "#5da5d2", "#2b7fb7", "#00599a"]
      },
      outOfRange: {color: "#f0f0f0"},
      calculable: false
    },
    series: [
      {
        name: props.chartName,
        type: "map",
        geoIndex: 0,
        map: "china",
        zoom: props.initialZoom,
        data: processedData,
        aspectScale: 0.75,
        label: {
          show: true,
          color: "#333",
          fontSize: 10,
          position: "inside"
        },
        itemStyle: {
          borderColor: "#fff",
          borderWidth: 0.3
        },
        emphasis: {
          label: {color: "#000", fontSize: 12, fontWeight: "bold"},
          itemStyle: {
            borderColor: "#fff",
            borderWidth: 1,
            shadowColor: "rgba(0, 0, 0, 0.8)",
            shadowBlur: 5
          }
        }
      }
    ],
    title: {
      text: props.chartName,
      left: "center",
      textStyle: {fontSize: 18, fontWeight: "bold", color: "#333"},
      padding: [10, 0, 0, 0]
    }
  };

  chart.value.setOption(option);
};

const handleResize = () => {
  chart.value?.resize();
};

onMounted(() => {
  nextTick(() => {
    initChart();
    window.addEventListener('resize', handleResize);
  });
});

onBeforeUnmount(() => {
  if (chart.value) chart.value.dispose();
  window.removeEventListener('resize', handleResize);
});

// 监听数据变化，重新计算分段
watch(
    () => props.chartsData,
    () => initChart(),
    {deep: true}
);

// 监听分段数量变化
watch(
    () => [props.segmentCount, props.initialZoom, props.zoomLimit, props.chartName],
    () => initChart(),
    {deep: true}
);
</script>

<style scoped>
.china-map-chart {
  padding: 10px;
  box-sizing: border-box;
  min-height: 500px;
}
</style>
