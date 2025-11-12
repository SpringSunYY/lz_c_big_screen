<template>
  <div class="app">
    <div class="button-row">
      <el-button>Default</el-button>
      <el-button type="primary">Primary</el-button>
      <el-button type="success">Success</el-button>
      <el-button type="info">Info</el-button>
      <el-button type="warning">Warning</el-button>
      <el-button type="danger">Danger</el-button>
    </div>
    <div class="charts-demo">
      <BorderBox1>
        <BarAutoCarouselCharts/>
      </BorderBox1>
    </div>
    <div class="charts-demo">
      <WordCloudCharts/>
    </div>
    <div class="charts-demo">
      <Map/>
    </div>
  </div>
</template>
<script setup>
import {BorderBox1} from '@kjgl77/datav-vue3'
import BarAutoCarouselCharts from "@/components/BarAutoCarouselCharts.vue";
import WordCloudCharts from "@/components/WordCloudCharts.vue";
import Map from "@/components/Map/Map.vue";
</script>


<style scoped lang="scss">
.app {
  background: #1a1a1a;
  min-height: 100vh;
  width: 100%;

  .charts-demo {
    height: 35vh;

  }
}
</style>
