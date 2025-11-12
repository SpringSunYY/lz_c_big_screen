<template>
  <div :class="className" :style="{ height, width }" ref="chartRef"/>
</template>

<script setup lang="ts">
import {ref, onMounted, onBeforeUnmount, watch, nextTick} from 'vue'
import * as echarts from 'echarts'

const props = defineProps({
  className: {type: String, default: 'chart'},
  width: {type: String, default: '100%'},
  height: {type: String, default: '100%'},
  chartData: {
    type: Object,
    default: () => ({
      indicators: ['小型车', '中型车', '大型车', '货车', '特种车', '贵宾车'],
      datas: [
        {name: 'SOC', values: [3600, 3900, 4300, 4700, 3800, 4200]},
        {name: '电流', values: [4300, 4700, 3600, 3900, 3800, 4200]},
        {name: '电压', values: [3200, 3000, 3400, 2000, 3900, 2000]}
      ]
    })
  },
  // 默认颜色数组，会按顺序自动分配给数据系列
  defaultColor: {
    type: Array,
    default: () => ['#FA9D47', '#0496FF', '#00FBFF', '#4BFFFC', '#816d85', '#FFB74A']
  },
  // 图例位置
  legendPosition: {
    type: Object,
    default: () => ({top: 'center', right: 10})
  },
  // 雷达图中心位置和半径
  radarCenter: {
    type: Array,
    default: () => ['50%', '50%']
  },
  radarRadius: {
    type: Array,
    default: () => ['0', '65%']
  },
  chartName: {type: String, default: '车辆雷达图'},
})

const chart = ref<echarts.EChartsType | null>(null)
const chartRef = ref<HTMLDivElement | null>(null)

// 检查数组中所有值是否都为0
const allValuesAreZero = (values: number[]): boolean => {
  return values.every(v => Number(v) === 0)
}

// 构建 series
const buildSeries = (indicators: string[], datas: any[]) => {
  // 过滤出有效的指标索引（至少有一个系列在该位置不为0）
  const validIndicatorIndexes: number[] = []
  indicators.forEach((indicator, index) => {
    const hasValidData = datas.some(series => Number(series.values[index]) !== 0)
    if (hasValidData) {
      validIndicatorIndexes.push(index)
    }
  })

  // 如果没有有效指标，返回空数组
  if (validIndicatorIndexes.length === 0) {
    return {series: [], indicators: [], legendData: [], colorArray: []}
  }

  // 基于有效指标索引，重新构建indicators和数据
  const filteredIndicators = validIndicatorIndexes.map(index => indicators[index])
  const filteredDatas = datas.map((series, idx) => ({
    name: series.name,
    values: validIndicatorIndexes.map(index => series.values[index]),
    color: props.defaultColor[idx % props.defaultColor.length] // 自动分配颜色
  }))

  // 计算最大值
  const allValues = filteredDatas.flatMap(d => d.values)
  const absoluteMax = Math.max(...allValues)

  let max: number
  if (absoluteMax < 10) {
    max = Math.ceil(absoluteMax) + 1
  } else if (absoluteMax < 100) {
    max = Math.ceil(absoluteMax / 10) * 10
  } else if (absoluteMax < 500) {
    max = Math.ceil(absoluteMax / 50) * 50
  } else {
    max = Math.ceil(absoluteMax / 100) * 100
  }

  // 确保最大值有缓冲区
  if (max <= absoluteMax) {
    max = absoluteMax + Math.max(1, Math.ceil(absoluteMax * 0.1))
  }

  // 构建指标对象
  const indicatorObjects = filteredIndicators.map(name => ({name, max}))

  // 动态生成 series 数据
  const seriesData = filteredDatas
      .filter(item => !allValuesAreZero(item.values))
      .map(item => ({
        value: item.values,
        name: item.name,
        itemStyle: {
          color: item.color,
          opacity: 0.8,
          borderWidth: 1,
          borderColor: item.color,
        },
        lineStyle: {
          color: item.color,
        },
        areaStyle: {
          color: item.color,
          opacity: 0.5,
        }
      }))

  // 动态生成图例数据和颜色数组
  const legendData = filteredDatas
      .filter(item => !allValuesAreZero(item.values))
      .map(item => item.name)
  const colorArray = filteredDatas
      .filter(item => !allValuesAreZero(item.values))
      .map(item => item.color)

  return {
    series: seriesData,
    indicators: indicatorObjects,
    legendData,
    colorArray
  }
}

// 初始化图表
const initChart = () => {
  if (!props.chartData || !props.chartData.indicators || !props.chartData.datas) return

  if (chart.value) {
    chart.value.dispose()
    chart.value = null
  }

  chart.value = echarts.init(chartRef.value!)

  const {indicators, datas} = props.chartData
  const buildResult = buildSeries(indicators, datas)

  const option = {
    title: {
      text: props.chartName,
      textStyle: {color: '#00E4FF', fontSize: 16},
      top: '5%',
      left: '2%'
    },
    color: buildResult.colorArray,
    tooltip: {
      trigger: 'item',
      backgroundColor: 'rgba(3, 9, 24, 1)',
      textStyle: {
        color: 'rgba(255, 255, 255, 1)',
      },
      formatter: (params: any) => {
        const seriesName = params.seriesName
        const value = params.value
        let text = `<strong>${seriesName}</strong><br/>`
        value.forEach((v: number, i: number) => {
          if (v !== 0 && buildResult.indicators[i]) {
            const name = buildResult.indicators[i].name
            text += `${name}: ${v}<br/>`
          }
        })
        return text
      }
    },
    legend: {
      orient: 'vertical',
      icon: 'rectangle',
      data: buildResult.legendData,
      top: props.legendPosition.top,
      right: props.legendPosition.right,
      itemWidth: 14,
      itemHeight: 14,
      itemGap: 21,
      textStyle: {
        fontSize: 14,
        color: '#fff',
      },
    },
    grid: {
      top: 53,
      left: 5,
      right: 0,
      bottom: 0,
      containLabel: true,
    },
    radar: {
      radius: props.radarRadius,
      center: props.radarCenter,
      axisName: {
        color: '#fff',
        fontSize: 14,
      },
      splitNumber: 1,
      indicator: buildResult.indicators,
      splitArea: {
        show: true,
        areaStyle: {
          color: ['rgba(255, 255, 255, 0.1)', 'rgba(255, 255, 255, 0.2)'],
        },
      },
      axisLine: {
        lineStyle: {
          color: '#ffffff',
          opacity: 0.1,
        },
      },
      splitLine: {
        lineStyle: {
          color: '#fff',
          opacity: 0.4,
          width: 3,
          shadowColor: '#0496FF',
          shadowBlur: 10,
          shadowOffsetY: 15,
        },
      },
    },
    series: [
      {
        type: 'radar',
        symbolSize: 8,
        data: buildResult.series
      },
    ],
  }

  chart.value.setOption(option, true)
}

// 自适应窗口大小
const handleResize = () => chart.value?.resize()
let resizeObserver: ResizeObserver | null = null

const observeResize = () => {
  if (!chartRef.value) return
  resizeObserver = new ResizeObserver(() => {
    chart.value?.resize()
  })
  resizeObserver.observe(chartRef.value)
}

onMounted(() => {
  nextTick(() => {
    initChart()
    window.addEventListener('resize', handleResize)
  })
  observeResize()
})

onBeforeUnmount(() => {
  chart.value?.dispose()
  window.removeEventListener('resize', handleResize)
  if (resizeObserver && chartRef.value) {
    resizeObserver.unobserve(chartRef.value)
  }
})

watch(() => props.chartData, () => initChart(), {deep: true})
</script>

<style scoped>
.chart {
  width: 100%;
  height: 100%;
}
</style>
