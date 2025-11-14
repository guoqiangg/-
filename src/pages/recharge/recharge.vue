<template>
  <view class="page">
    <scroll-view class="scroll-content" scroll-y>
      <!-- 当前余额 -->
      <view class="balance-card">
        <view class="balance-header">
          <image class="wallet-icon" src="/static/icons/wallet-big.png" mode="aspectFit" />
          <text class="balance-label">当前余额（元）</text>
        </view>
        <view class="balance-amount">{{ balance }}</view>
      </view>

      <!-- 充值金额选择 -->
      <view class="recharge-section">
        <view class="section-title">充值金额</view>
        <view class="amount-grid">
          <view 
            class="amount-item" 
            v-for="item in amountList" 
            :key="item.value"
            :class="{ active: selectedAmount === item.value }"
            @tap="selectAmount(item.value)"
          >
            <text class="amount-value">¥{{ item.value }}</text>
            <text v-if="item.bonus > 0" class="amount-bonus">送{{ item.bonus }}元</text>
          </view>
        </view>
      </view>

      <!-- 自定义金额 -->
      <view class="custom-section">
        <view class="section-title">自定义金额</view>
        <view class="custom-input-wrapper">
          <text class="currency-symbol">¥</text>
          <input 
            class="custom-input" 
            v-model="customAmount" 
            type="digit"
            placeholder="请输入充值金额"
            @input="onCustomInput"
          />
        </view>
        <view class="tips">
          <text class="tip-item">• 最低充值金额：¥10</text>
          <text class="tip-item">• 最高充值金额：¥10000</text>
        </view>
      </view>

      <!-- 充值优惠 -->
      <view class="promotion-section">
        <view class="section-title">
          <image class="gift-icon" src="/static/icons/gift.png" mode="aspectFit" />
          <text>充值优惠</text>
        </view>
        <view class="promotion-list">
          <view class="promotion-item" v-for="(item, index) in promotionList" :key="index">
            <view class="promotion-left">
              <image class="check-icon" src="/static/icons/check-circle.png" mode="aspectFit" />
              <text class="promotion-text">{{ item }}</text>
            </view>
          </view>
        </view>
      </view>

      <!-- 充值记录 -->
      <view class="record-section">
        <view class="section-header">
          <text class="section-title">充值记录</text>
          <view class="view-more" @tap="goToRecords">
            <text class="more-text">查看全部</text>
            <image class="arrow-icon" src="/static/icons/arrow-right.png" mode="aspectFit" />
          </view>
        </view>
        
        <view v-if="recordList.length > 0" class="record-list">
          <view class="record-item" v-for="item in recordList" :key="item.id">
            <view class="record-left">
              <text class="record-title">{{ item.title }}</text>
              <text class="record-time">{{ item.time }}</text>
            </view>
            <view class="record-right">
              <text class="record-amount" :class="{ success: item.status === 'success' }">
                {{ item.status === 'success' ? '+' : '' }}¥{{ item.amount }}
              </text>
              <text class="record-status" :class="item.status">{{ item.statusText }}</text>
            </view>
          </view>
        </view>
        
        <view v-else class="empty-record">
          <image class="empty-icon" src="/static/icons/record-empty.png" mode="aspectFit" />
          <text class="empty-text">暂无充值记录</text>
        </view>
      </view>
    </scroll-view>

    <!-- 底部充值按钮 -->
    <view class="bottom-bar">
      <view class="total-info">
        <text class="total-label">充值金额</text>
        <text class="total-amount">¥{{ finalAmount }}</text>
      </view>
      <view class="recharge-btn" @tap="confirmRecharge">
        <text class="recharge-text">立即充值</text>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

// 当前余额
const balance = ref('188.50')

// 预设充值金额
const amountList = ref([
  { value: 50, bonus: 0 },
  { value: 100, bonus: 5 },
  { value: 200, bonus: 15 },
  { value: 300, bonus: 30 },
  { value: 500, bonus: 60 },
  { value: 1000, bonus: 150 }
])

// 选中的金额
const selectedAmount = ref(0)

// 自定义金额
const customAmount = ref('')

// 充值优惠
const promotionList = ref([
  '充值100元赠送5元，充值越多送越多',
  '充值金额永久有效，不设使用期限',
  '支持微信支付、支付宝等多种支付方式'
])

// 充值记录
const recordList = ref([
  {
    id: '1',
    title: '余额充值',
    time: '2024-01-15 14:30',
    amount: '100.00',
    status: 'success',
    statusText: '成功'
  },
  {
    id: '2',
    title: '余额充值',
    time: '2024-01-10 09:20',
    amount: '50.00',
    status: 'success',
    statusText: '成功'
  },
  {
    id: '3',
    title: '余额充值',
    time: '2024-01-05 16:45',
    amount: '200.00',
    status: 'failed',
    statusText: '失败'
  }
])

// 最终充值金额（包含赠送）
const finalAmount = computed(() => {
  if (customAmount.value) {
    return customAmount.value
  }
  if (selectedAmount.value > 0) {
    const item = amountList.value.find(i => i.value === selectedAmount.value)
    return item ? selectedAmount.value : 0
  }
  return 0
})

// 选择金额
const selectAmount = (value: number) => {
  if (selectedAmount.value === value) {
    selectedAmount.value = 0
  } else {
    selectedAmount.value = value
    customAmount.value = ''
  }
}

// 自定义金额输入
const onCustomInput = () => {
  if (customAmount.value) {
    selectedAmount.value = 0
  }
}

// 查看全部记录
const goToRecords = () => {
  uni.showToast({
    title: '查看充值记录',
    icon: 'none'
  })
}

// 确认充值
const confirmRecharge = () => {
  const amount = Number(finalAmount.value)
  
  if (!amount || amount <= 0) {
    uni.showToast({
      title: '请选择或输入充值金额',
      icon: 'none'
    })
    return
  }
  
  if (amount < 10) {
    uni.showToast({
      title: '最低充值金额为10元',
      icon: 'none'
    })
    return
  }
  
  if (amount > 10000) {
    uni.showToast({
      title: '最高充值金额为10000元',
      icon: 'none'
    })
    return
  }
  
  // 获取赠送金额
  let bonusAmount = 0
  if (selectedAmount.value > 0) {
    const item = amountList.value.find(i => i.value === selectedAmount.value)
    bonusAmount = item?.bonus || 0
  }
  
  const message = bonusAmount > 0 
    ? `充值¥${amount}，赠送¥${bonusAmount}，共到账¥${amount + bonusAmount}` 
    : `充值¥${amount}`
  
  uni.showModal({
    title: '确认充值',
    content: message,
    success: (res) => {
      if (res.confirm) {
        // 调起支付
        uni.showToast({
          title: '正在调起支付...',
          icon: 'loading',
          duration: 2000
        })
        
        // 模拟支付成功
        setTimeout(() => {
          uni.showToast({
            title: '充值成功',
            icon: 'success'
          })
          
          // 重置选择
          selectedAmount.value = 0
          customAmount.value = ''
          
          // 更新余额
          balance.value = (Number(balance.value) + amount + bonusAmount).toFixed(2)
          
          // 添加充值记录
          recordList.value.unshift({
            id: Date.now().toString(),
            title: '余额充值',
            time: new Date().toLocaleString('zh-CN', { 
              year: 'numeric',
              month: '2-digit', 
              day: '2-digit',
              hour: '2-digit',
              minute: '2-digit'
            }).replace(/\//g, '-'),
            amount: amount.toFixed(2),
            status: 'success',
            statusText: '成功'
          })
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

/* 余额卡片 */
.balance-card {
  background: linear-gradient(135deg, #FF6B6B 0%, #FF4D4F 100%);
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 60rpx 40rpx;
  text-align: center;
}

.balance-header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12rpx;
  margin-bottom: 24rpx;
}

.wallet-icon {
  width: 48rpx;
  height: 48rpx;
}

.balance-label {
  font-size: 28rpx;
  color: rgba(255, 255, 255, 0.9);
}

.balance-amount {
  font-size: 80rpx;
  font-weight: 700;
  color: #FFFFFF;
  line-height: 1;
}

/* 充值金额区域 */
.recharge-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 40rpx 30rpx;
}

.section-title {
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
  margin-bottom: 30rpx;
  display: flex;
  align-items: center;
  gap: 8rpx;
}

.gift-icon {
  width: 36rpx;
  height: 36rpx;
}

.amount-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20rpx;
}

.amount-item {
  background: #F5F5F5;
  border-radius: 16rpx;
  padding: 30rpx 20rpx;
  text-align: center;
  border: 4rpx solid transparent;
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 120rpx;
}

.amount-item.active {
  background: #FFF1F0;
  border-color: #FF4D4F;
}

.amount-value {
  font-size: 36rpx;
  font-weight: 600;
  color: #333333;
  line-height: 1;
  margin-bottom: 8rpx;
}

.amount-item.active .amount-value {
  color: #FF4D4F;
}

.amount-bonus {
  font-size: 20rpx;
  color: #FF4D4F;
  background: #FFEDED;
  padding: 4rpx 12rpx;
  border-radius: 8rpx;
  margin-top: 8rpx;
}

/* 自定义金额 */
.custom-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 40rpx 30rpx;
}

.custom-input-wrapper {
  display: flex;
  align-items: center;
  background: #F5F5F5;
  border-radius: 16rpx;
  padding: 0 30rpx;
  height: 100rpx;
  margin-bottom: 20rpx;
}

.currency-symbol {
  font-size: 40rpx;
  font-weight: 600;
  color: #333333;
  margin-right: 12rpx;
}

.custom-input {
  flex: 1;
  font-size: 40rpx;
  font-weight: 600;
  color: #333333;
  height: 100%;
}

.tips {
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.tip-item {
  font-size: 24rpx;
  color: #999999;
  line-height: 1.6;
}

/* 充值优惠 */
.promotion-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 40rpx 30rpx;
}

.promotion-list {
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.promotion-item {
  display: flex;
  align-items: flex-start;
}

.promotion-left {
  display: flex;
  align-items: flex-start;
  gap: 12rpx;
  flex: 1;
}

.check-icon {
  width: 32rpx;
  height: 32rpx;
  margin-top: 4rpx;
  flex-shrink: 0;
}

.promotion-text {
  font-size: 26rpx;
  color: #666666;
  line-height: 1.6;
  flex: 1;
}

/* 充值记录 */
.record-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 40rpx 30rpx;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 30rpx;
}

.view-more {
  display: flex;
  align-items: center;
  gap: 4rpx;
}

.more-text {
  font-size: 24rpx;
  color: #999999;
}

.arrow-icon {
  width: 16rpx;
  height: 16rpx;
}

.record-list {
  display: flex;
  flex-direction: column;
  gap: 30rpx;
}

.record-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: 30rpx;
  border-bottom: 2rpx solid #F5F5F5;
}

.record-item:last-child {
  padding-bottom: 0;
  border-bottom: none;
}

.record-left {
  display: flex;
  flex-direction: column;
  gap: 8rpx;
  flex: 1;
}

.record-title {
  font-size: 28rpx;
  color: #333333;
  font-weight: 500;
}

.record-time {
  font-size: 24rpx;
  color: #999999;
}

.record-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8rpx;
}

.record-amount {
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
}

.record-amount.success {
  color: #52C41A;
}

.record-status {
  font-size: 22rpx;
  padding: 4rpx 12rpx;
  border-radius: 8rpx;
}

.record-status.success {
  color: #52C41A;
  background: #F6FFED;
}

.record-status.failed {
  color: #FF4D4F;
  background: #FFF1F0;
}

.record-status.pending {
  color: #FAAD14;
  background: #FFFBE6;
}

.empty-record {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 60rpx 0;
}

.empty-icon {
  width: 160rpx;
  height: 160rpx;
  margin-bottom: 20rpx;
  opacity: 0.6;
}

.empty-text {
  font-size: 26rpx;
  color: #999999;
}

/* 底部充值按钮 */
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

.total-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4rpx;
}

.total-label {
  font-size: 24rpx;
  color: #999999;
}

.total-amount {
  font-size: 40rpx;
  font-weight: 700;
  color: #FF4D4F;
  line-height: 1;
}

.recharge-btn {
  background: #FF4D4F;
  border-radius: 40rpx;
  height: 88rpx;
  padding: 0 60rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.recharge-text {
  font-size: 32rpx;
  font-weight: 600;
  color: #FFFFFF;
  line-height: 1;
}
</style>

