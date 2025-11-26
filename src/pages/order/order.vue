<template>
  <view class="page">
    <!-- 顶部选项卡 -->
    <view class="tabs">
      <view class="tabs-container">
        <!-- 右侧按钮组 -->
        <view class="right-section">
          <view class="tabs-btns">
            <view 
              class="tab-btn" 
              :class="orderType === 'pickup' ? 'active' : ''"
              @tap="switchType('pickup')"
            >
              <text class="tab-text">点餐</text>
            </view>
            <view 
              class="tab-btn" 
              :class="orderType === 'delivery' ? 'active' : ''"
              @tap="switchType('delivery')"
            >
              <text class="tab-text">外卖</text>
            </view>
          </view>
        </view>
      </view>
    </view>

    <!-- 搜索框 -->
    <view class="search-bar">
      <view class="search-input">
        <view class="search-icon-placeholder"></view>
        <input 
          class="search-text" 
          type="text" 
          placeholder="搜索店内商品"
          placeholder-class="search-placeholder"
        />
      </view>
    </view>

    <!-- 主体内容区 -->
    <view class="main-content">
      <!-- 左侧分类 -->
      <scroll-view class="category-sidebar" scroll-y>
        <view 
          v-for="(cat, index) in categories" 
          :key="index"
          class="category-item"
          :class="currentCategory === index ? 'active' : ''"
          @tap="selectCategory(index)"
        >
          <text class="category-name">{{ cat.name }}</text>
        </view>
      </scroll-view>

      <!-- 右侧商品列表 -->
      <scroll-view class="product-list" scroll-y>
        <view class="product-section">
          <view 
            v-for="(product, index) in currentProducts" 
            :key="index"
            class="product-card"
          >
            <view class="product-img-placeholder"></view>
            <view class="product-info">
              <text class="product-name">{{ product.name }}</text>
              <text class="product-desc">{{ product.desc }}</text>
              <view class="product-footer">
                <view class="price-box">
                  <text class="price">¥{{ product.price }}</text>
                  <text v-if="product.tag" class="tag">{{ product.tag }}</text>
                </view>
                <view class="add-btn" @tap.stop="addToCart(product)">
                  <text class="add-icon">+</text>
                </view>
              </view>
            </view>
          </view>
        </view>
      </scroll-view>
    </view>

    <!-- 购物车 -->
    <view class="cart-bar" v-if="cartCount > 0">
      <view class="cart-info" @tap="showCartModal = true">
        <view class="cart-icon-box">
          <view class="cart-icon-placeholder"></view>
          <text class="cart-count">{{ cartCount }}</text>
        </view>
        <view class="cart-price">
          <text class="total-price">¥{{ totalPrice }}</text>
          <text class="delivery-tip" v-if="orderType === 'delivery'">预估配送费¥3元</text>
          <text class="delivery-tip" v-else>到店点餐</text>
        </view>
      </view>
      <view class="checkout-btn" @tap="checkout">
        <text class="checkout-text">去结算</text>
      </view>
    </view>

    <!-- 购物车弹窗 -->
    <view class="cart-modal" v-if="showCartModal" @tap="showCartModal = false">
      <view class="cart-modal-content" @tap.stop>
        <!-- 会员提示 -->
        <view class="member-tip">
          <text class="tip-text">加入商家会员本单可再省5元</text>
          <text class="tip-btn">加入会员</text>
        </view>

        <!-- 购物车标题 -->
        <view class="cart-header">
          <text class="cart-title">购物车（共{{ cartCount }}件商品）</text>
          <view class="clear-cart" @tap="clearCart">
            <view class="clear-icon-placeholder"></view>
            <text class="clear-text">清空购物车</text>
          </view>
        </view>

        <!-- 购物车商品列表 -->
        <scroll-view class="cart-list" scroll-y>
          <view 
            v-for="(item, index) in cart" 
            :key="item.id"
            class="cart-item"
          >
            <view class="item-img-placeholder"></view>
            <view class="item-info">
              <text class="item-name">{{ item.name }}</text>
              <text class="item-desc">{{ item.desc }}</text>
              <view class="item-footer">
                <view class="item-price-box">
                  <text class="item-price">¥{{ item.price }}</text>
                  <text v-if="item.tag" class="item-tag">{{ item.tag }}</text>
                </view>
                <view class="item-controls">
                  <view class="control-btn minus" @tap="decreaseItem(index)">
                    <text class="control-icon">-</text>
                  </view>
                  <text class="item-count">{{ item.count }}</text>
                  <view class="control-btn plus" @tap="increaseItem(index)">
                    <text class="control-icon">+</text>
                  </view>
                </view>
              </view>
            </view>
          </view>
        </scroll-view>
      </view>
    </view>


    <!-- 规格选择弹窗 -->
    <SpecModal 
      :visible="showSpecModal" 
      :product="currentProduct"
      @close="showSpecModal = false"
      @confirm="handleSpecConfirm"
    />

    <!-- 底部导航栏 -->
    <TabBar />
  </view>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import TabBar from '@/components/TabBar/TabBar.vue'
import SpecModal from '@/components/SpecModal/SpecModal.vue'

// 订单类型：自取/配送
const orderType = ref('pickup')

// 购物车弹窗显示状态
const showCartModal = ref(false)

// 规格选择弹窗显示状态
const showSpecModal = ref(false)

// 当前选择的商品
const currentProduct = ref<any>({})

// 当前选中分类
const currentCategory = ref(0)

// 分类列表
const categories = ref([
  { name: '推荐', key: 'recommend' },
  { name: '活动', key: 'activity' },
  { name: '进店福利', key: 'welfare' },
  { name: '限时特惠', key: 'double11' },
  { name: '主食', key: 'large' },
  { name: '小食', key: 'daily' },
  { name: '汤品', key: 'clear' },
  { name: '甜品', key: 'halfyear' },
  { name: '套餐', key: 'monthly' },
  { name: '饮品', key: 'care' }
])

// 商品列表（模拟数据）
const products = ref([
  // 推荐分类
  {
    id: 1,
    name: '【招牌推荐】番茄鸡蛋汤',
    desc: '2.97折',
    price: 17.8,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 2,
    name: '【限时特价】可乐/雪碧',
    desc: '新客专享1.21折...',
    price: 11.9,
    vipPrice: null,
    tag: '新客专享',
    image: '',
    category: 0
  },
  {
    id: 3,
    name: '【经典美味】宫保鸡丁盖饭',
    desc: '2.91折',
    price: 27.6,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 4,
    name: '【人气爆款】红烧肉套餐',
    desc: '新客专享2.32折...',
    price: 35,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 5,
    name: '【招牌主食】鱼香肉丝盖饭',
    desc: '5.14折',
    price: 36,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 6,
    name: '【经典小食】香酥鸡排',
    desc: '4.5折',
    price: 36,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 7,
    name: '【热销主食】麻婆豆腐盖饭',
    desc: '5.14折',
    price: 36,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 8,
    name: '【人气小食】黄金鸡翅（6只）',
    desc: '5.14折',
    price: 36,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 9,
    name: '【招牌主食】回锅肉盖饭',
    desc: '5.14折',
    price: 36,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 10,
    name: '【超值套餐】双人经典套餐',
    desc: '4.2折',
    price: 63,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 11,
    name: '【热销套餐】家庭欢乐套餐',
    desc: '4.2折',
    price: 63,
    vipPrice: null,
    image: '',
    category: 0
  },
  {
    id: 12,
    name: '【招牌套餐】情侣甜蜜套餐',
    desc: '4.2折',
    price: 63,
    vipPrice: null,
    image: '',
    category: 0
  }
])

// 购物车
const cart = ref<any[]>([])

// 当前分类的商品
const currentProducts = computed(() => {
  return products.value.filter(p => p.category === currentCategory.value)
})

// 购物车数量
const cartCount = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.count, 0)
})

// 总价
const totalPrice = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.price * item.count, 0).toFixed(2)
})

// 切换订单类型
const switchType = (type: string) => {
  orderType.value = type
}

// 选择分类
const selectCategory = (index: number) => {
  currentCategory.value = index
}


// 添加到购物车（打开规格选择弹窗）
const addToCart = (product: any) => {
  currentProduct.value = product
  showSpecModal.value = true
}

// 规格选择确认
const handleSpecConfirm = (productWithSpec: any) => {
  const existItem = cart.value.find(item => 
    item.id === productWithSpec.id && item.selectedSpec === productWithSpec.selectedSpec
  )
  
  if (existItem) {
    existItem.count++
  } else {
    cart.value.push({
      ...productWithSpec,
      count: 1,
      desc: `${productWithSpec.desc} 规格:${productWithSpec.selectedSpec}`
    })
  }
  
  showSpecModal.value = false
  
  uni.showToast({
    title: '已加入购物车',
    icon: 'success',
    duration: 1000
  })
}

// 增加商品数量
const increaseItem = (index: number) => {
  cart.value[index].count++
}

// 减少商品数量
const decreaseItem = (index: number) => {
  if (cart.value[index].count > 1) {
    cart.value[index].count--
  } else {
    cart.value.splice(index, 1)
    if (cart.value.length === 0) {
      showCartModal.value = false
    }
  }
}

// 清空购物车
const clearCart = () => {
  uni.showModal({
    title: '提示',
    content: '确定要清空购物车吗？',
    success: (res) => {
      if (res.confirm) {
        cart.value = []
        showCartModal.value = false
        uni.showToast({
          title: '已清空',
          icon: 'success'
        })
      }
    }
  })
}

// 结算
const checkout = () => {
  uni.showToast({
    title: '去结算',
    icon: 'none'
  })
}
</script>

<style scoped>
.page {
  height: 100vh;
  background-color: #F5F5F5;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  padding-bottom: 100rpx;
  box-sizing: border-box;
}

/* 顶部选项卡 */
.tabs {
  background: #FFFFFF;
  padding: 16rpx 20rpx;
}

.tabs-container {
  display: flex;
  align-items: center;
  justify-content: flex-end;
}

/* 右侧区域 */
.right-section {
  display: flex;
  align-items: center;
}

/* 右侧按钮组 */
.tabs-btns {
  display: flex;
  gap: 16rpx;
}

.tab-btn {
  width: 90rpx;
  height: 44rpx;
  background: #FFFFFF;
  border: 2rpx solid #E5E5E5;
  border-radius: 22rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}

.tab-btn.active {
  background: #000000;
  border-color: #000000;
}

.tab-text {
  font-size: 26rpx;
  color: #333333;
}

.tab-btn.active .tab-text {
  color: #FFFFFF;
  font-weight: 500;
}

/* 搜索框 */
.search-bar {
  background: #FFFFFF;
  padding: 16rpx 30rpx;
  flex-shrink: 0;
}

.search-input {
  background: #F5F5F5;
  border-radius: 40rpx;
  padding: 16rpx 24rpx;
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.search-icon-placeholder {
  width: 32rpx;
  height: 32rpx;
  background: #E5E5E5;
  border-radius: 50%;
  flex-shrink: 0;
}

.search-text {
  flex: 1;
  font-size: 28rpx;
  color: #333333;
}

.search-placeholder {
  color: #CCCCCC;
  font-size: 28rpx;
}

/* 主体内容 */
.main-content {
  flex: 1;
  display: flex;
  overflow: hidden;
  height: 0;
}

/* 左侧分类 */
.category-sidebar {
  width: 180rpx;
  background: #F5F5F5;
  height: 100%;
}

.category-item {
  height: 100rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #F5F5F5;
  position: relative;
}

.category-item.active {
  background: #FFFFFF;
}

.category-item.active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 6rpx;
  height: 40rpx;
  background: #000000;
  border-radius: 0 3rpx 3rpx 0;
}

.category-name {
  font-size: 28rpx;
  color: #666666;
}

.category-item.active .category-name {
  font-weight: 600;
  color: #000000;
}

/* 右侧商品列表 */
.product-list {
  flex: 1;
  background: #FFFFFF;
  height: 100%;
}

.product-section {
  padding: 20rpx;
}

.product-card {
  display: flex;
  background: #FFFFFF;
  border-radius: 16rpx;
  padding: 20rpx;
  margin-bottom: 20rpx;
  box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.06);
}

.product-img-placeholder {
  width: 180rpx;
  height: 180rpx;
  border-radius: 12rpx;
  background: #E5E5E5;
  flex-shrink: 0;
}

.product-info {
  flex: 1;
  margin-left: 20rpx;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.product-name {
  font-size: 26rpx;
  font-weight: 500;
  color: #333333;
  margin-bottom: 10rpx;
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  line-height: 1.4;
}

.product-desc {
  font-size: 24rpx;
  color: #999999;
  margin-bottom: 10rpx;
}

.product-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.price-box {
  display: flex;
  flex-direction: column;
}

.price {
  font-size: 32rpx;
  font-weight: 600;
  color: #FF4D4F;
}

.tag {
  font-size: 22rpx;
  color: #FF4D4F;
  margin-top: 4rpx;
}

.add-btn {
  width: 60rpx;
  height: 60rpx;
  background: #FF4D4F;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.add-icon {
  font-size: 40rpx;
  color: #FFFFFF;
  line-height: 1;
}

/* 购物车栏 */
.cart-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: 100rpx;
  background: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 30rpx;
  box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.08);
  z-index: 1000;
  padding-bottom: calc(0rpx + env(safe-area-inset-bottom));
}

.cart-info {
  display: flex;
  align-items: center;
}

.cart-icon-box {
  width: 70rpx;
  height: 70rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  margin-right: 20rpx;
}

.cart-icon-placeholder {
  width: 50rpx;
  height: 50rpx;
  background: #E5E5E5;
  border-radius: 50%;
}

.cart-count {
  position: absolute;
  top: -10rpx;
  right: -10rpx;
  background: #FF4D4F;
  color: #FFFFFF;
  font-size: 20rpx;
  width: 36rpx;
  height: 36rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.cart-price {
  display: flex;
  flex-direction: column;
  gap: 4rpx;
}

.total-price {
  font-size: 36rpx;
  font-weight: 600;
  color: #FF4D4F;
}

.delivery-tip {
  font-size: 20rpx;
  color: #999999;
}

.checkout-btn {
  background: #FF4D4F;
  padding: 16rpx 48rpx;
  border-radius: 40rpx;
}

.checkout-text {
  font-size: 28rpx;
  color: #FFFFFF;
  font-weight: 500;
}

/* 购物车弹窗 */
.cart-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 999;
  pointer-events: none;
}

.cart-modal-content {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 100rpx;
  max-height: 60vh;
  background: #F5F5F5;
  border-radius: 32rpx 32rpx 0 0;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  pointer-events: auto;
  box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.1);
  z-index: 999;
}

.cart-modal::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 100rpx;
  background: rgba(0, 0, 0, 0.5);
  pointer-events: auto;
  z-index: 999;
}

/* 会员提示 */
.member-tip {
  background: linear-gradient(135deg, #FFE8D1 0%, #FFF5E8 100%);
  padding: 24rpx 30rpx;
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.tip-text {
  flex: 1;
  font-size: 26rpx;
  color: #8B4513;
}

.tip-btn {
  font-size: 26rpx;
  color: #8B4513;
  font-weight: 500;
}

/* 购物车标题 */
.cart-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 18rpx 30rpx;
  background: #F5F5F5;
}

.cart-title {
  font-size: 28rpx;
  font-weight: 600;
  color: #000000;
}

.clear-cart {
  display: flex;
  align-items: center;
  gap: 8rpx;
}

.clear-icon-placeholder {
  width: 28rpx;
  height: 28rpx;
  background: #E5E5E5;
  border-radius: 4rpx;
}

.clear-text {
  font-size: 26rpx;
  color: #999999;
}

/* 购物车列表 */
.cart-list {
  flex: 1;
  padding: 0px 30rpx 60rpx;
  overflow-y: auto;
  width: 100%;
  box-sizing: border-box;
}

.cart-item {
  display: flex;
  background: #FFFFFF;
  border-radius: 16rpx;
  padding: 20rpx;
  margin-bottom: 20rpx;
  overflow: hidden;
  width: 100%;
  box-sizing: border-box;
}

.item-img-placeholder {
  width: 160rpx;
  height: 160rpx;
  border-radius: 12rpx;
  background: #E5E5E5;
  flex-shrink: 0;
}

.item-info {
  flex: 1;
  margin-left: 20rpx;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-width: 0;
  overflow: hidden;
}

.item-name {
  font-size: 28rpx;
  font-weight: 500;
  color: #333333;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.item-desc {
  font-size: 22rpx;
  color: #999999;
  margin-top: 8rpx;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.item-footer {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-top: 10rpx;
  width: 100%;
}

.item-price-box {
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
}

.item-price {
  font-size: 28rpx;
  font-weight: 600;
  color: #FF4D4F;
}

.item-tag {
  font-size: 20rpx;
  color: #FF4D4F;
  margin-top: 4rpx;
}

.item-controls {
  display: flex;
  align-items: center;
  gap: 20rpx;
  flex-shrink: 0;
}

.control-btn {
  width: 48rpx;
  height: 48rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.control-btn.minus {
  background: #F5F5F5;
  border: 2rpx solid #E5E5E5;
}

.control-btn.plus {
  background: #FFD700;
}

.control-icon {
  font-size: 32rpx;
  color: #333333;
  line-height: 1;
}

.item-count {
  font-size: 28rpx;
  color: #333333;
  min-width: 40rpx;
  text-align: center;
}
</style>

