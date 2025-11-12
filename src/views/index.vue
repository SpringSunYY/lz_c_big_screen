<template>
  <div class="app-container">
    <el-row>
      <el-col :span="7">
        <BorderBox4 class="charts-top">
          <BarAutoCarouselCharts/>
        </BorderBox4>
        <div class="charts-center">
          <BorderBox1>
            <BarAutoCarouselCharts/>
          </BorderBox1>
        </div>
        <div class="charts-bottom">
          <WordCloudCharts/>
        </div>
      </el-col>
      <el-col :span="10">
        <div class="header-wrapper">
          <p class="title">数据可视化大屏</p>
          <Decoration5 class="decoration"/>
        </div>
        <div class="charts-map">
          <Map/>
        </div>
        <BorderBox2 class="charts-bottom">
          <WordCloudCharts/>
        </BorderBox2>
      </el-col>
      <el-col :span="7">
        <BorderBox4 :reverse="true" class="charts-top">
          <RadarCharts/>
        </BorderBox4>
        <div class="charts-center">
          <WordCloudCharts/>
        </div>
        <div class="charts-bottom">
          <WordCloudCharts/>
        </div>
      </el-col>
    </el-row>
  </div>
</template>
<script setup>
import {BorderBox1, BorderBox4, BorderBox7, BorderBox2, Decoration5} from '@kjgl77/datav-vue3'
import BarAutoCarouselCharts from "@/components/BarAutoCarouselCharts.vue";
import WordCloudCharts from "@/components/WordCloudCharts.vue";
import Map from "@/components/Map/Map.vue";
import RadarCharts from "@/components/RadarCharts.vue";
</script>


<style scoped lang="scss">
.app-container {
  background: #1a1a1a;
  min-height: 100vh;
  width: 100vw;

  .header-wrapper {
    margin: 20px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start; // 确保从顶部开始排列
    height: auto;

    .title {
      font-size: 30px;
      color: #ffffff;
      font-weight: bold;
      margin: 0 0 -20px 0; // 上右下左间距
    }

    .decoration {
      height: 40px; // 使用实际需要的高度
      width: 500px;
      align-self: center;
    }
  }


  .charts-top {
    height: 35vh;
  }

  .charts-center {
    height: 30vh;
  }

  .charts-map {
    height: 53vh;
  }

  .charts-bottom {
    height: 35vh;
  }
}
</style>
