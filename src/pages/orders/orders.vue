<template>
  <view class="page">
    <!-- 顶部标签 -->
    <view class="tabs">
      <view 
        v-for="(tab, index) in tabs" 
        :key="index"
        class="tab-item"
        :class="currentTab === index ? 'active' : ''"
        @tap="switchTab(index)"
      >
        <text class="tab-text">{{ tab }}</text>
      </view>
    </view>

    <!-- 订单列表 -->
    <scroll-view 
      v-if="orders.length > 0"
      class="order-list" 
      scroll-y
    >
      <view 
        v-for="order in filteredOrders" 
        :key="order.id"
        class="order-card"
        @tap="goToOrderDetail(order.id)"
      >
        <!-- 订单头部 -->
        <view class="order-header">
          <view class="order-info">
            <text class="order-number">订单号: {{ order.orderNo }}</text>
            <text class="order-time">{{ order.createTime }}</text>
          </view>
          <view class="order-status" :class="'status-' + order.status">
            <text class="status-text">{{ getStatusText(order.status) }}</text>
          </view>
        </view>

        <!-- 订单商品 -->
        <view class="order-products">
          <view 
            v-for="(product, pIndex) in order.products" 
            :key="pIndex"
            class="product-item"
          >
            <image class="product-img" :src="product.image" mode="aspectFill" />
            <view class="product-info">
              <text class="product-name">{{ product.name }}</text>
              <text class="product-spec">{{ product.spec }}</text>
              <view class="product-footer">
                <text class="product-price">¥{{ product.price }}</text>
                <text class="product-count">x{{ product.count }}</text>
              </view>
            </view>
          </view>
        </view>

        <!-- 骑手状态（仅配送订单显示） -->
        <view v-if="order.type === 'delivery'" class="rider-status">
          <view class="rider-timeline">
            <view 
              v-for="(step, sIndex) in getRiderSteps(order.status)" 
              :key="sIndex"
              class="timeline-item"
              :class="sIndex === 0 ? 'active' : ''"
            >
              <view class="timeline-dot"></view>
              <view class="timeline-content">
                <view class="timeline-header">
                  <text class="timeline-time">{{ step.time }}</text>
                  <text class="timeline-title">{{ step.title }}</text>
                </view>
                <text v-if="step.desc" class="timeline-desc">{{ step.desc }}</text>
              </view>
            </view>
          </view>
        </view>

        <!-- 自取信息（仅自取订单显示） -->
        <view v-if="order.type === 'pickup' && order.status !== 'pending' && order.status !== 'cancelled'" class="pickup-info">
          <view class="pickup-item">
            <text class="pickup-label">门店位置</text>
            <view class="pickup-value-wrapper">
              <text class="pickup-value">{{ order.storeAddress || '武汉市江汉区中山大道688号' }}</text>
              <view class="nav-btn" @tap.stop="navigateToStore">
                <text class="nav-text">导航</text>
              </view>
            </view>
          </view>
          <view class="pickup-item">
            <text class="pickup-label">临时门禁密码</text>
            <view class="pickup-value-wrapper">
              <text class="pickup-value password">{{ order.doorPassword || '123456' }}</text>
              <text class="password-tip">取货后密码失效</text>
            </view>
          </view>
          <view class="pickup-item">
            <text class="pickup-label">货品位置</text>
            <text class="pickup-value location">{{ order.shelfLocation || 'A3货架-2行-3列-5格' }}</text>
          </view>
        </view>

        <!-- 订单底部 -->
        <view class="order-footer">
          <view class="order-total">
            <text class="total-label">共{{ order.totalCount }}件 </text>
            <text class="total-text">合计: </text>
            <text class="total-price">¥{{ order.totalPrice }}</text>
          </view>
          <view class="order-actions">
            <!-- 待支付 -->
            <view 
              v-if="order.status === 'pending'"
              class="action-btn cancel"
              @tap.stop="cancelOrder(order.id)"
            >
              <text class="btn-text">取消订单</text>
            </view>
            <view 
              v-if="order.status === 'pending'"
              class="action-btn primary"
              @tap.stop="payOrder(order.id)"
            >
              <text class="btn-text">去支付</text>
            </view>
            
            <!-- 配送中 - 显示联系骑手和联系客服 -->
            <view 
              v-if="order.status === 'delivering' && order.type === 'delivery'"
              class="action-btn cancel"
              @tap.stop="callRider"
            >
              <text class="btn-text">联系骑手</text>
            </view>
            <view 
              v-if="order.status === 'delivering' && order.type === 'delivery'"
              class="action-btn cancel"
              @tap.stop="callService"
            >
              <text class="btn-text">联系客服</text>
            </view>
            
            <!-- 待自取 - 显示联系客服 -->
            <view 
              v-if="order.status === 'preparing' && order.type === 'pickup'"
              class="action-btn cancel"
              @tap.stop="callService"
            >
              <text class="btn-text">联系客服</text>
            </view>
            
            <!-- 已完成 -->
            <view 
              v-if="order.status === 'completed'"
              class="action-btn primary"
              @tap.stop="reorder(order.id)"
            >
              <text class="btn-text">再来一单</text>
            </view>
          </view>
        </view>
      </view>
    </scroll-view>

    <!-- 空状态 -->
    <view v-else class="empty-state">
      <image class="empty-icon" src="/static/icons/empty-order.png" mode="aspectFit" />
      <text class="empty-text">您当前还没有订单</text>
      <view class="go-order-btn" @tap="goToOrder">
        <text class="btn-text">去点单</text>
      </view>
    </view>

    <!-- TabBar -->
    <TabBar />
  </view>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import TabBar from '@/components/TabBar/TabBar.vue'

// 标签列表
const tabs = ref(['全部', '配送', '自取'])

// 当前选中的标签
const currentTab = ref(0)

// 订单列表（示例数据）
const orders = ref([
  {
    id: 1,
    orderNo: '202501101234567890',
    createTime: '2025-01-10 14:30',
    type: 'pickup',
    status: 'pending',
    products: [
      {
        name: '【奶油小香】6片黑灰色美瞳[欧巴兰]彩色隐形眼镜',
        spec: '规格:100',
        price: 36,
        count: 2,
        image: '/static/yuepao/高光巧.jpg'
      }
    ],
    totalCount: 2,
    totalPrice: 72
  },
  {
    id: 2,
    orderNo: '202501101234567891',
    createTime: '2025-01-10 13:15',
    type: 'pickup',
    status: 'preparing',
    storeAddress: '武汉市江汉区中山大道688号爱妃美瞳隐形眼镜护理液(江汉店)',
    doorPassword: '123456',
    shelfLocation: 'A3货架-2行-3列-5格',
    products: [
      {
        name: '【星语绮梦】6片美瞳彩色隐形眼镜',
        spec: '规格:150',
        price: 36,
        count: 1,
        image: '/static/yuepao/高光巧.jpg'
      },
      {
        name: '【巴黎小镇】6片美瞳彩色隐形眼镜',
        spec: '规格:200',
        price: 36,
        count: 1,
        image: '/static/yuepao/高光巧.jpg'
      }
    ],
    totalCount: 2,
    totalPrice: 72
  },
  {
    id: 7,
    orderNo: '202501101234567896',
    createTime: '2025-01-10 12:45',
    type: 'delivery',
    status: 'delivering',
    products: [
      {
        name: '【玛瑙黑金】6片美瞳彩色隐形眼镜',
        spec: '规格:225',
        price: 36,
        count: 2,
        image: '/static/yuepao/高光巧.jpg'
      }
    ],
    totalCount: 2,
    totalPrice: 72
  },
  {
    id: 3,
    orderNo: '202501101234567892',
    createTime: '2025-01-09 18:20',
    type: 'pickup',
    status: 'completed',
    storeAddress: '武汉市江汉区中山大道688号爱妃美瞳隐形眼镜护理液(江汉店)',
    doorPassword: '654321',
    shelfLocation: 'B5货架-1行-2列-3格',
    products: [
      {
        name: '【春日薄】6片美瞳彩色隐形眼镜',
        spec: '规格:125',
        price: 36,
        count: 3,
        image: '/static/yuepao/高光巧.jpg'
      }
    ],
    totalCount: 3,
    totalPrice: 108
  },
  {
    id: 4,
    orderNo: '202501101234567893',
    createTime: '2025-01-09 16:45',
    type: 'delivery',
    status: 'completed',
    products: [
      {
        name: '【怪可爱】6片美瞳彩色隐形眼镜',
        spec: '规格:175',
        price: 36,
        count: 1,
        image: '/static/yuepao/高光巧.jpg'
      }
    ],
    totalCount: 1,
    totalPrice: 36
  },
  {
    id: 5,
    orderNo: '202501101234567894',
    createTime: '2025-01-09 12:10',
    type: 'pickup',
    status: 'cancelled',
    products: [
      {
        name: '【元气奶泡】6片美瞳彩色隐形眼镜',
        spec: '规格:250',
        price: 36,
        count: 2,
        image: '/static/yuepao/高光巧.jpg'
      }
    ],
    totalCount: 2,
    totalPrice: 72
  },
  {
    id: 6,
    orderNo: '202501101234567895',
    createTime: '2025-01-08 20:30',
    type: 'delivery',
    status: 'completed',
    products: [
      {
        name: '【宝石香吻】6片美瞳彩色隐形眼镜',
        spec: '规格:0',
        price: 36,
        count: 4,
        image: '/static/yuepao/高光巧.jpg'
      }
    ],
    totalCount: 4,
    totalPrice: 144
  }
])

// 切换标签
const switchTab = (index: number) => {
  currentTab.value = index
}

// 筛选订单
const filteredOrders = computed(() => {
  if (currentTab.value === 0) {
    return orders.value
  }
  
  const typeMap: any = {
    1: 'delivery',
    2: 'pickup'
  }
  
  const targetType = typeMap[currentTab.value]
  return orders.value.filter(order => order.type === targetType)
})

// 获取状态文本
const getStatusText = (status: string) => {
  const statusMap: any = {
    pending: '待支付',
    paid: '已支付',
    preparing: '待自取',
    delivering: '配送中',
    completed: '已完成',
    cancelled: '已取消'
  }
  return statusMap[status] || ''
}

// 获取骑手配送步骤
const getRiderSteps = (status: string) => {
  const baseSteps = [
    {
      time: '2025-11-09 15:11',
      title: '下单成功',
      desc: '运单号：1762672276442022844'
    }
  ]

  if (status === 'paid') {
    return [
      {
        time: '2025-11-09 15:12',
        title: '骑手接单成功',
        desc: '配送员：陈卫华 联系方式：13476059298'
      },
      ...baseSteps
    ]
  }

  if (status === 'delivering') {
    return [
      {
        time: '2025-11-09 15:39',
        title: '骑手已取货，配送中',
        desc: '查看位置'
      },
      {
        time: '2025-11-09 15:39',
        title: '骑手已到店',
        desc: '骑手已到店，请安排出货'
      },
      {
        time: '2025-11-09 15:12',
        title: '骑手接单成功',
        desc: '配送员：陈卫华 联系方式：13476059298'
      },
      ...baseSteps
    ]
  }

  if (status === 'completed') {
    return [
      {
        time: '2025-11-09 15:49',
        title: '配送已完成',
        desc: '顾客已收到商品'
      },
      {
        time: '2025-11-09 15:39',
        title: '骑手已取货，配送中',
        desc: ''
      },
      {
        time: '2025-11-09 15:39',
        title: '骑手已到店',
        desc: '骑手已到店，请安排出货'
      },
      {
        time: '2025-11-09 15:12',
        title: '骑手接单成功',
        desc: '配送员：陈卫华'
      },
      ...baseSteps
    ]
  }

  return baseSteps
}

// 跳转到订单详情
const goToOrderDetail = (orderId: number) => {
  uni.showToast({
    title: '订单详情',
    icon: 'none'
  })
}

// 取消订单
const cancelOrder = (orderId: number) => {
  uni.showModal({
    title: '提示',
    content: '确定要取消订单吗？',
    success: (res) => {
      if (res.confirm) {
        uni.showToast({
          title: '订单已取消',
          icon: 'success'
        })
      }
    }
  })
}

// 支付订单
const payOrder = (orderId: number) => {
  uni.showToast({
    title: '去支付',
    icon: 'none'
  })
}

// 再来一单
const reorder = (orderId: number) => {
  uni.showToast({
    title: '再来一单',
    icon: 'none'
  })
}

// 导航到门店
const navigateToStore = () => {
  uni.openLocation({
    latitude: 30.5951,
    longitude: 114.3055,
    name: '爱妃美瞳隐形眼镜护理液(江汉店)',
    address: '武汉市江汉区中山大道688号',
    scale: 18
  })
}

// 联系骑手
const callRider = () => {
  uni.makePhoneCall({
    phoneNumber: '13476059298'
  })
}

// 联系客服
const callService = () => {
  uni.makePhoneCall({
    phoneNumber: '10105557'
  })
}

// 去点单
const goToOrder = () => {
  uni.redirectTo({
    url: '/pages/order/order'
  })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #F5F5F5;
  display: flex;
  flex-direction: column;
  padding-bottom: 140rpx;
}

/* 顶部标签 */
.tabs {
  background: #FFFFFF;
  display: flex;
  padding: 0 30rpx;
}

.tab-item {
  flex: 1;
  padding: 30rpx 0;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.tab-item.active::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 60rpx;
  height: 6rpx;
  background: #FF4D4F;
  border-radius: 3rpx;
}

.tab-text {
  font-size: 28rpx;
  color: #666666;
}

.tab-item.active .tab-text {
  color: #FF4D4F;
  font-weight: 600;
}

/* 订单列表 */
.order-list {
  flex: 1;
  padding: 20rpx 30rpx;
  width: 100%;
  box-sizing: border-box;
}

.order-card {
  background: #FFFFFF;
  border-radius: 16rpx;
  margin-bottom: 20rpx;
  overflow: hidden;
  width: 100%;
  box-sizing: border-box;
}

/* 订单头部 */
.order-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24rpx;
  border-bottom: 2rpx solid #F5F5F5;
  width: 100%;
  box-sizing: border-box;
}

.order-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8rpx;
  min-width: 0;
  overflow: hidden;
  margin-right: 20rpx;
}

.order-number {
  font-size: 26rpx;
  color: #333333;
  font-weight: 500;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.order-time {
  font-size: 22rpx;
  color: #999999;
}

.order-status {
  padding: 8rpx 20rpx;
  border-radius: 20rpx;
  background: #F5F5F5;
  flex-shrink: 0;
}

.order-status.status-pending {
  background: #FFF5F5;
}

.order-status.status-paid {
  background: #FFF5E8;
}

.order-status.status-preparing {
  background: #E8F5FF;
}

.order-status.status-delivering {
  background: #E8F5E9;
}

.order-status.status-completed {
  background: #F0F9FF;
}

.order-status.status-cancelled {
  background: #F5F5F5;
}

.order-status.status-pending .status-text {
  color: #FF4D4F !important;
}

.order-status.status-paid .status-text {
  color: #FF9800 !important;
}

.order-status.status-preparing .status-text {
  color: #2196F3 !important;
}

.order-status.status-delivering .status-text {
  color: #4CAF50 !important;
}

.order-status.status-completed .status-text {
  color: #4CAF50 !important;
}

.status-text {
  font-size: 24rpx;
  color: #999999;
}

/* 订单商品 */
.order-products {
  padding: 24rpx;
}

.product-item {
  display: flex;
  margin-bottom: 20rpx;
  width: 100%;
  overflow: hidden;
}

.product-item:last-child {
  margin-bottom: 0;
}

.product-img {
  width: 140rpx;
  height: 140rpx;
  border-radius: 12rpx;
  background: #F5F5F5;
  flex-shrink: 0;
}

.product-info {
  flex: 1;
  margin-left: 20rpx;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-width: 0;
  overflow: hidden;
}

.product-name {
  font-size: 26rpx;
  color: #333333;
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  line-height: 1.4;
  word-break: break-all;
}

.product-spec {
  font-size: 22rpx;
  color: #999999;
  margin-top: 8rpx;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.product-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 10rpx;
  width: 100%;
}

.product-price {
  font-size: 28rpx;
  font-weight: 600;
  color: #FF4D4F;
}

.product-count {
  font-size: 24rpx;
  color: #666666;
}

/* 骑手状态 */
.rider-status {
  padding: 24rpx;
  border-top: 2rpx solid #F5F5F5;
  background: #FAFAFA;
}

.rider-timeline {
  position: relative;
}

.timeline-item {
  display: flex;
  position: relative;
  padding-bottom: 24rpx;
}

.timeline-item:last-child {
  padding-bottom: 0;
}

.timeline-item:not(:last-child)::before {
  content: '';
  position: absolute;
  left: 6rpx;
  top: 24rpx;
  width: 2rpx;
  height: calc(100% - 12rpx);
  background: #E0E0E0;
}

.timeline-dot {
  width: 14rpx;
  height: 14rpx;
  border-radius: 50%;
  background: #E0E0E0;
  margin-top: 6rpx;
  flex-shrink: 0;
  position: relative;
  z-index: 1;
}

.timeline-item.active .timeline-dot {
  background: #FF4D4F;
  width: 18rpx;
  height: 18rpx;
  margin-top: 4rpx;
}

.timeline-content {
  flex: 1;
  margin-left: 16rpx;
}

.timeline-header {
  display: flex;
  align-items: baseline;
  margin-bottom: 4rpx;
}

.timeline-time {
  font-size: 22rpx;
  color: #999999;
  margin-right: 12rpx;
  flex-shrink: 0;
}

.timeline-title {
  font-size: 26rpx;
  color: #333333;
  font-weight: 500;
}

.timeline-item.active .timeline-title {
  color: #FF4D4F;
  font-weight: 600;
}

.timeline-desc {
  font-size: 24rpx;
  color: #666666;
  line-height: 1.5;
  margin-top: 4rpx;
  display: block;
}

/* 自取信息 */
.pickup-info {
  padding: 24rpx;
  border-top: 2rpx solid #F5F5F5;
  background: #FAFAFA;
}

.pickup-item {
  display: flex;
  align-items: flex-start;
  margin-bottom: 20rpx;
  line-height: 1.6;
}

.pickup-item:last-child {
  margin-bottom: 0;
}

.pickup-label {
  font-size: 26rpx;
  color: #666666;
  width: 160rpx;
  flex-shrink: 0;
}

.pickup-value {
  font-size: 26rpx;
  color: #333333;
  flex: 1;
  word-break: break-all;
}

.pickup-value-wrapper {
  flex: 1;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
}

.pickup-value.password {
  font-weight: 600;
  color: #FF4D4F;
  letter-spacing: 4rpx;
  font-size: 32rpx;
  margin-right: 12rpx;
}

.password-tip {
  font-size: 20rpx;
  color: #999999;
  line-height: 1;
}

.pickup-value.location {
  font-weight: 600;
  color: #FF4D4F;
}

.nav-btn {
  margin-left: 12rpx;
  padding: 8rpx 20rpx;
  background: #FF4D4F;
  border-radius: 20rpx;
  flex-shrink: 0;
}

.nav-text {
  font-size: 24rpx;
  color: #FFFFFF;
  line-height: 1;
}

/* 订单底部 */
.order-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24rpx;
  border-top: 2rpx solid #F5F5F5;
}

.order-total {
  display: flex;
  align-items: baseline;
}

.total-label {
  font-size: 24rpx;
  color: #666666;
}

.total-text {
  font-size: 24rpx;
  color: #666666;
}

.total-price {
  font-size: 32rpx;
  font-weight: 600;
  color: #FF4D4F;
}

.order-actions {
  display: flex;
  gap: 20rpx;
}

.action-btn {
  padding: 12rpx 32rpx;
  border-radius: 40rpx;
  border: 2rpx solid #E5E5E5;
  background: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: center;
}

.action-btn.cancel {
  border-color: #E5E5E5;
}

.action-btn.primary {
  background: #FF4D4F;
  border-color: #FF4D4F;
}

.action-btn .btn-text {
  font-size: 26rpx;
  color: #666666;
  line-height: 1;
}

.action-btn.primary .btn-text {
  color: #FFFFFF;
}

/* 空状态 */
.empty-state {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 100rpx 0;
}

.empty-icon {
  width: 300rpx;
  height: 300rpx;
  margin-bottom: 40rpx;
}

.empty-text {
  font-size: 28rpx;
  color: #999999;
  margin-bottom: 60rpx;
}

.go-order-btn {
  padding: 20rpx 80rpx;
  background: #FFFFFF;
  border: 2rpx solid #E5E5E5;
  border-radius: 60rpx;
}

.go-order-btn .btn-text {
  font-size: 28rpx;
  color: #333333;
}
</style>
