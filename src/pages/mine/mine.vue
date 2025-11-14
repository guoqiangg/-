<template>
  <view class="page">
    <scroll-view class="scroll-content" scroll-y>
      <!-- 顶部用户信息 + 统计数据 -->
      <view class="user-section">
        <view class="user-header">
          <view class="user-info" @tap="goToLogin">
            <text class="user-name">{{ userInfo.name || '用户_7052562' }}</text>
            <text class="user-tip">为给您提供更好的服务请授权登录</text>
          </view>
          <view class="login-btn" @tap="goToLogin">
            <text class="login-text">登录/注册</text>
          </view>
        </view>
        
        <!-- 积分/优惠券/余额 -->
        <view class="stats-bar">
          <view class="stat-item" @tap="goToPoints">
            <text class="stat-value">{{ userInfo.points || '--' }}</text>
            <text class="stat-label">积分</text>
          </view>
          <view class="stat-divider"></view>
          <view class="stat-item" @tap="goToCoupon">
            <text class="stat-value">{{ userInfo.coupons || '--' }}</text>
            <text class="stat-label">优惠券</text>
          </view>
          <view class="stat-divider"></view>
          <view class="stat-item" @tap="goToBalance">
            <text class="stat-value">{{ userInfo.balance || '--' }}</text>
            <text class="stat-label">余额</text>
          </view>
        </view>
      </view>

      <!-- 我的订单 -->
      <view class="section">
        <view class="order-menu">
          <view class="menu-item" @tap="goToOrders('')">
            <image class="menu-icon" src="/static/icons/my-order.png" mode="aspectFit" />
            <text class="menu-text">我的订单</text>
          </view>
          <view class="menu-item" @tap="goToAddress">
            <image class="menu-icon" src="/static/icons/address-manage.png" mode="aspectFit" />
            <text class="menu-text">地址管理</text>
          </view>
          <view class="menu-item" @tap="callService">
            <image class="menu-icon" src="/static/icons/contact-service.png" mode="aspectFit" />
            <text class="menu-text">联系客服</text>
          </view>
          <view class="menu-item" @tap="goToAbout">
            <image class="menu-icon" src="/static/icons/about-us.png" mode="aspectFit" />
            <text class="menu-text">关于我们</text>
          </view>
        </view>
      </view>

      <!-- 更多功能 -->
      <view class="section">
        <view class="function-grid">
          <view class="grid-item" @tap="goToRecharge">
            <image class="grid-icon" src="/static/icons/recharge.png" mode="aspectFit" />
            <text class="grid-text">充值中心</text>
          </view>
          <view class="grid-item" @tap="goToSignIn">
            <image class="grid-icon" src="/static/icons/sign-in.png" mode="aspectFit" />
            <text class="grid-text">签到中心</text>
          </view>
          <view class="grid-item" @tap="goToPointsMall">
            <image class="grid-icon" src="/static/icons/points-mall.png" mode="aspectFit" />
            <text class="grid-text">积分商城</text>
          </view>
          <view class="grid-item" @tap="goToVip">
            <image class="grid-icon" src="/static/icons/vip-card.png" mode="aspectFit" />
            <text class="grid-text">会员卡</text>
          </view>
        </view>
      </view>

      <!-- 我的余额 -->
      <view class="balance-card">
        <view class="balance-left">
          <image class="balance-icon" src="/static/icons/wallet-green.png" mode="aspectFit" />
          <view class="balance-info">
            <text class="balance-title">我的余额</text>
            <text class="balance-amount">¥ {{ userInfo.balanceAmount || '0.00' }}</text>
          </view>
        </view>
        <view class="recharge-btn" @tap="goToRecharge">
          <text class="recharge-text">立即充值</text>
        </view>
      </view>

      <!-- 附近门店 -->
      <view class="section">
        <view class="store-list">
          <view class="store-card" v-for="(store, index) in storeList" :key="index">
            <view class="store-info">
              <view class="store-name-row">
                <text class="store-name">{{ store.name }}</text>
                <view class="store-tags">
                  <text class="store-tag" v-if="store.delivery">可外送</text>
                  <text class="store-tag" v-if="store.pickup">可自取</text>
                </view>
              </view>
              <view class="store-distance">
                <text class="distance-text">距离{{ store.distance }}</text>
              </view>
              <view class="store-address-row">
                <image class="location-icon" src="/static/icons/location-gray.png" mode="aspectFit" />
                <text class="store-address">{{ store.address }}</text>
              </view>
              <view class="store-time-row">
                <image class="time-icon" src="/static/icons/time-gray.png" mode="aspectFit" />
                <text class="store-time">{{ store.hours }}</text>
              </view>
            </view>
            <view class="store-actions">
              <view class="action-btn order-btn" @tap="goToOrder">
                <text class="action-text">去下单</text>
              </view>
              <view class="action-btn icon-btn" @tap="callStore(store.phone)">
                <image class="action-icon" src="/static/icons/phone-white.png" mode="aspectFit" />
              </view>
              <view class="action-btn icon-btn" @tap="navigateToStore(store)">
                <image class="action-icon" src="/static/icons/navigate-white.png" mode="aspectFit" />
              </view>
            </view>
          </view>
        </view>
      </view>
    </scroll-view>

    <TabBar />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import TabBar from '@/components/TabBar/TabBar.vue'

// 用户信息
const userInfo = ref({
  name: '',
  points: 0,
  coupons: 0,
  balance: 0,
  balanceAmount: '0.00'
})

// 门店列表
const storeList = ref([
  {
    name: '标甘烧仙草（广场店）',
    distance: '2,114.23km',
    address: '御景城肖港基对面标甘烧仙草',
    hours: '10:00-23:00',
    delivery: true,
    pickup: true,
    phone: '10105557',
    latitude: 30.5951,
    longitude: 114.3055
  },
  {
    name: '标甘烧仙草（汉阳场店）',
    distance: '2,113.27km',
    address: '恰心花园住二中心',
    hours: '10:00-23:00',
    delivery: true,
    pickup: true,
    phone: '10105557',
    latitude: 30.5951,
    longitude: 114.3055
  }
])

// 去登录
const goToLogin = () => {
  uni.showToast({
    title: '跳转登录页面',
    icon: 'none'
  })
}

// 去积分
const goToPoints = () => {
  uni.showToast({
    title: '积分',
    icon: 'none'
  })
}

// 去优惠券
const goToCoupon = () => {
  uni.showToast({
    title: '我的优惠券',
    icon: 'none'
  })
}

// 去余额
const goToBalance = () => {
  uni.showToast({
    title: '我的余额',
    icon: 'none'
  })
}

// 去订单
const goToOrders = (status: string) => {
  uni.redirectTo({
    url: '/pages/orders/orders'
  })
}

// 去地址管理
const goToAddress = () => {
  uni.navigateTo({
    url: '/pages/address/address'
  })
}

// 联系客服
const callService = () => {
  uni.makePhoneCall({
    phoneNumber: '10105557'
  })
}

// 关于我们
const goToAbout = () => {
  uni.showToast({
    title: '关于我们',
    icon: 'none'
  })
}

// 去充值
const goToRecharge = () => {
  uni.navigateTo({
    url: '/pages/recharge/recharge'
  })
}

// 去签到
const goToSignIn = () => {
  uni.navigateTo({
    url: '/pages/sign-in/sign-in'
  })
}

// 去积分商城
const goToPointsMall = () => {
  uni.showToast({
    title: '积分商城',
    icon: 'none'
  })
}

// 去会员卡
const goToVip = () => {
  uni.navigateTo({
    url: '/pages/vip/vip'
  })
}

// 去下单
const goToOrder = () => {
  uni.redirectTo({
    url: '/pages/order/order'
  })
}

// 拨打门店电话
const callStore = (phone: string) => {
  uni.makePhoneCall({
    phoneNumber: phone
  })
}

// 导航到门店
const navigateToStore = (store: any) => {
  uni.openLocation({
    latitude: store.latitude,
    longitude: store.longitude,
    name: store.name,
    address: store.address
  })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #F5F5F5;
  padding-bottom: 140rpx;
}

.scroll-content {
  height: calc(100vh - 140rpx);
}

/* 顶部用户信息 + 统计数据（一体化） */
.user-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 16rpx;
  overflow: hidden;
}

.user-header {
  padding: 40rpx 30rpx 30rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.user-info {
  flex: 1;
}

.user-name {
  font-size: 36rpx;
  font-weight: 600;
  color: #333333;
  display: block;
  margin-bottom: 8rpx;
}

.user-tip {
  font-size: 24rpx;
  color: #999999;
}

.login-btn {
  background: #FF4D4F;
  padding: 12rpx 32rpx;
  border-radius: 40rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.login-text {
  font-size: 26rpx;
  color: #FFFFFF;
  line-height: 1;
}

/* 统计栏 */
.stats-bar {
  padding: 30rpx 0;
  display: flex;
  align-items: center;
  border-top: 2rpx solid #F5F5F5;
}

.stat-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-value {
  font-size: 40rpx;
  font-weight: 600;
  color: #333333;
  margin-bottom: 8rpx;
}

.stat-label {
  font-size: 24rpx;
  color: #666666;
}

.stat-divider {
  width: 2rpx;
  height: 60rpx;
  background: #E5E5E5;
}

/* 区块 */
.section {
  margin: 20rpx 20rpx;
}

.section-header {
  display: flex;
  align-items: center;
  margin-bottom: 20rpx;
}

.section-icon {
  width: 32rpx;
  height: 32rpx;
  margin-right: 12rpx;
}

.section-title {
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
  margin-bottom: 20rpx;
}

/* 我的订单菜单 */
.order-menu {
  background: #FFFFFF;
  border-radius: 16rpx;
  padding: 20rpx 0;
  display: flex;
}

.menu-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20rpx 0;
}

.menu-icon {
  width: 60rpx;
  height: 60rpx;
  margin-bottom: 12rpx;
}

.menu-text {
  font-size: 24rpx;
  color: #666666;
}

/* 功能网格 */
.function-grid {
  background: #FFFFFF;
  border-radius: 16rpx;
  padding: 20rpx 10rpx;
  display: flex;
  flex-wrap: wrap;
}

.grid-item {
  width: 25%;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20rpx 0;
}

.grid-icon {
  width: 60rpx;
  height: 60rpx;
  margin-bottom: 12rpx;
}

.grid-text {
  font-size: 24rpx;
  color: #666666;
}

/* 余额卡片 */
.balance-card {
  background: #FFFFFF;
  margin: 20rpx 20rpx;
  border-radius: 16rpx;
  padding: 30rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-left: 8rpx solid #52C41A;
}

.balance-left {
  display: flex;
  align-items: center;
  flex: 1;
}

.balance-icon {
  width: 48rpx;
  height: 48rpx;
  margin-right: 20rpx;
}

.balance-info {
  flex: 1;
}

.balance-title {
  font-size: 28rpx;
  color: #333333;
  display: block;
  margin-bottom: 8rpx;
}

.balance-amount {
  font-size: 36rpx;
  font-weight: 600;
  color: #333333;
}

.recharge-btn {
  background: #333333;
  padding: 16rpx 36rpx;
  border-radius: 40rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.recharge-text {
  font-size: 26rpx;
  color: #FFFFFF;
  line-height: 1;
}

/* 门店列表 */
.store-list {
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.store-card {
  background: #FFFFFF;
  border-radius: 16rpx;
  padding: 30rpx;
}

.store-info {
  margin-bottom: 24rpx;
}

.store-name-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12rpx;
}

.store-name {
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
  flex: 1;
}

.store-tags {
  display: flex;
  gap: 8rpx;
}

.store-tag {
  background: #FFF7E6;
  border: 2rpx solid #FFD591;
  color: #FA8C16;
  font-size: 20rpx;
  padding: 4rpx 12rpx;
  border-radius: 8rpx;
}

.store-distance {
  margin-bottom: 12rpx;
}

.distance-text {
  font-size: 24rpx;
  color: #999999;
}

.store-address-row,
.store-time-row {
  display: flex;
  align-items: center;
  margin-bottom: 8rpx;
}

.location-icon,
.time-icon {
  width: 24rpx;
  height: 24rpx;
  margin-right: 8rpx;
}

.store-address,
.store-time {
  font-size: 24rpx;
  color: #666666;
  flex: 1;
}

.store-actions {
  display: flex;
  gap: 16rpx;
}

.action-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 64rpx;
  border-radius: 32rpx;
}

.order-btn {
  flex: 1;
  background: #FFFFFF;
  border: 2rpx solid #E5E5E5;
}

.action-text {
  font-size: 26rpx;
  color: #333333;
  line-height: 1;
}

.icon-btn {
  width: 64rpx;
  background: #FF4D4F;
}

.action-icon {
  width: 32rpx;
  height: 32rpx;
}
</style>

