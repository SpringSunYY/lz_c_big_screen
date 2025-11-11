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
      <BarAutoCarouselCharts/>
    </div>
  </div>
</template>
<script setup>

import BarAutoCarouselCharts from "@/components/BarAutoCarouselCharts.vue";
</script>


<style scoped>

</style>
