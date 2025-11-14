<template>
  <view class="page">
    <!-- 顶部轮播图 -->
    <view class="banner-swiper">
      <swiper 
        class="swiper" 
        :indicator-dots="true" 
        :autoplay="true" 
        :interval="3000" 
        :duration="500"
        indicator-color="rgba(255, 255, 255, 0.5)"
        indicator-active-color="#FFFFFF"
      >
        <swiper-item v-for="(item, index) in bannerList" :key="index">
          <image class="swiper-image" :src="item" mode="aspectFill" />
        </swiper-item>
      </swiper>
    </view>

    <!-- 主要功能区 - 白色圆角卡片 -->
    <view class="main-card">
      <!-- 自提/外卖 两个圆形图标 -->
      <view class="service-type">
        <view class="service-item" @tap="goService('to-go')">
          <view class="service-icon">
            <image class="icon-img" src="/static/home/to-go.png" mode="aspectFit" />
          </view>
          <text class="service-name">自提</text>
          <text class="service-en">To Go</text>
        </view>
        <view class="service-item" @tap="goService('delivery')">
          <view class="service-icon">
            <image class="icon-img" src="/static/home/delivery.png" mode="aspectFit" />
          </view>
          <text class="service-name">外卖</text>
          <text class="service-en">Delivery</text>
        </view>
      </view>

      <!-- 会员中心/充值/优惠券 三个小图标 -->
      <view class="mini-function">
        <view class="mini-item" @tap="goVip">
          <view class="mini-icon">
            <image class="mini-img" src="/static/home/vip-icon.png" mode="aspectFit" />
          </view>
          <text class="mini-name">会员中心</text>
        </view>
        <view class="mini-item" @tap="goRecharge">
          <view class="mini-icon">
            <image class="mini-img" src="/static/home/recharge.png" mode="aspectFit" />
          </view>
          <text class="mini-name">充值</text>
        </view>
        <view class="mini-item" @tap="goCoupon">
          <view class="mini-icon">
            <image class="mini-img" src="/static/home/coupon-icon.png" mode="aspectFit" />
          </view>
          <text class="mini-name">优惠券</text>
        </view>
      </view>

      <!-- 登录/注册区域 -->
      <view class="login-section" @tap="goLogin">
        <image class="avatar" src="/static/home/avatar-default.png" mode="aspectFill" />
        <view class="login-info">
          <text class="login-title">登录/注册</text>
          <text class="login-desc">点击登录注册，成为vip会员</text>
        </view>
      </view>
    </view>

    <!-- 门店地图 -->
    <view class="store-map">
      <text class="section-title">门店地图</text>
      <view class="map-container">
        <map 
          class="map" 
          :latitude="latitude" 
          :longitude="longitude" 
          :markers="markers"
          :show-location="true"
        />
        <text class="store-name">汇洋广场购物中心</text>
      </view>
    </view>

    <!-- 底部导航栏 -->
    <TabBar />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import TabBar from '@/components/TabBar/TabBar.vue'

// 轮播图数据
const bannerList = ref([
  '/static/home/banner1.png'
])

// 地图坐标
const latitude = ref(31.2304)
const longitude = ref(121.4737)
const markers = ref([{
  id: 1,
  latitude: 31.2304,
  longitude: 121.4737,
  width: 30,
  height: 30
}])

// 服务类型
const goService = (type: string) => {
  console.log('服务类型:', type)
  uni.navigateTo({
    url: '/pages/order/order'
  })
}

// 会员中心
const goVip = () => {
  uni.showToast({ title: '会员中心', icon: 'none' })
}

// 充值
const goRecharge = () => {
  uni.showToast({ title: '充值', icon: 'none' })
}

// 优惠券
const goCoupon = () => {
  uni.showToast({ title: '优惠券', icon: 'none' })
}

// 登录
const goLogin = () => {
  uni.showToast({ title: '登录/注册', icon: 'none' })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background-color: #F5F5F5;
  padding-bottom: 140rpx;
}

/* 轮播图 */
.banner-swiper {
  width: 100%;
  height: 520rpx;
  background: #000;
}

.swiper {
  width: 100%;
  height: 100%;
}

.swiper-image {
  width: 100%;
  height: 100%;
}

/* 主卡片 */
.main-card {
  margin: -40rpx 20rpx 20rpx;
  background: #FFFFFF;
  border-radius: 24rpx;
  padding: 30rpx 20rpx;
  box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.06);
  position: relative;
  z-index: 10;
}

/* 服务类型 */
.service-type {
  display: flex;
  justify-content: space-around;
  padding: 20rpx 0;
  border-bottom: 1rpx solid #F0F0F0;
}

.service-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.service-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 10rpx;
}

.icon-img {
  width: 120rpx;
  height: 120rpx;
}

.service-name {
  font-size: 28rpx;
  font-weight: 500;
  color: #333333;
  margin-bottom: 4rpx;
}

.service-en {
  font-size: 20rpx;
  color: #999999;
}

/* 小功能图标 */
.mini-function {
  display: flex;
  justify-content: space-around;
  padding: 30rpx 0;
  border-bottom: 1rpx solid #F0F0F0;
}

.mini-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.mini-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 10rpx;
}

.mini-img {
  width: 100rpx;
  height: 100rpx;
}

.mini-name {
  font-size: 24rpx;
  color: #666666;
}

/* 登录区域 */
.login-section {
  display: flex;
  align-items: center;
  padding: 30rpx 30px 10rpx;
}

.avatar {
  width: 100rpx;
  height: 100rpx;
  border-radius: 50%;
  background: #F0F0F0;
  margin-right: 20rpx;
}

.login-info {
  display: flex;
  flex-direction: column;
}

.login-title {
  font-size: 32rpx;
  font-weight: 500;
  color: #333333;
  margin-bottom: 6rpx;
}

.login-desc {
  font-size: 24rpx;
  color: #999999;
}

/* 门店地图 */
.store-map {
  margin: 0 20rpx 20rpx;
  background: #FFFFFF;
  border-radius: 24rpx;
  padding: 30rpx 20rpx;
  box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.06);
}

.section-title {
  font-size: 28rpx;
  font-weight: 600;
  color: #333333;
  display: block;
  margin-bottom: 20rpx;
}

.map-container {
  background: #F5F5F5;
  border-radius: 16rpx;
  overflow: hidden;
  position: relative;
}

.map {
  width: 100%;
  height: 300rpx;
}

.store-name {
  position: absolute;
  bottom: 20rpx;
  left: 20rpx;
  font-size: 28rpx;
  color: #333333;
  background: rgba(255, 255, 255, 0.9);
  padding: 10rpx 20rpx;
  border-radius: 8rpx;
}

</style>
