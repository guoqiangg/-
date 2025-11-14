<template>
  <view class="page">
    <view class="container">
      <text class="test-text">扫码测试页面</text>
    </view>
    <TabBar />
  </view>
</template>

<script setup lang="ts">
import TabBar from '@/components/TabBar/TabBar.vue'
</script>

<style scoped>
.page {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding-bottom: 140rpx;
}

.container {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: calc(100vh - 140rpx);
}

.test-text {
  font-size: 40rpx;
  color: #333;
}
</style>

