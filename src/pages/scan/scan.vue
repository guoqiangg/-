<template>
  <view class="page">
    <!-- 扫码界面 -->
    <view class="scan-container">
      <!-- 顶部提示区域 -->
      <view class="top-section">
        <text class="scan-title">扫码点餐</text>
        <text class="scan-tip">将二维码/条码放入框内，即可自动扫描</text>
      </view>

      <!-- 扫描区域 -->
      <view class="scan-card">
        <view class="scan-area">
          <!-- 扫描框 -->
          <view class="scan-frame">
            <!-- 四个角的装饰 -->
            <view class="corner corner-tl"></view>
            <view class="corner corner-tr"></view>
            <view class="corner corner-bl"></view>
            <view class="corner corner-br"></view>
            
            <!-- 扫描线动画 -->
            <view class="scan-line" :class="{ 'scanning': isScanning }"></view>
          </view>
          
          <!-- 扫描框提示文字 -->
          <text class="frame-tip">请将二维码/条码放入框内</text>
        </view>
      </view>

      <!-- 底部操作区域 -->
      <view class="bottom-section">
        <!-- 功能按钮组 -->
        <view class="action-buttons">
          <view class="action-item" @tap="showHistory">
            <view class="action-icon">
              <view class="action-icon-placeholder"></view>
            </view>
            <text class="action-text">扫码记录</text>
          </view>
          <view class="action-item" @tap="showHelp">
            <view class="action-icon">
              <view class="action-icon-placeholder"></view>
            </view>
            <text class="action-text">使用帮助</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 扫码历史弹窗 -->
    <view class="history-modal" v-if="showHistoryModal" @tap="closeHistory">
      <view class="modal-content" @tap.stop>
        <view class="modal-header">
          <text class="modal-title">扫码记录</text>
          <view class="modal-close" @tap="closeHistory">
            <view class="close-icon-placeholder"></view>
          </view>
        </view>
        <view class="modal-body">
          <view v-if="scanHistory.length === 0" class="empty-history">
            <text class="empty-text">暂无扫码记录</text>
          </view>
          <scroll-view v-else class="history-list" scroll-y>
            <view 
              v-for="(item, index) in scanHistory" 
              :key="index"
              class="history-item"
              @tap="handleHistoryItem(item)"
            >
              <view class="history-content">
                <text class="history-text">{{ item.result }}</text>
                <text class="history-time">{{ item.time }}</text>
              </view>
              <text class="history-arrow">›</text>
            </view>
          </scroll-view>
        </view>
        <view class="modal-footer" v-if="scanHistory.length > 0">
          <text class="clear-btn" @tap="clearHistory">清空记录</text>
        </view>
      </view>
    </view>

    <!-- 帮助提示弹窗 -->
    <view class="help-modal" v-if="showHelpModal" @tap="closeHelp">
      <view class="modal-content" @tap.stop>
        <view class="modal-header">
          <text class="modal-title">使用帮助</text>
          <view class="modal-close" @tap="closeHelp">
            <view class="close-icon-placeholder"></view>
          </view>
        </view>
        <view class="modal-body">
          <view class="help-content">
            <view class="help-item">
              <text class="help-title">1. 如何扫码？</text>
              <text class="help-desc">点击"点击扫码"按钮，将二维码/条码放入扫描框内即可自动识别</text>
            </view>
            <view class="help-item">
              <text class="help-title">2. 支持哪些码？</text>
              <text class="help-desc">支持二维码、条形码等多种格式</text>
            </view>
            <view class="help-item">
              <text class="help-title">3. 扫码后做什么？</text>
              <text class="help-desc">扫码后会自动识别内容，可跳转到商品详情、订单页面等</text>
            </view>
          </view>
        </view>
      </view>
    </view>

    <!-- 底部导航栏 -->
    <TabBar />
  </view>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import TabBar from '@/components/TabBar/TabBar.vue'

// 扫描状态
const isScanning = ref(false)

// 扫码历史记录
const scanHistory = ref<Array<{ result: string; time: string; type?: string }>>([])

// 弹窗显示状态
const showHistoryModal = ref(false)
const showHelpModal = ref(false)

// 页面加载时读取历史记录
onMounted(() => {
  loadHistory()
})

// 加载历史记录
const loadHistory = () => {
  try {
    const history = uni.getStorageSync('scanHistory')
    if (history) {
      scanHistory.value = JSON.parse(history)
    }
  } catch (e) {
    console.error('加载历史记录失败:', e)
  }
}

// 保存历史记录
const saveHistory = (result: string, type?: string) => {
  const historyItem = {
    result: result.length > 30 ? result.substring(0, 30) + '...' : result,
    time: formatTime(new Date()),
    type: type || 'unknown'
  }
  
  // 检查是否已存在相同记录
  const exists = scanHistory.value.some(item => item.result === historyItem.result)
  if (!exists) {
    scanHistory.value.unshift(historyItem)
    // 最多保存20条记录
    if (scanHistory.value.length > 20) {
      scanHistory.value = scanHistory.value.slice(0, 20)
    }
    
    try {
      uni.setStorageSync('scanHistory', JSON.stringify(scanHistory.value))
    } catch (e) {
      console.error('保存历史记录失败:', e)
    }
  }
}

// 格式化时间
const formatTime = (date: Date) => {
  const year = date.getFullYear()
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')
  const hour = String(date.getHours()).padStart(2, '0')
  const minute = String(date.getMinutes()).padStart(2, '0')
  return `${year}-${month}-${day} ${hour}:${minute}`
}

// 处理扫码
const handleScan = () => {
  isScanning.value = true
  
  uni.scanCode({
    success: (res) => {
      isScanning.value = false
      console.log('扫码成功:', res)
      
      const result = res.result
      const scanType = res.scanType || 'unknown'
      
      // 保存到历史记录
      saveHistory(result, scanType)
      
      // 处理扫码结果
      handleScanResult(result, scanType)
    },
    fail: (err) => {
      isScanning.value = false
      console.error('扫码失败:', err)
      
      if (err.errMsg && err.errMsg.includes('cancel')) {
        // 用户取消扫码，不显示错误提示
        return
      }
      
      uni.showToast({
        title: '扫码失败，请重试',
        icon: 'none',
        duration: 2000
      })
    }
  })
}

// 处理扫码结果
const handleScanResult = (result: string, scanType: string) => {
  // 判断结果类型并跳转
  if (result.startsWith('http://') || result.startsWith('https://')) {
    // URL链接
    uni.showModal({
      title: '扫码结果',
      content: `检测到链接：${result}\n是否打开？`,
      success: (modalRes) => {
        if (modalRes.confirm) {
          // #ifdef H5
          window.open(result, '_blank')
          // #endif
          // #ifndef H5
          uni.showToast({
            title: '请在浏览器中打开',
            icon: 'none'
          })
          // #endif
        }
      }
    })
  } else if (result.startsWith('product:')) {
    // 商品二维码（示例格式：product:123）
    const productId = result.replace('product:', '')
    uni.navigateTo({
      url: `/pages/product/detail?id=${productId}`
    })
  } else if (result.startsWith('order:')) {
    // 订单二维码（示例格式：order:123456）
    const orderId = result.replace('order:', '')
    uni.navigateTo({
      url: `/pages/orders/detail?id=${orderId}`
    })
  } else {
    // 其他类型，显示结果
    uni.showModal({
      title: '扫码结果',
      content: result,
      showCancel: false,
      confirmText: '确定'
    })
  }
}

// 显示历史记录
const showHistory = () => {
  showHistoryModal.value = true
}

// 关闭历史记录
const closeHistory = () => {
  showHistoryModal.value = false
}

// 处理历史记录项点击
const handleHistoryItem = (item: any) => {
  closeHistory()
  handleScanResult(item.result, item.type || 'unknown')
}

// 清空历史记录
const clearHistory = () => {
  uni.showModal({
    title: '提示',
    content: '确定要清空所有扫码记录吗？',
    success: (res) => {
      if (res.confirm) {
        scanHistory.value = []
        try {
          uni.removeStorageSync('scanHistory')
        } catch (e) {
          console.error('清空历史记录失败:', e)
        }
        uni.showToast({
          title: '已清空',
          icon: 'success'
        })
      }
    }
  })
}

// 显示帮助
const showHelp = () => {
  showHelpModal.value = true
}

// 关闭帮助
const closeHelp = () => {
  showHelpModal.value = false
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background-color: #F5F5F5;
  padding-bottom: 140rpx;
  position: relative;
}

.scan-container {
  padding: 40rpx 20rpx;
  min-height: calc(100vh - 140rpx);
  display: flex;
  flex-direction: column;
}

/* 顶部区域 */
.top-section {
  text-align: center;
  margin-bottom: 60rpx;
  padding: 0 20rpx;
}

.scan-title {
  display: block;
  font-size: 48rpx;
  font-weight: 600;
  color: #333333;
  margin-bottom: 20rpx;
}

.scan-tip {
  display: block;
  font-size: 28rpx;
  color: #666666;
  line-height: 1.5;
}

/* 扫描区域卡片 */
.scan-card {
  margin: 0 20rpx 40rpx;
  background: #FFFFFF;
  border-radius: 24rpx;
  padding: 40rpx 20rpx;
  box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.06);
}

.scan-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.scan-frame {
  width: 500rpx;
  height: 500rpx;
  position: relative;
  border: 2rpx solid #E5E5E5;
  border-radius: 20rpx;
  background: #F5F5F5;
}

/* 四个角的装饰 */
.corner {
  position: absolute;
  width: 60rpx;
  height: 60rpx;
  border: 4rpx solid #333333;
}

.corner-tl {
  top: -4rpx;
  left: -4rpx;
  border-right: none;
  border-bottom: none;
  border-top-left-radius: 20rpx;
}

.corner-tr {
  top: -4rpx;
  right: -4rpx;
  border-left: none;
  border-bottom: none;
  border-top-right-radius: 20rpx;
}

.corner-bl {
  bottom: -4rpx;
  left: -4rpx;
  border-right: none;
  border-top: none;
  border-bottom-left-radius: 20rpx;
}

.corner-br {
  bottom: -4rpx;
  right: -4rpx;
  border-left: none;
  border-top: none;
  border-bottom-right-radius: 20rpx;
}

/* 扫描线 */
.scan-line {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4rpx;
  background: linear-gradient(90deg, transparent, #333333, transparent);
  opacity: 0;
  transition: opacity 0.3s;
}

.scan-line.scanning {
  animation: scanMove 2s linear infinite;
  opacity: 1;
}

@keyframes scanMove {
  0% {
    top: 0;
    opacity: 1;
  }
  50% {
    opacity: 1;
  }
  100% {
    top: 100%;
    opacity: 0;
  }
}

.frame-tip {
  margin-top: 40rpx;
  font-size: 28rpx;
  color: #666666;
  text-align: center;
}

/* 底部操作区域 */
.bottom-section {
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* 功能按钮组 */
.action-buttons {
  display: flex;
  gap: 60rpx;
}

.action-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.action-icon {
  width: 80rpx;
  height: 80rpx;
  background: #FFFFFF;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 16rpx;
  box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.06);
  border: 1rpx solid #F0F0F0;
}

.action-icon-placeholder {
  width: 50rpx;
  height: 50rpx;
  background: #E5E5E5;
  border-radius: 50%;
}

.action-text {
  font-size: 24rpx;
  color: #666666;
}

/* 弹窗样式 */
.history-modal,
.help-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40rpx;
}

.modal-content {
  width: 100%;
  max-width: 600rpx;
  max-height: 80vh;
  background: #FFFFFF;
  border-radius: 24rpx;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 32rpx 40rpx;
  border-bottom: 1rpx solid #F0F0F0;
}

.modal-title {
  font-size: 36rpx;
  font-weight: 600;
  color: #333333;
}

.modal-close {
  width: 60rpx;
  height: 60rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.close-icon-placeholder {
  width: 40rpx;
  height: 40rpx;
  background: #E5E5E5;
  border-radius: 50%;
}

.modal-body {
  flex: 1;
  overflow: hidden;
}

.empty-history {
  padding: 120rpx 40rpx;
  text-align: center;
}

.empty-text {
  font-size: 28rpx;
  color: #999999;
}

.history-list {
  max-height: 60vh;
  padding: 20rpx 0;
}

.history-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24rpx 40rpx;
  border-bottom: 1rpx solid #F5F5F5;
}

.history-item:active {
  background: #F5F5F5;
}

.history-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.history-text {
  font-size: 28rpx;
  color: #333333;
}

.history-time {
  font-size: 24rpx;
  color: #999999;
}

.history-arrow {
  font-size: 32rpx;
  color: #CCCCCC;
  margin-left: 20rpx;
}

.modal-footer {
  padding: 24rpx 40rpx;
  border-top: 1rpx solid #F0F0F0;
  text-align: center;
}

.clear-btn {
  font-size: 28rpx;
  color: #FF5722;
}

/* 帮助内容 */
.help-content {
  padding: 40rpx;
}

.help-item {
  margin-bottom: 40rpx;
}

.help-item:last-child {
  margin-bottom: 0;
}

.help-title {
  display: block;
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
  margin-bottom: 16rpx;
}

.help-desc {
  display: block;
  font-size: 28rpx;
  color: #666666;
  line-height: 1.6;
}
</style>
