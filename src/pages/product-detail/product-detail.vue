<template>
  <view class="page">
    <!-- 商品图片轮播 -->
    <swiper class="product-swiper" :indicator-dots="true" :autoplay="true" :interval="3000" :duration="500">
      <swiper-item v-for="(img, index) in product.images" :key="index">
        <image class="swiper-img" :src="img" mode="aspectFill" />
      </swiper-item>
    </swiper>

    <!-- 商品信息 -->
    <view class="product-info">
      <!-- 价格区域 -->
      <view class="price-section">
        <view class="price-box">
          <text class="current-price">折后¥{{ product.price }}</text>
          <text class="sold-count">已售{{ product.soldCount }}</text>
        </view>
        <view class="tag-box">
          <text class="discount-tag">{{ product.discount }}折</text>
          <text class="activity-tag">门店新客立减1元</text>
          <text class="activity-tag">满10元送赠品</text>
          <text class="more-tag">优惠 ></text>
        </view>
      </view>

      <!-- 商品名称 -->
      <view class="product-name">{{ product.name }}</view>

      <!-- 送达信息 -->
      <view class="delivery-info">
        <text class="delivery-label">送达</text>
        <text class="delivery-text">{{ product.deliveryType }} 约{{ product.deliveryTime }}</text>
        <text class="free-delivery">免配送费</text>
      </view>

      <!-- 服务保障 -->
      <view class="service-info">
        <text class="service-label">服务</text>
        <view class="service-list">
          <view class="service-item">
            <image class="service-icon" src="/static/icons/check.png" mode="aspectFit" />
            <text class="service-text">支持七天无理由退货</text>
          </view>
          <view class="service-item">
            <image class="service-icon" src="/static/icons/check.png" mode="aspectFit" />
            <text class="service-text">售后保障</text>
          </view>
          <image class="arrow-icon" src="/static/icons/arrow-right.png" mode="aspectFit" />
        </view>
      </view>
    </view>

    <!-- 商品详情 -->
    <view class="detail-section">
      <view class="detail-header">
        <text class="detail-title">商品详情</text>
        <text class="more-link">查看更多 ></text>
      </view>

      <view class="detail-table">
        <view class="detail-row">
          <text class="detail-label">注册证编号/备案凭证编号</text>
          <text class="detail-value">{{ product.registrationNo }}</text>
        </view>
        <view class="detail-row">
          <text class="detail-label">包装单位</text>
          <text class="detail-value">{{ product.packageUnit }}</text>
        </view>
        <view class="detail-row">
          <text class="detail-label">佩戴周期</text>
          <text class="detail-value">{{ product.wearCycle }}</text>
        </view>
        <view class="detail-row">
          <text class="detail-label">医疗器械分类</text>
          <text class="detail-value">{{ product.deviceClass }}</text>
        </view>
        <view class="detail-row">
          <text class="detail-label">品牌</text>
          <text class="detail-value">{{ product.brand }}</text>
        </view>
      </view>

      <!-- 产品详情图片 -->
      <view class="detail-images">
        <image 
          v-for="(img, index) in product.detailImages" 
          :key="index"
          class="detail-img" 
          :src="img" 
          mode="widthFix" 
        />
      </view>
    </view>

    <!-- 底部操作栏 -->
    <view class="bottom-bar">
      <view class="left-actions">
        <view class="action-btn">
          <image class="action-icon" src="/static/icons/service.png" mode="aspectFit" />
          <text class="action-text">客服</text>
        </view>
        <view class="action-btn" @tap="goToCart">
          <view class="cart-icon-wrapper">
            <image class="action-icon" src="/static/icons/cart.png" mode="aspectFit" />
            <text class="cart-badge" v-if="cartCount > 0">{{ cartCount }}</text>
          </view>
          <text class="action-text">购物车</text>
        </view>
      </view>
      <view class="right-actions">
        <view class="add-cart-btn" @tap="addToCart">
          <text class="btn-text">加入购物车</text>
        </view>
      </view>
    </view>

    <!-- 规格选择弹窗 -->
    <SpecModal 
      :visible="showSpecModal" 
      :product="product"
      @close="showSpecModal = false"
      @confirm="handleSpecConfirm"
    />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import SpecModal from '@/components/SpecModal/SpecModal.vue'

// 商品数据
const product = ref({
  id: 1,
  name: '【奶油小香】6片黑灰色美瞳[欧巴兰]彩色隐形眼镜(Obalen)(奶油小香)(日抛)6片/盒',
  price: 36,
  originalPrice: 69,
  discount: 5.14,
  soldCount: 41,
  deliveryType: '商家自配',
  deliveryTime: '48分钟',
  registrationNo: '国械注准20183160309',
  packageUnit: '盒',
  wearCycle: '日抛',
  deviceClass: 'III类',
  brand: '欧巴兰',
  images: [
    '/static/yuepao/高光巧.jpg',
    '/static/yuepao/高光巧.jpg',
    '/static/yuepao/高光巧.jpg',
    '/static/yuepao/高光巧.jpg'
  ],
  detailImages: [
    '/static/yuepao/高光巧.jpg',
    '/static/yuepao/高光巧.jpg',
    '/static/yuepao/高光巧.jpg'
  ]
})

// 购物车数量（从本地存储获取）
const cartCount = ref(0)

// 规格选择弹窗显示状态
const showSpecModal = ref(false)

// 获取购物车数量
const getCartCount = () => {
  try {
    const cartData = uni.getStorageSync('cart')
    if (cartData) {
      const cart = JSON.parse(cartData)
      cartCount.value = cart.reduce((total: number, item: any) => total + item.count, 0)
    }
  } catch (e) {
    console.error('获取购物车失败:', e)
  }
}

// 页面加载时获取购物车数量
getCartCount()

// 加入购物车（打开规格选择弹窗）
const addToCart = () => {
  showSpecModal.value = true
}

// 规格选择确认
const handleSpecConfirm = (productWithSpec: any) => {
  try {
    // 获取现有购物车数据
    let cart = []
    const cartData = uni.getStorageSync('cart')
    if (cartData) {
      cart = JSON.parse(cartData)
    }
    
    // 检查商品是否已在购物车中（相同商品相同规格）
    const existItem = cart.find((item: any) => 
      item.id === productWithSpec.id && item.selectedSpec === productWithSpec.selectedSpec
    )
    
    if (existItem) {
      existItem.count++
    } else {
      // 添加新商品到购物车
      cart.push({
        id: productWithSpec.id,
        name: productWithSpec.name,
        price: productWithSpec.price,
        image: productWithSpec.images[0],
        desc: `${productWithSpec.wearCycle} ${productWithSpec.brand} 规格:${productWithSpec.selectedSpec}`,
        tag: `${productWithSpec.discount}折`,
        selectedSpec: productWithSpec.selectedSpec,
        count: 1
      })
    }
    
    // 保存到本地存储
    uni.setStorageSync('cart', JSON.stringify(cart))
    
    // 更新购物车数量显示
    getCartCount()
    
    showSpecModal.value = false
    
    uni.showToast({
      title: '已加入购物车',
      icon: 'success'
    })
  } catch (e) {
    console.error('加入购物车失败:', e)
    uni.showToast({
      title: '加入购物车失败',
      icon: 'none'
    })
  }
}

// 跳转到购物车（点单页面）
const goToCart = () => {
  uni.redirectTo({
    url: '/pages/order/order'
  })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #F5F5F5;
  padding-bottom: 140rpx;
}

/* 商品轮播图 */
.product-swiper {
  width: 100%;
  height: 750rpx;
  background: #FFFFFF;
}

.swiper-img {
  width: 100%;
  height: 100%;
}

/* 商品信息 */
.product-info {
  background: #FFFFFF;
  margin-bottom: 20rpx;
}

/* 价格区域 */
.price-section {
  padding: 30rpx;
  border-bottom: 2rpx solid #F5F5F5;
}

.price-box {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  margin-bottom: 20rpx;
}

.current-price {
  font-size: 48rpx;
  font-weight: 700;
  color: #FF4D4F;
}

.sold-count {
  font-size: 26rpx;
  color: #999999;
}

.tag-box {
  display: flex;
  align-items: center;
  gap: 12rpx;
  flex-wrap: wrap;
}

.discount-tag {
  background: #FF4D4F;
  color: #FFFFFF;
  font-size: 22rpx;
  padding: 4rpx 12rpx;
  border-radius: 6rpx;
}

.activity-tag {
  background: #FFF5F5;
  color: #FF4D4F;
  font-size: 22rpx;
  padding: 4rpx 12rpx;
  border-radius: 6rpx;
  border: 2rpx solid #FFE4E4;
}

.more-tag {
  font-size: 22rpx;
  color: #FF4D4F;
}

/* 商品名称 */
.product-name {
  padding: 30rpx;
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
  line-height: 1.5;
  border-bottom: 2rpx solid #F5F5F5;
}

/* 送达信息 */
.delivery-info {
  padding: 30rpx;
  display: flex;
  align-items: center;
  gap: 16rpx;
  border-bottom: 2rpx solid #F5F5F5;
}

.delivery-label {
  font-size: 28rpx;
  color: #666666;
  width: 80rpx;
  flex-shrink: 0;
}

.delivery-text {
  flex: 1;
  font-size: 28rpx;
  color: #333333;
}

.free-delivery {
  font-size: 26rpx;
  color: #FF4D4F;
}

/* 服务信息 */
.service-info {
  padding: 30rpx;
  display: flex;
  align-items: center;
  gap: 16rpx;
}

.service-label {
  font-size: 28rpx;
  color: #666666;
  width: 80rpx;
  flex-shrink: 0;
}

.service-list {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 24rpx;
}

.service-item {
  display: flex;
  align-items: center;
  gap: 8rpx;
}

.service-icon {
  width: 28rpx;
  height: 28rpx;
}

.service-text {
  font-size: 28rpx;
  color: #333333;
}

.arrow-icon {
  width: 24rpx;
  height: 24rpx;
}

/* 商品详情 */
.detail-section {
  background: #FFFFFF;
  padding: 30rpx;
}

.detail-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 30rpx;
}

.detail-title {
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
}

.more-link {
  font-size: 26rpx;
  color: #999999;
}

.detail-table {
  background: #FAFAFA;
  border-radius: 12rpx;
  overflow: hidden;
  margin-bottom: 40rpx;
}

.detail-row {
  display: flex;
  padding: 24rpx 30rpx;
  border-bottom: 2rpx solid #F5F5F5;
}

.detail-row:last-child {
  border-bottom: none;
}

.detail-label {
  width: 280rpx;
  font-size: 26rpx;
  color: #999999;
  flex-shrink: 0;
}

.detail-value {
  flex: 1;
  font-size: 26rpx;
  color: #333333;
}

.detail-images {
  display: flex;
  flex-direction: column;
}

.detail-img {
  width: 100%;
  margin-bottom: 20rpx;
}

/* 底部操作栏 */
.bottom-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20rpx 30rpx;
  padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
  box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.08);
  z-index: 1000;
}

.left-actions {
  display: flex;
  gap: 40rpx;
}

.action-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8rpx;
}

.cart-icon-wrapper {
  position: relative;
  width: 44rpx;
  height: 44rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.action-icon {
  width: 44rpx;
  height: 44rpx;
}

.cart-badge {
  position: absolute;
  top: -8rpx;
  right: -8rpx;
  background: #FF4D4F;
  color: #FFFFFF;
  font-size: 18rpx;
  width: 32rpx;
  height: 32rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
}

.action-text {
  font-size: 20rpx;
  color: #666666;
}

.right-actions {
  display: flex;
  gap: 20rpx;
  flex: 1;
  justify-content: flex-end;
}

.add-cart-btn {
  background: #FF4D4F;
  padding: 20rpx 50rpx;
  border-radius: 40rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-text {
  font-size: 28rpx;
  color: #FFFFFF;
  font-weight: 600;
}
</style>

