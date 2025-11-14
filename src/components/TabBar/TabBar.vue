<template>
  <view class="tabbar-container">
    <view class="tabbar">
      <!-- 首页 -->
      <view class="tabbar-item" @tap="switchTab(0)">
        <view class="icon-wrap">
          <image 
            class="icon" 
            :src="current === 0 ? '/static/tabbar/home-active.png' : '/static/tabbar/home.png'" 
            mode="aspectFit"
          />
        </view>
        <text class="tabbar-text" :class="current === 0 ? 'text-active' : ''">首页</text>
      </view>

      <!-- 点单 -->
      <view class="tabbar-item" @tap="switchTab(1)">
        <view class="icon-wrap">
          <image 
            class="icon" 
            :src="current === 1 ? '/static/tabbar/order-active.png' : '/static/tabbar/order.png'" 
            mode="aspectFit"
          />
        </view>
        <text class="tabbar-text" :class="current === 1 ? 'text-active' : ''">点单</text>
      </view>

      <!-- 中间扫码按钮 -->
      <view class="tabbar-item tabbar-item-center" @tap="switchTab(2)">
        <view class="scan-button">
          <image 
            class="scan-icon" 
            src="/static/tabbar/scan.png" 
            mode="aspectFit"
          />
        </view>
      </view>

      <!-- 订单 -->
      <view class="tabbar-item" @tap="switchTab(3)">
        <view class="icon-wrap">
          <image 
            class="icon" 
            :src="current === 3 ? '/static/tabbar/orders-active.png' : '/static/tabbar/orders.png'" 
            mode="aspectFit"
          />
        </view>
        <text class="tabbar-text" :class="current === 3 ? 'text-active' : ''">订单</text>
      </view>

      <!-- 我的 -->
      <view class="tabbar-item" @tap="switchTab(4)">
        <view class="icon-wrap">
          <image 
            class="icon" 
            :src="current === 4 ? '/static/tabbar/mine-active.png' : '/static/tabbar/mine.png'" 
            mode="aspectFit"
          />
        </view>
        <text class="tabbar-text" :class="current === 4 ? 'text-active' : ''">我的</text>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const current = ref(0)

// 页面路径映射
const tabBarList = [
  '/pages/index/index',
  '/pages/order/order',
  '/pages/scan/scan',
  '/pages/orders/orders',
  '/pages/mine/mine'
]

// 切换Tab
const switchTab = (index: number) => {
  current.value = index
  uni.redirectTo({
    url: tabBarList[index]
  })
}

// 页面加载时，根据当前页面设置选中状态
onMounted(() => {
  const pages = getCurrentPages()
  const currentPage = pages[pages.length - 1]
  const route = '/' + currentPage.route
  
  const index = tabBarList.findIndex(path => path === route)
  if (index !== -1) {
    current.value = index
  }
})
</script>

<style scoped>
.tabbar-container {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 0 24rpx 20rpx;
  background: transparent;
  z-index: 999;
}

.tabbar {
  display: flex;
  align-items: center;
  justify-content: space-around;
  height: 120rpx;
  background: #FFFFFF;
  border-radius: 60rpx;
  box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.06);
  padding: 0 20rpx;
  position: relative;
}

.tabbar::before {
  content: '';
  position: absolute;
  top: -32rpx;
  left: 50%;
  transform: translateX(-50%);
  width: 130rpx;
  height: 130rpx;
  background: #FFFFFF;
  border-radius: 50%;
  z-index: -1;
  opacity: 1;
}

.tabbar-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
}

.tabbar-item-center {
  flex: 0 0 120rpx;
  margin: 0 10rpx;
  position: relative;
}

.icon-wrap {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 6rpx;
}

.icon {
  width: 44rpx;
  height: 44rpx;
}

.tabbar-text {
  font-size: 20rpx;
  color: #999999;
  transition: color 0.3s;
}

.text-active {
  color: #000000;
  font-weight: 500;
}

/* 中间扫码按钮样式 */
.scan-button {
  width: 100rpx;
  height: 100rpx;
  background: #C8C8C8;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: -80rpx;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10;
}

.scan-icon {
  width: 50rpx;
  height: 50rpx;
}
</style>

