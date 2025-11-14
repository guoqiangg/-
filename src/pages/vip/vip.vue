<template>
  <view class="page">
    <scroll-view class="scroll-content" scroll-y>
      <!-- 会员卡片 -->
      <view class="vip-card">
        <view class="card-bg">
          <image class="bg-pattern" src="/static/images/vip-pattern.png" mode="aspectFill" />
        </view>
        <view class="card-content">
          <view class="card-header">
            <view class="user-info">
              <image class="avatar" src="/static/icons/avatar.png" mode="aspectFill" />
              <view class="user-detail">
                <text class="user-name">{{ userInfo.name || '美瞳爱好者' }}</text>
                <text class="user-level">{{ userInfo.isVip ? 'VIP会员' : '普通会员' }}</text>
              </view>
            </view>
            <image class="vip-badge" src="/static/icons/vip-crown.png" mode="aspectFit" />
          </view>
          
          <view class="card-number">
            <text class="label">会员卡号</text>
            <text class="number">{{ cardNumber }}</text>
          </view>
          
          <view class="expire-info">
            <text v-if="userInfo.isVip" class="expire-text">有效期至：{{ expireDate }}</text>
            <text v-else class="expire-text">开通会员享专属特权</text>
          </view>
        </view>
      </view>

      <!-- 会员等级进度 -->
      <view v-if="userInfo.isVip" class="progress-section">
        <view class="section-title">
          <text>会员成长值</text>
          <text class="current-level">当前等级：{{ currentLevel }}</text>
        </view>
        <view class="progress-bar">
          <view class="progress-fill" :style="{ width: growthProgress + '%' }"></view>
        </view>
        <view class="progress-info">
          <text class="progress-text">{{ growthValue }}/{{ nextLevelValue }}</text>
          <text class="progress-tip">再消费{{ nextLevelValue - growthValue }}元升级</text>
        </view>
      </view>

      <!-- 会员套餐 -->
      <view class="packages-section">
        <view class="section-title">会员套餐</view>
        <view class="package-list">
          <view 
            class="package-item" 
            v-for="item in packages" 
            :key="item.id"
            :class="{ recommended: item.recommended, selected: selectedPackage === item.id }"
            @tap="selectPackage(item.id)"
          >
            <view v-if="item.recommended" class="recommend-tag">推荐</view>
            <view class="package-header">
              <text class="package-duration">{{ item.duration }}</text>
              <text v-if="item.save" class="package-save">省¥{{ item.save }}</text>
            </view>
            <view class="package-price">
              <text class="price-symbol">¥</text>
              <text class="price-value">{{ item.price }}</text>
              <text v-if="item.originalPrice" class="original-price">¥{{ item.originalPrice }}</text>
            </view>
            <view class="package-perday">
              <text class="perday-text">{{ item.perDay }}</text>
            </view>
          </view>
        </view>
      </view>

      <!-- 会员权益 -->
      <view class="benefits-section">
        <view class="section-title">会员权益</view>
        <view class="benefits-grid">
          <view class="benefit-item" v-for="item in benefits" :key="item.id">
            <image class="benefit-icon" :src="item.icon" mode="aspectFit" />
            <text class="benefit-title">{{ item.title }}</text>
            <text class="benefit-desc">{{ item.desc }}</text>
          </view>
        </view>
      </view>

      <!-- 会员特权 -->
      <view class="privilege-section">
        <view class="section-title">专属特权</view>
        <view class="privilege-list">
          <view class="privilege-item" v-for="item in privileges" :key="item.id">
            <view class="privilege-left">
              <image class="privilege-icon" :src="item.icon" mode="aspectFit" />
              <view class="privilege-info">
                <text class="privilege-title">{{ item.title }}</text>
                <text class="privilege-desc">{{ item.desc }}</text>
              </view>
            </view>
            <image class="arrow-icon" src="/static/icons/arrow-right.png" mode="aspectFit" />
          </view>
        </view>
      </view>

      <!-- 开通说明 -->
      <view class="notes-section">
        <view class="section-title">开通说明</view>
        <view class="notes-list">
          <text class="note-item" v-for="(note, index) in notes" :key="index">{{ index + 1 }}. {{ note }}</text>
        </view>
      </view>
    </scroll-view>

    <!-- 底部开通按钮 -->
    <view class="bottom-bar">
      <view class="price-info">
        <text class="final-price">¥{{ finalPrice }}</text>
        <text v-if="selectedPackageData?.originalPrice" class="original-price-bottom">
          ¥{{ selectedPackageData.originalPrice }}
        </text>
      </view>
      <view class="open-btn" @tap="openVip">
        <text class="btn-text">{{ userInfo.isVip ? '立即续费' : '立即开通' }}</text>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

// 用户信息
const userInfo = ref({
  name: '美瞳爱好者',
  isVip: true
})

// 会员卡号
const cardNumber = ref('8888 6666 1234 5678')

// 到期日期
const expireDate = ref('2024-12-31')

// 当前等级
const currentLevel = ref('黄金会员')

// 成长值
const growthValue = ref(2500)
const nextLevelValue = ref(5000)

// 成长进度
const growthProgress = computed(() => {
  return (growthValue.value / nextLevelValue.value) * 100
})

// 会员权益
const benefits = ref([
  {
    id: 1,
    icon: '/static/icons/benefit-discount.png',
    title: '专属折扣',
    desc: '全场9折'
  },
  {
    id: 2,
    icon: '/static/icons/benefit-points.png',
    title: '积分翻倍',
    desc: '消费积分×2'
  },
  {
    id: 3,
    icon: '/static/icons/benefit-gift.png',
    title: '生日礼包',
    desc: '专属好礼'
  },
  {
    id: 4,
    icon: '/static/icons/benefit-free.png',
    title: '免配送费',
    desc: '全年免费'
  }
])

// 会员特权
const privileges = ref([
  {
    id: 1,
    icon: '/static/icons/privilege-coupon.png',
    title: '每月专属优惠券',
    desc: '每月赠送价值100元优惠券礼包'
  },
  {
    id: 2,
    icon: '/static/icons/privilege-service.png',
    title: '专属客服',
    desc: 'VIP客服通道，优先响应'
  },
  {
    id: 3,
    icon: '/static/icons/privilege-return.png',
    title: '无忧退换',
    desc: '7天无理由退换，免运费'
  },
  {
    id: 4,
    icon: '/static/icons/privilege-activity.png',
    title: '会员专场',
    desc: '专享会员日特惠活动'
  }
])

// 会员套餐
const packages = ref([
  {
    id: 1,
    duration: '1个月',
    price: 15,
    originalPrice: null,
    perDay: '¥0.5/天',
    save: null,
    recommended: false
  },
  {
    id: 2,
    duration: '3个月',
    price: 39,
    originalPrice: 45,
    perDay: '¥0.43/天',
    save: 6,
    recommended: false
  },
  {
    id: 3,
    duration: '12个月',
    price: 128,
    originalPrice: 180,
    perDay: '¥0.35/天',
    save: 52,
    recommended: true
  }
])

// 选中的套餐
const selectedPackage = ref(3)

// 选中的套餐数据
const selectedPackageData = computed(() => {
  return packages.value.find(p => p.id === selectedPackage.value)
})

// 最终价格
const finalPrice = computed(() => {
  return selectedPackageData.value?.price || 0
})

// 开通说明
const notes = ref([
  '会员权益自开通之日起生效，有效期内可无限次享受',
  '会员到期后，特权将自动失效，请及时续费',
  '会员不可转让，仅限本人使用',
  '活动最终解释权归平台所有'
])

// 选择套餐
const selectPackage = (id: number) => {
  selectedPackage.value = id
}

// 开通会员
const openVip = () => {
  const pkg = selectedPackageData.value
  if (!pkg) return
  
  const action = userInfo.value.isVip ? '续费' : '开通'
  
  uni.showModal({
    title: `确认${action}`,
    content: `${action}${pkg.duration}会员，支付¥${pkg.price}`,
    success: (res) => {
      if (res.confirm) {
        uni.showLoading({
          title: '正在调起支付...'
        })
        
        setTimeout(() => {
          uni.hideLoading()
          uni.showToast({
            title: `${action}成功`,
            icon: 'success'
          })
          
          // 更新会员状态
          userInfo.value.isVip = true
          
          // 计算新的到期日期
          const now = new Date()
          const months = pkg.id === 1 ? 1 : pkg.id === 2 ? 3 : 12
          now.setMonth(now.getMonth() + months)
          expireDate.value = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`
        }, 2000)
      }
    }
  })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #F5F5F5;
  padding-bottom: 180rpx;
}

.scroll-content {
  height: calc(100vh - 180rpx);
}

/* 会员卡片 */
.vip-card {
  position: relative;
  margin: 20rpx;
  border-radius: 24rpx;
  overflow: hidden;
  box-shadow: 0 8rpx 24rpx rgba(0, 0, 0, 0.15);
}

.card-bg {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, #2C2C2C 0%, #1A1A1A 100%);
}

.bg-pattern {
  width: 100%;
  height: 100%;
  opacity: 0.1;
}

.card-content {
  position: relative;
  padding: 50rpx 40rpx;
}

.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 40rpx;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 20rpx;
}

.avatar {
  width: 80rpx;
  height: 80rpx;
  border-radius: 50%;
  border: 4rpx solid #FFD700;
}

.user-detail {
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.user-name {
  font-size: 32rpx;
  font-weight: 600;
  color: #FFFFFF;
}

.user-level {
  font-size: 24rpx;
  color: #FFD700;
  background: rgba(255, 215, 0, 0.2);
  padding: 4rpx 16rpx;
  border-radius: 20rpx;
  display: inline-block;
}

.vip-badge {
  width: 60rpx;
  height: 60rpx;
}

.card-number {
  margin-bottom: 30rpx;
}

.card-number .label {
  font-size: 22rpx;
  color: rgba(255, 255, 255, 0.7);
  display: block;
  margin-bottom: 12rpx;
}

.card-number .number {
  font-size: 28rpx;
  color: #FFFFFF;
  letter-spacing: 4rpx;
  font-family: 'Courier New', monospace;
}

.expire-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.expire-text {
  font-size: 24rpx;
  color: rgba(255, 255, 255, 0.8);
}

/* 成长进度 */
.progress-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 30rpx;
}

.section-title {
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
  margin-bottom: 30rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.current-level {
  font-size: 24rpx;
  color: #FFD700;
  font-weight: 400;
}

.progress-bar {
  height: 16rpx;
  background: #F5F5F5;
  border-radius: 8rpx;
  overflow: hidden;
  margin-bottom: 16rpx;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #FFD700 0%, #FFA500 100%);
  border-radius: 8rpx;
  transition: width 0.3s ease;
}

.progress-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.progress-text {
  font-size: 24rpx;
  color: #666666;
}

.progress-tip {
  font-size: 22rpx;
  color: #999999;
}

/* 会员权益 */
.benefits-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 30rpx;
}

.benefits-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 30rpx;
}

.benefit-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12rpx;
}

.benefit-icon {
  width: 60rpx;
  height: 60rpx;
}

.benefit-title {
  font-size: 24rpx;
  color: #333333;
  font-weight: 500;
  text-align: center;
}

.benefit-desc {
  font-size: 20rpx;
  color: #999999;
  text-align: center;
}

/* 会员特权 */
.privilege-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 30rpx;
}

.privilege-list {
  display: flex;
  flex-direction: column;
  gap: 30rpx;
}

.privilege-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24rpx;
  background: #F5F5F5;
  border-radius: 16rpx;
}

.privilege-left {
  display: flex;
  align-items: center;
  gap: 20rpx;
  flex: 1;
}

.privilege-icon {
  width: 48rpx;
  height: 48rpx;
  flex-shrink: 0;
}

.privilege-info {
  display: flex;
  flex-direction: column;
  gap: 8rpx;
  flex: 1;
}

.privilege-title {
  font-size: 28rpx;
  color: #333333;
  font-weight: 500;
}

.privilege-desc {
  font-size: 22rpx;
  color: #999999;
  line-height: 1.4;
}

.arrow-icon {
  width: 20rpx;
  height: 20rpx;
  flex-shrink: 0;
}

/* 会员套餐 */
.packages-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 30rpx;
}

.package-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20rpx;
}

.package-item {
  position: relative;
  background: #F5F5F5;
  border-radius: 16rpx;
  padding: 30rpx 20rpx;
  text-align: center;
  border: 4rpx solid transparent;
}

.package-item.selected {
  background: #FFF7E6;
  border-color: #FFD700;
}

.package-item.recommended {
  background: linear-gradient(135deg, #FFF7E6 0%, #FFFBF0 100%);
}

.recommend-tag {
  position: absolute;
  top: -2rpx;
  left: 50%;
  transform: translateX(-50%);
  background: linear-gradient(135deg, #FFD700 0%, #FFA500 100%);
  color: #FFFFFF;
  font-size: 20rpx;
  padding: 6rpx 20rpx;
  border-radius: 0 0 12rpx 12rpx;
}

.package-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8rpx;
  margin-bottom: 20rpx;
}

.package-duration {
  font-size: 28rpx;
  color: #333333;
  font-weight: 600;
}

.package-save {
  font-size: 20rpx;
  color: #FF4D4F;
  background: #FFF1F0;
  padding: 4rpx 12rpx;
  border-radius: 8rpx;
}

.package-price {
  display: flex;
  align-items: baseline;
  justify-content: center;
  margin-bottom: 12rpx;
  gap: 4rpx;
}

.price-symbol {
  font-size: 24rpx;
  color: #FF4D4F;
  font-weight: 600;
}

.price-value {
  font-size: 48rpx;
  color: #FF4D4F;
  font-weight: 700;
  line-height: 1;
}

.original-price {
  font-size: 22rpx;
  color: #999999;
  text-decoration: line-through;
  margin-left: 8rpx;
}

.package-perday {
  margin-bottom: 0;
}

.perday-text {
  font-size: 22rpx;
  color: #666666;
}

/* 开通说明 */
.notes-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 30rpx;
}

.notes-list {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.note-item {
  font-size: 24rpx;
  color: #666666;
  line-height: 1.6;
}

/* 底部按钮 */
.bottom-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: #FFFFFF;
  padding: 20rpx;
  padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
  box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.08);
  display: flex;
  align-items: center;
  gap: 20rpx;
}

.price-info {
  flex: 1;
  display: flex;
  align-items: baseline;
  gap: 12rpx;
}

.final-price {
  font-size: 48rpx;
  font-weight: 700;
  color: #FF4D4F;
  line-height: 1;
}

.original-price-bottom {
  font-size: 24rpx;
  color: #999999;
  text-decoration: line-through;
}

.open-btn {
  background: linear-gradient(135deg, #FFD700 0%, #FFA500 100%);
  border-radius: 40rpx;
  height: 88rpx;
  padding: 0 60rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 8rpx 16rpx rgba(255, 215, 0, 0.3);
}

.btn-text {
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
  line-height: 1;
}
</style>


