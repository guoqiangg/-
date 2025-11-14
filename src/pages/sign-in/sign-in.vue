<template>
  <view class="page">
    <scroll-view class="scroll-content" scroll-y>
      <!-- 签到统计 -->
      <view class="stats-card">
        <view class="stats-bg"></view>
        <view class="stats-content">
          <view class="stat-item">
            <text class="stat-value">{{ monthSignDays }}</text>
            <text class="stat-label">本月签到</text>
          </view>
          <view class="stat-divider"></view>
          <view class="stat-item">
            <text class="stat-value">{{ continueSignDays }}</text>
            <text class="stat-label">连续签到</text>
          </view>
          <view class="stat-divider"></view>
          <view class="stat-item">
            <text class="stat-value">{{ totalSignDays }}</text>
            <text class="stat-label">累计签到</text>
          </view>
        </view>
      </view>

      <!-- 签到日历 -->
      <view class="calendar-card">
        <view class="calendar-header">
          <text class="calendar-title">{{ currentMonth }}</text>
        </view>
        
        <!-- 星期标题 -->
        <view class="week-header">
          <text class="week-day" v-for="day in weekDays" :key="day">{{ day }}</text>
        </view>
        
        <!-- 日期网格 -->
        <view class="calendar-grid">
          <view 
            class="calendar-day" 
            v-for="(day, index) in calendarDays" 
            :key="index"
            :class="{
              'empty': !day.date,
              'signed': day.signed,
              'today': day.isToday,
              'future': day.isFuture
            }"
          >
            <text v-if="day.date" class="day-num">{{ day.date }}</text>
            <view v-if="day.signed" class="sign-mark">
              <image class="check-icon" src="/static/icons/check-white.png" mode="aspectFit" />
            </view>
          </view>
        </view>
      </view>

      <!-- 签到按钮 -->
      <view class="sign-button-wrapper">
        <view 
          class="sign-button" 
          :class="{ disabled: isSignedToday }"
          @tap="handleSign"
        >
          <text class="sign-text">{{ isSignedToday ? '今日已签到' : '立即签到' }}</text>
        </view>
        <text v-if="!isSignedToday" class="sign-tip">点击签到可获得{{ todayReward }}积分</text>
      </view>

      <!-- 签到奖励规则 -->
      <view class="reward-section">
        <view class="section-title">
          <image class="gift-icon" src="/static/icons/gift.png" mode="aspectFit" />
          <text>签到奖励</text>
        </view>
        <view class="reward-list">
          <view 
            class="reward-item" 
            v-for="item in rewardRules" 
            :key="item.days"
            :class="{ 
              active: continueSignDays >= item.days,
              current: continueSignDays + 1 === item.days 
            }"
          >
            <view class="reward-day">
              <text class="day-text">第{{ item.days }}天</text>
              <view v-if="continueSignDays >= item.days" class="completed-mark">
                <image class="check-small" src="/static/icons/check-white.png" mode="aspectFit" />
              </view>
            </view>
            <view class="reward-value">
              <text class="points">{{ item.points }}</text>
              <text class="unit">积分</text>
            </view>
          </view>
        </view>
        <view class="reward-note">
          <text class="note-text">连续签到7天可获得额外奖励，累计签到越多奖励越多</text>
        </view>
      </view>

      <!-- 签到记录 -->
      <view class="record-section">
        <view class="section-header">
          <text class="section-title">签到记录</text>
        </view>
        
        <view v-if="signRecords.length > 0" class="record-list">
          <view class="record-item" v-for="item in signRecords" :key="item.id">
            <view class="record-left">
              <image class="calendar-icon" src="/static/icons/calendar.png" mode="aspectFit" />
              <view class="record-info">
                <text class="record-date">{{ item.date }}</text>
                <text class="record-time">{{ item.time }}</text>
              </view>
            </view>
            <view class="record-right">
              <text class="record-reward">+{{ item.points }}积分</text>
            </view>
          </view>
        </view>
        
        <view v-else class="empty-record">
          <image class="empty-icon" src="/static/icons/sign-empty.png" mode="aspectFit" />
          <text class="empty-text">暂无签到记录</text>
        </view>
      </view>
    </scroll-view>
  </view>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// 签到统计
const monthSignDays = ref(15)
const continueSignDays = ref(3)
const totalSignDays = ref(89)

// 今日是否已签到
const isSignedToday = ref(false)

// 今日奖励积分
const todayReward = computed(() => {
  const day = continueSignDays.value + 1
  if (day <= 7) {
    return day * 10
  }
  return 100
})

// 星期
const weekDays = ['一', '二', '三', '四', '五', '六', '日']

// 当前月份
const currentMonth = ref('')

// 日历数据
const calendarDays = ref<any[]>([])

// 签到奖励规则
const rewardRules = ref([
  { days: 1, points: 10 },
  { days: 2, points: 20 },
  { days: 3, points: 30 },
  { days: 4, points: 40 },
  { days: 5, points: 50 },
  { days: 6, points: 60 },
  { days: 7, points: 100 }
])

// 签到记录
const signRecords = ref([
  {
    id: '1',
    date: '2024-01-15',
    time: '09:30',
    points: 30
  },
  {
    id: '2',
    date: '2024-01-14',
    time: '10:20',
    points: 20
  },
  {
    id: '3',
    date: '2024-01-13',
    time: '08:45',
    points: 10
  }
])

// 初始化日历
const initCalendar = () => {
  const now = new Date()
  const year = now.getFullYear()
  const month = now.getMonth()
  const today = now.getDate()
  
  // 设置当前月份
  currentMonth.value = `${year}年${month + 1}月`
  
  // 获取当月第一天是星期几（0-6，0代表周日）
  const firstDay = new Date(year, month, 1).getDay()
  // 转换为周一开始（1-7，1代表周一）
  const firstDayOfWeek = firstDay === 0 ? 7 : firstDay
  
  // 获取当月天数
  const daysInMonth = new Date(year, month + 1, 0).getDate()
  
  const days: any[] = []
  
  // 填充空白天
  for (let i = 1; i < firstDayOfWeek; i++) {
    days.push({ date: null })
  }
  
  // 填充日期
  // 模拟签到数据（这里假设前15天已签到）
  const signedDates = [1, 2, 3, 5, 6, 7, 8, 10, 11, 12, 13, 14, 15]
  
  for (let i = 1; i <= daysInMonth; i++) {
    days.push({
      date: i,
      signed: signedDates.includes(i),
      isToday: i === today,
      isFuture: i > today
    })
  }
  
  calendarDays.value = days
}

// 签到
const handleSign = () => {
  if (isSignedToday.value) {
    return
  }
  
  uni.showLoading({
    title: '签到中...'
  })
  
  setTimeout(() => {
    uni.hideLoading()
    
    // 模拟签到成功
    isSignedToday.value = true
    monthSignDays.value++
    continueSignDays.value++
    totalSignDays.value++
    
    // 更新日历
    const today = new Date().getDate()
    const todayIndex = calendarDays.value.findIndex(day => day.date === today)
    if (todayIndex > -1) {
      calendarDays.value[todayIndex].signed = true
    }
    
    // 添加签到记录
    const now = new Date()
    signRecords.value.unshift({
      id: Date.now().toString(),
      date: `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`,
      time: `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`,
      points: todayReward.value
    })
    
    // 显示签到成功动画
    uni.showModal({
      title: '签到成功',
      content: `恭喜您获得${todayReward.value}积分！已连续签到${continueSignDays.value}天`,
      showCancel: false,
      confirmText: '太棒了'
    })
  }, 1000)
}

onMounted(() => {
  initCalendar()
})
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #F5F5F5;
}

.scroll-content {
  height: 100vh;
  padding-bottom: 40rpx;
}

/* 签到统计 */
.stats-card {
  position: relative;
  margin: 20rpx;
  border-radius: 24rpx;
  overflow: hidden;
}

.stats-bg {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, #FF6B6B 0%, #FF4D4F 100%);
}

.stats-content {
  position: relative;
  display: flex;
  padding: 50rpx 0;
}

.stat-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12rpx;
}

.stat-value {
  font-size: 56rpx;
  font-weight: 700;
  color: #FFFFFF;
  line-height: 1;
}

.stat-label {
  font-size: 24rpx;
  color: rgba(255, 255, 255, 0.9);
}

.stat-divider {
  width: 2rpx;
  height: 80rpx;
  background: rgba(255, 255, 255, 0.3);
}

/* 日历卡片 */
.calendar-card {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 30rpx;
}

.calendar-header {
  margin-bottom: 30rpx;
}

.calendar-title {
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
}

.week-header {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  margin-bottom: 20rpx;
}

.week-day {
  text-align: center;
  font-size: 24rpx;
  color: #999999;
  padding: 10rpx 0;
}

.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 12rpx;
}

.calendar-day {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12rpx;
  position: relative;
  background: #F5F5F5;
}

.calendar-day.empty {
  background: transparent;
}

.calendar-day.signed {
  background: #FF4D4F;
}

.calendar-day.today {
  border: 4rpx solid #FF4D4F;
  background: #FFFFFF;
}

.calendar-day.today.signed {
  background: #FF4D4F;
  border-color: #FF4D4F;
}

.calendar-day.future {
  background: #FAFAFA;
}

.day-num {
  font-size: 26rpx;
  color: #333333;
  line-height: 1;
}

.calendar-day.signed .day-num {
  color: #FFFFFF;
}

.calendar-day.future .day-num {
  color: #CCCCCC;
}

.sign-mark {
  position: absolute;
  bottom: 4rpx;
  right: 4rpx;
  width: 20rpx;
  height: 20rpx;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.check-icon {
  width: 12rpx;
  height: 12rpx;
}

/* 签到按钮 */
.sign-button-wrapper {
  margin: 40rpx 20rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16rpx;
}

.sign-button {
  width: 100%;
  height: 100rpx;
  background: linear-gradient(135deg, #FF6B6B 0%, #FF4D4F 100%);
  border-radius: 50rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 8rpx 24rpx rgba(255, 77, 79, 0.3);
}

.sign-button.disabled {
  background: #CCCCCC;
  box-shadow: none;
}

.sign-text {
  font-size: 36rpx;
  font-weight: 600;
  color: #FFFFFF;
  line-height: 1;
}

.sign-tip {
  font-size: 24rpx;
  color: #FF4D4F;
}

/* 签到奖励 */
.reward-section {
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
  gap: 8rpx;
}

.gift-icon {
  width: 36rpx;
  height: 36rpx;
}

.reward-list {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 16rpx;
  margin-bottom: 30rpx;
}

.reward-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12rpx;
  padding: 16rpx 8rpx;
  background: #F5F5F5;
  border-radius: 12rpx;
  border: 4rpx solid transparent;
}

.reward-item.active {
  background: #FFF1F0;
  border-color: #FF4D4F;
}

.reward-item.current {
  background: linear-gradient(135deg, #FF6B6B 0%, #FF4D4F 100%);
  border-color: #FF4D4F;
}

.reward-day {
  position: relative;
  width: 100%;
  text-align: center;
}

.day-text {
  font-size: 22rpx;
  color: #666666;
}

.reward-item.current .day-text {
  color: #FFFFFF;
}

.completed-mark {
  position: absolute;
  top: -8rpx;
  right: -4rpx;
  width: 28rpx;
  height: 28rpx;
  background: #52C41A;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.check-small {
  width: 16rpx;
  height: 16rpx;
}

.reward-value {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4rpx;
}

.points {
  font-size: 28rpx;
  font-weight: 600;
  color: #FF4D4F;
  line-height: 1;
}

.reward-item.current .points {
  color: #FFFFFF;
}

.unit {
  font-size: 20rpx;
  color: #999999;
}

.reward-item.current .unit {
  color: rgba(255, 255, 255, 0.9);
}

.reward-note {
  background: #FFF7E6;
  padding: 20rpx;
  border-radius: 12rpx;
  border-left: 6rpx solid #FAAD14;
}

.note-text {
  font-size: 24rpx;
  color: #666666;
  line-height: 1.6;
}

/* 签到记录 */
.record-section {
  background: #FFFFFF;
  margin: 20rpx;
  border-radius: 24rpx;
  padding: 30rpx;
}

.section-header {
  margin-bottom: 30rpx;
}

.record-list {
  display: flex;
  flex-direction: column;
  gap: 24rpx;
}

.record-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24rpx;
  background: #F5F5F5;
  border-radius: 12rpx;
}

.record-left {
  display: flex;
  align-items: center;
  gap: 16rpx;
  flex: 1;
}

.calendar-icon {
  width: 40rpx;
  height: 40rpx;
}

.record-info {
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.record-date {
  font-size: 28rpx;
  color: #333333;
  font-weight: 500;
}

.record-time {
  font-size: 22rpx;
  color: #999999;
}

.record-right {
  flex-shrink: 0;
}

.record-reward {
  font-size: 32rpx;
  font-weight: 600;
  color: #FF4D4F;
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
</style>

