<template>
  <view class="spec-modal" v-if="visible" @tap="handleClose">
    <view class="modal-content" @tap.stop>
      <!-- 顶部商品信息 -->
      <view class="modal-header">
        <text class="product-title">{{ product.name }}</text>
        <view class="close-btn" @tap="handleClose">
          <text class="close-icon">✕</text>
        </view>
      </view>

      <!-- 规格选择 -->
      <view class="spec-section">
        <text class="spec-label">规格:</text>
        <view class="spec-options">
          <view 
            v-for="(spec, index) in specs" 
            :key="index"
            class="spec-btn"
            :class="selectedSpec === spec ? 'active' : ''"
            @tap="selectSpec(spec)"
          >
            <text class="spec-text">{{ spec }}</text>
          </view>
        </view>
      </view>

      <!-- 已选规格提示 -->
      <view class="selected-info">
        <text class="info-text">已选规格:{{ selectedSpec }}"亲，每盒度数相同，两个眼睛度数不同请拍2份"</text>
      </view>

      <!-- 底部操作栏 -->
      <view class="modal-footer">
        <view class="price-info">
          <text class="price-symbol">¥</text>
          <text class="price-value">{{ product.price }}</text>
        </view>
        <view class="add-to-cart-btn" @tap="handleAddToCart">
          <image class="cart-icon" src="/static/icons/cart-white.png" mode="aspectFit" />
          <text class="btn-text">加入购物车</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'

// Props
const props = defineProps({
  visible: {
    type: Boolean,
    default: false
  },
  product: {
    type: Object,
    default: () => ({})
  }
})

// Emits
const emit = defineEmits(['close', 'confirm'])

// 规格列表
const specs = ref([
  '0', '100', '125', '150', '175', '200',
  '225', '250', '275', '300', '325', '350',
  '375', '400', '425', '450', '475', '500'
])

// 选中的规格
const selectedSpec = ref('0')

// 监听弹窗显示，重置选中规格
watch(() => props.visible, (val) => {
  if (val) {
    selectedSpec.value = '0'
  }
})

// 选择规格
const selectSpec = (spec: string) => {
  selectedSpec.value = spec
}

// 关闭弹窗
const handleClose = () => {
  emit('close')
}

// 加入购物车
const handleAddToCart = () => {
  if (!selectedSpec.value) {
    uni.showToast({
      title: '请选择规格',
      icon: 'none'
    })
    return
  }
  
  emit('confirm', {
    ...props.product,
    selectedSpec: selectedSpec.value
  })
}
</script>

<style scoped>
.spec-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 9999;
  display: flex;
  align-items: flex-end;
}

.modal-content {
  width: 100%;
  background: #FFFFFF;
  border-radius: 32rpx 32rpx 0 0;
  padding-bottom: calc(env(safe-area-inset-bottom));
  max-height: 80vh;
  display: flex;
  flex-direction: column;
}

/* 顶部 */
.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 30rpx;
  border-bottom: 2rpx solid #F5F5F5;
}

.product-title {
  flex: 1;
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  margin-right: 20rpx;
}

.close-btn {
  width: 48rpx;
  height: 48rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.close-icon {
  font-size: 40rpx;
  color: #999999;
  line-height: 1;
}

/* 规格选择 */
.spec-section {
  padding: 30rpx;
  flex: 1;
  overflow-y: auto;
}

.spec-label {
  font-size: 28rpx;
  font-weight: 600;
  color: #333333;
  display: block;
  margin-bottom: 24rpx;
}

.spec-options {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20rpx;
}

.spec-btn {
  background: #FFFFFF;
  border: 2rpx solid #E5E5E5;
  border-radius: 60rpx;
  padding: 20rpx 0;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}

.spec-btn.active {
  background: #FFD700;
  border-color: #FFD700;
}

.spec-text {
  font-size: 28rpx;
  color: #333333;
}

/* 已选信息 */
.selected-info {
  padding: 20rpx 30rpx;
  background: #F5F5F5;
}

.info-text {
  font-size: 24rpx;
  color: #666666;
  line-height: 1.5;
}

/* 底部操作栏 */
.modal-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20rpx 30rpx;
  background: #FFFFFF;
  box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.06);
}

.price-info {
  display: flex;
  align-items: baseline;
}

.price-symbol {
  font-size: 32rpx;
  color: #FF4D4F;
  font-weight: 600;
}

.price-value {
  font-size: 48rpx;
  color: #FF4D4F;
  font-weight: 700;
}

.add-to-cart-btn {
  background: #FFD700;
  padding: 20rpx 40rpx;
  border-radius: 40rpx;
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.cart-icon {
  width: 36rpx;
  height: 36rpx;
}

.btn-text {
  font-size: 28rpx;
  color: #333333;
  font-weight: 600;
}
</style>

