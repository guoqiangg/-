<template>
  <view class="page">
    <!-- 有地址列表 -->
    <view v-if="addressList.length > 0" class="address-list">
      <view class="address-item" v-for="(item, index) in addressList" :key="item.id">
        <view class="address-content" @tap="selectAddress(item)">
          <view class="address-header">
            <view class="user-info">
              <text class="name">{{ item.name }}</text>
              <text class="gender">{{ item.gender }}</text>
              <text class="phone">{{ item.phone }}</text>
            </view>
            <view v-if="item.isDefault" class="default-tag">默认</view>
          </view>
          <view class="address-detail">
            <view class="address-row">
              <image class="location-icon" src="/static/icons/location-gray.png" mode="aspectFit" />
              <text class="address-text">{{ item.address }} {{ item.doorNumber }}</text>
            </view>
          </view>
          <view v-if="item.tag" class="address-tag">
            <text class="tag-text">{{ item.tag }}</text>
          </view>
        </view>
        <view class="address-actions">
          <view class="action-item" @tap.stop="editAddress(item)">
            <image class="action-icon" src="/static/icons/edit-gray.png" mode="aspectFit" />
            <text class="action-text">编辑</text>
          </view>
          <view class="action-item" @tap.stop="deleteAddress(item.id)">
            <image class="action-icon" src="/static/icons/delete-gray.png" mode="aspectFit" />
            <text class="action-text">删除</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 空状态 -->
    <view v-else class="empty-state">
      <image class="empty-icon" src="/static/icons/address-empty.png" mode="aspectFit" />
      <text class="empty-text">您暂时没有地址哦~</text>
    </view>

    <!-- 底部新增按钮 -->
    <view class="bottom-bar">
      <view class="add-btn" @tap="showAddressModal">
        <text class="add-text">+ 新增收货地址</text>
      </view>
    </view>

    <!-- 新增/编辑地址弹窗 -->
    <view v-if="isShowModal" class="modal-mask" @tap="closeModal">
      <view class="modal-content" @tap.stop>
        <scroll-view class="form-scroll" scroll-y>
          <view class="form-item">
            <text class="form-label">联系人</text>
            <input 
              class="form-input" 
              v-model="formData.name" 
              placeholder="请填写收货人的姓名"
            />
            <text class="wechat-import" @tap="importFromWechat">微信导入</text>
          </view>

          <view class="form-item">
            <text class="form-label">性别</text>
            <view class="gender-group">
              <view 
                class="gender-item" 
                :class="{ active: formData.gender === '先生' }"
                @tap="formData.gender = '先生'"
              >
                <view class="radio" :class="{ checked: formData.gender === '先生' }"></view>
                <text class="gender-text">先生</text>
              </view>
              <view 
                class="gender-item" 
                :class="{ active: formData.gender === '女士' }"
                @tap="formData.gender = '女士'"
              >
                <view class="radio" :class="{ checked: formData.gender === '女士' }"></view>
                <text class="gender-text">女士</text>
              </view>
            </view>
          </view>

          <view class="form-item">
            <text class="form-label">手机号</text>
            <input 
              class="form-input" 
              v-model="formData.phone" 
              type="number"
              placeholder="请填写收货手机号码"
            />
            <text class="auto-fill" @tap="autoFillPhone">自动填写</text>
          </view>

          <view class="form-item" @tap="chooseAddress">
            <text class="form-label">收货地址</text>
            <view class="address-select">
              <text class="address-value" :class="{ placeholder: !formData.address }">
                {{ formData.address || '点击选择' }}
              </text>
              <image class="arrow-icon" src="/static/icons/arrow-right.png" mode="aspectFit" />
            </view>
          </view>

          <view class="form-item">
            <text class="form-label">门牌号</text>
            <input 
              class="form-input full-width" 
              v-model="formData.doorNumber" 
              placeholder="例如:A座8栋808室"
            />
          </view>

          <view class="form-item">
            <text class="form-label">标签</text>
            <view class="tag-group">
              <view 
                class="tag-item" 
                :class="{ active: formData.tag === '公司' }"
                @tap="formData.tag = '公司'"
              >
                <text class="tag-text">公司</text>
              </view>
              <view 
                class="tag-item" 
                :class="{ active: formData.tag === '家' }"
                @tap="formData.tag = '家'"
              >
                <text class="tag-text">家</text>
              </view>
              <view 
                class="tag-item" 
                :class="{ active: formData.tag === '学校' }"
                @tap="formData.tag = '学校'"
              >
                <text class="tag-text">学校</text>
              </view>
            </view>
          </view>

          <view class="form-item checkbox-item">
            <view class="checkbox-wrapper" @tap="formData.isDefault = !formData.isDefault">
              <view class="checkbox" :class="{ checked: formData.isDefault }">
                <image v-if="formData.isDefault" class="check-icon" src="/static/icons/check-white.png" mode="aspectFit" />
              </view>
              <text class="checkbox-label">设为默认地址</text>
            </view>
          </view>
        </scroll-view>

        <view class="modal-footer">
          <view class="save-btn" @tap="saveAddress">
            <text class="save-text">保存</text>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 地址列表
const addressList = ref<any[]>([])

// 弹窗显示
const isShowModal = ref(false)

// 表单数据
const formData = ref({
  id: '',
  name: '',
  gender: '先生',
  phone: '',
  address: '',
  doorNumber: '',
  tag: '公司',
  isDefault: false
})

// 当前编辑的地址ID
const editingId = ref('')

// 显示新增地址弹窗
const showAddressModal = () => {
  editingId.value = ''
  formData.value = {
    id: '',
    name: '',
    gender: '先生',
    phone: '',
    address: '',
    doorNumber: '',
    tag: '公司',
    isDefault: false
  }
  isShowModal.value = true
}

// 关闭弹窗
const closeModal = () => {
  isShowModal.value = false
}

// 编辑地址
const editAddress = (item: any) => {
  editingId.value = item.id
  formData.value = { ...item }
  isShowModal.value = true
}

// 删除地址
const deleteAddress = (id: string) => {
  uni.showModal({
    title: '提示',
    content: '确定要删除这个地址吗？',
    success: (res) => {
      if (res.confirm) {
        const index = addressList.value.findIndex(item => item.id === id)
        if (index > -1) {
          addressList.value.splice(index, 1)
          uni.showToast({
            title: '删除成功',
            icon: 'success'
          })
        }
      }
    }
  })
}

// 选择地址
const selectAddress = (item: any) => {
  // 如果是从其他页面跳转过来选择地址，则返回选中的地址
  const pages = getCurrentPages()
  if (pages.length > 1) {
    uni.navigateBack({
      success: () => {
        // 可以通过事件或其他方式传递选中的地址
      }
    })
  }
}

// 微信导入
const importFromWechat = () => {
  uni.showToast({
    title: '微信导入功能',
    icon: 'none'
  })
}

// 自动填写手机号
const autoFillPhone = () => {
  // 这里可以获取用户授权的手机号
  uni.showToast({
    title: '自动填写功能',
    icon: 'none'
  })
}

// 选择地址
const chooseAddress = () => {
  uni.chooseLocation({
    success: (res) => {
      formData.value.address = res.address + res.name
    }
  })
}

// 保存地址
const saveAddress = () => {
  // 验证必填项
  if (!formData.value.name) {
    uni.showToast({
      title: '请填写联系人',
      icon: 'none'
    })
    return
  }
  
  if (!formData.value.phone) {
    uni.showToast({
      title: '请填写手机号',
      icon: 'none'
    })
    return
  }
  
  if (!formData.value.address) {
    uni.showToast({
      title: '请选择收货地址',
      icon: 'none'
    })
    return
  }

  // 手机号验证
  const phoneReg = /^1[3-9]\d{9}$/
  if (!phoneReg.test(formData.value.phone)) {
    uni.showToast({
      title: '请填写正确的手机号',
      icon: 'none'
    })
    return
  }

  if (editingId.value) {
    // 编辑
    const index = addressList.value.findIndex(item => item.id === editingId.value)
    if (index > -1) {
      addressList.value[index] = { ...formData.value }
    }
    uni.showToast({
      title: '修改成功',
      icon: 'success'
    })
  } else {
    // 新增
    const newAddress = {
      ...formData.value,
      id: Date.now().toString()
    }
    
    // 如果设为默认，取消其他默认地址
    if (newAddress.isDefault) {
      addressList.value.forEach(item => {
        item.isDefault = false
      })
    }
    
    addressList.value.push(newAddress)
    uni.showToast({
      title: '添加成功',
      icon: 'success'
    })
  }

  closeModal()
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #F5F5F5;
  padding-bottom: 120rpx;
}

/* 地址列表 */
.address-list {
  padding: 20rpx;
}

.address-item {
  background: #FFFFFF;
  border-radius: 16rpx;
  margin-bottom: 20rpx;
  overflow: hidden;
}

.address-content {
  padding: 30rpx;
}

.address-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20rpx;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 16rpx;
}

.name {
  font-size: 32rpx;
  font-weight: 600;
  color: #333333;
}

.gender {
  font-size: 24rpx;
  color: #666666;
}

.phone {
  font-size: 28rpx;
  color: #333333;
}

.default-tag {
  background: #FF4D4F;
  color: #FFFFFF;
  font-size: 20rpx;
  padding: 4rpx 12rpx;
  border-radius: 8rpx;
}

.address-detail {
  margin-bottom: 16rpx;
}

.address-row {
  display: flex;
  align-items: flex-start;
  gap: 8rpx;
}

.location-icon {
  width: 28rpx;
  height: 28rpx;
  margin-top: 2rpx;
  flex-shrink: 0;
}

.address-text {
  font-size: 26rpx;
  color: #666666;
  line-height: 1.6;
  flex: 1;
}

.address-tag {
  display: inline-block;
}

.tag-text {
  font-size: 22rpx;
  color: #FF4D4F;
  background: #FFF1F0;
  padding: 4rpx 16rpx;
  border-radius: 8rpx;
}

.address-actions {
  display: flex;
  border-top: 2rpx solid #F5F5F5;
}

.action-item {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24rpx 0;
  gap: 8rpx;
}

.action-item:first-child {
  border-right: 2rpx solid #F5F5F5;
}

.action-icon {
  width: 32rpx;
  height: 32rpx;
}

.action-text {
  font-size: 26rpx;
  color: #666666;
}

/* 空状态 */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 200rpx 0;
}

.empty-icon {
  width: 240rpx;
  height: 240rpx;
  margin-bottom: 40rpx;
  opacity: 0.6;
}

.empty-text {
  font-size: 28rpx;
  color: #999999;
}

/* 底部按钮 */
.bottom-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 20rpx 20rpx;
  padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
  background: #FFFFFF;
  box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.05);
}

.add-btn {
  background: #FF4D4F;
  border-radius: 40rpx;
  height: 88rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.add-text {
  font-size: 32rpx;
  font-weight: 600;
  color: #FFFFFF;
  line-height: 1;
}

/* 弹窗 */
.modal-mask {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 1000;
  display: flex;
  align-items: flex-end;
}

.modal-content {
  width: 100%;
  max-height: 85vh;
  background: #FFFFFF;
  border-radius: 32rpx 32rpx 0 0;
  display: flex;
  flex-direction: column;
}

.form-scroll {
  flex: 1;
  padding: 40rpx 30rpx;
  width: 100%;
  box-sizing: border-box;
}

.form-item {
  margin-bottom: 40rpx;
  width: 100%;
  box-sizing: border-box;
  overflow: hidden;
}

.form-label {
  font-size: 28rpx;
  color: #333333;
  display: block;
  margin-bottom: 20rpx;
}

.form-input {
  width: 100%;
  height: 80rpx;
  background: #F5F5F5;
  border-radius: 12rpx;
  padding: 0 24rpx;
  font-size: 28rpx;
  color: #333333;
  box-sizing: border-box;
  display: block;
}

.form-input.full-width {
  width: 100%;
}

.wechat-import,
.auto-fill {
  font-size: 24rpx;
  color: #52C41A;
  margin-top: 12rpx;
  display: inline-block;
  border: 2rpx solid #52C41A;
  padding: 6rpx 20rpx;
  border-radius: 20rpx;
}

.auto-fill {
  color: #FF4D4F;
  border-color: #FF4D4F;
}

/* 性别选择 */
.gender-group {
  display: flex;
  gap: 40rpx;
  width: 100%;
  box-sizing: border-box;
}

.gender-item {
  display: flex;
  align-items: center;
  gap: 12rpx;
  flex-shrink: 0;
}

.radio {
  width: 36rpx;
  height: 36rpx;
  border: 4rpx solid #CCCCCC;
  border-radius: 50%;
  position: relative;
}

.radio.checked {
  border-color: #FF4D4F;
}

.radio.checked::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 18rpx;
  height: 18rpx;
  background: #FF4D4F;
  border-radius: 50%;
}

.gender-text {
  font-size: 28rpx;
  color: #333333;
}

/* 地址选择 */
.address-select {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 80rpx;
  background: #F5F5F5;
  border-radius: 12rpx;
  padding: 0 24rpx;
  width: 100%;
  box-sizing: border-box;
}

.address-value {
  font-size: 28rpx;
  color: #333333;
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.address-value.placeholder {
  color: #CCCCCC;
}

.arrow-icon {
  width: 24rpx;
  height: 24rpx;
}

/* 标签选择 */
.tag-group {
  display: flex;
  gap: 20rpx;
  width: 100%;
  box-sizing: border-box;
}

.tag-item {
  flex: 1;
  height: 68rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #F5F5F5;
  border-radius: 12rpx;
  border: 2rpx solid transparent;
  box-sizing: border-box;
  min-width: 0;
}

.tag-item.active {
  background: #FFF1F0;
  border-color: #FF4D4F;
}

.tag-item.active .tag-text {
  color: #FF4D4F;
}

.tag-item .tag-text {
  font-size: 26rpx;
  color: #666666;
  line-height: 1;
}

/* 复选框 */
.checkbox-item {
  margin-bottom: 0;
  width: 100%;
  box-sizing: border-box;
}

.checkbox-wrapper {
  display: flex;
  align-items: center;
  gap: 12rpx;
  width: 100%;
  box-sizing: border-box;
}

.checkbox {
  width: 36rpx;
  height: 36rpx;
  border: 4rpx solid #CCCCCC;
  border-radius: 8rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.checkbox.checked {
  background: #FF4D4F;
  border-color: #FF4D4F;
}

.check-icon {
  width: 20rpx;
  height: 20rpx;
}

.checkbox-label {
  font-size: 28rpx;
  color: #333333;
}

/* 弹窗底部 */
.modal-footer {
  padding: 20rpx 30rpx;
  padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
  border-top: 2rpx solid #F5F5F5;
  width: 100%;
  box-sizing: border-box;
}

.save-btn {
  background: #FF4D4F;
  border-radius: 40rpx;
  height: 88rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  box-sizing: border-box;
}

.save-text {
  font-size: 32rpx;
  font-weight: 600;
  color: #FFFFFF;
  line-height: 1;
}
</style>

