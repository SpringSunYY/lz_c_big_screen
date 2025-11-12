<template>
  <div class="app-container">
    <el-row>
      <el-col :span="7">
        <BorderBox4 class="charts-top">
          <WordCloudCharts/>
        </BorderBox4>
        <div class="charts-center">
          <BorderBox1>
            <PieRoseCharts/>
          </BorderBox1>
        </div>
        <div class="charts-bottom">
          <BarAutoCarouselCharts/>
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
          <LineZoomCharts :chart-data="lineZoomData"/>
        </BorderBox2>
      </el-col>
      <el-col :span="7">
        <BorderBox4 :reverse="true" class="charts-top">
          <RadarCharts/>
        </BorderBox4>
        <div class="charts-center">
          <PieLineCharts/>
        </div>
        <BorderBox12 class="charts-bottom">
          <BarAxisRankingCharts/>
        </BorderBox12>
      </el-col>
    </el-row>
  </div>
</template>
<script setup>
import {BorderBox1, BorderBox4, BorderBox12, BorderBox2, Decoration5} from '@kjgl77/datav-vue3'
import BarAutoCarouselCharts from "@/components/BarAutoCarouselCharts.vue";
import WordCloudCharts from "@/components/WordCloudCharts.vue";
import Map from "@/components/Map/Map.vue";
import RadarCharts from "@/components/RadarCharts.vue";
import PieLineCharts from "@/components/PieLineCharts.vue";
import PieRoseCharts from "@/components/PieRoseCharts.vue";
import BarAxisRankingCharts from "@/components/BarAxisRankingCharts.vue";
import LineZoomCharts from "@/components/LineZoomCharts.vue";

const lineZoomData = {
  names: ['2024-10-01', '2024-10-02', '2024-10-03', '2024-10-04', '2024-10-05', '2024-10-06', '2024-10-07', '2024-10-08', '2024-10-09', '2024-10-10', '2024-10-11', '2024-10-12', '2024-10-13', '2024-10-14', '2024-10-15', '2024-10-16', '2024-10-17', '2024-10-18', '2024-10-19', '2024-10-20', '2024-10-21', '2024-10-22', '2024-10-23', '2024-10-24', '2024-10-25', '2024-10-26', '2024-10-27', '2024-10-28', '2024-10-29', '2024-10-30', '2024-10-31'],
  values: [
    {
      values: [509, 917, 2455, 2610, 2719, 3033, 3044, 3085, 2708, 2809, 2117, 2000, 1455, 1210, 719, 733, 944, 2285, 2208, 3372, 3936, 3693, 2962, 2810, 3519, 2455, 2610, 2719, 2484, 2078, 5000],
      name: '用户注册'
    }, {
      values: [1509, 817, 1455, 3610, 6719, 3033, 5044, 3085, 1708, 2509, 207, 1000, 3455, 4210, 1719, 2733, 3944, 1285, 208, 3072, 3936, 3193, 4962, 2010, 3019, 3455, 5610, 1719, 2404, 1078, 3000],
      name: '用户登录'
    },

  ]
}
</script>


<style scoped lang="scss">
.app-container {
  background-image: url("src/assets/bg.png");
  background-repeat: no-repeat;
  background-size: cover;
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
