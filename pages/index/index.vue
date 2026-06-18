<template>
  <view class="page">
    <!-- tab平铺导航 -->
    <view class="tab-bar">
      <view
        v-for="(tab, index) in tabs"
        :key="index"
        class="tab-item"
        :class="{ active: currentTab === index }"
        @click="currentTab = index"
      >
        {{ tab }}
      </view>
    </view>
    
    <!-- 新闻列表 -->
    <view class="list">
      <view v-for="(item, index) in filteredList" :key="item.id" class="card">
        <image class="cover" :src="item.cover" mode="aspectFill"></image>
        <view class="info">
          <text class="title">{{ item.title }}</text>
          <view class="meta">
            <text class="meta-text">{{ item.source }}</text>
            <text class="meta-text">评论 {{ item.commentCount }}</text>
            <text class="meta-text">{{ item.time }}</text>
          </view>
        </view>
        <text class="close" @click.stop="removeItem(index)">×</text>
      </view>
    
      <!-- 空数据占位 -->
      <view v-if="filteredList.length === 0" class="empty">
        <text>暂无内容</text>
      </view>
    </view>
  </view>
</template>

<script>
import { tabs, newsList } from "../../data/news";

export default {
  data() {
    return {
      tabs,
      list: [...newsList],
      currentTab: 0,          // 默认选中第一个（最新）
    };
  },
  computed: {
    filteredList() {
      if (this.currentTab === 0) return this.list;
      const category = this.tabs[this.currentTab];
      return this.list.filter((item) => item.category === category);
    },
  },
  methods: {
    removeItem(index) {
      // 删除操作：根据当前过滤列表找到原始数据中的 id 然后删除
      const target = this.filteredList[index];
      const i = this.list.findIndex((item) => item.id === target.id);
      if (i !== -1) this.list.splice(i, 1);
    },
  },
};
</script>

<style>
/* 样式保持你原有的不变，此处略（和你的原文件一致） */
/* 但为了完整性，我把你的样式也放上，你可以直接复制替换 */
.page {
  background-color: #f5f5f5;
}

.tab-bar {
  display: flex;
  align-items: stretch;
  background-color: #ffffff;
  border-bottom: 1rpx solid #eeeeee;
  flex-shrink: 0;
}

.tab-item {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 88rpx;
  font-size: 28rpx;
  color: #666666;
  border-bottom: 4rpx solid transparent;
  box-sizing: border-box;
}

.tab-item.active {
  color: #4A90D9;
  border-bottom-color: #4A90D9;
  font-weight: bold;
}

.card {
  display: flex;
  align-items: center;
  background-color: #ffffff;
  margin: 16rpx 24rpx;
  border-radius: 12rpx;
  padding: 18rpx;
  position: relative;
}

.cover {
  width: 200rpx;
  height: 140rpx;
  border-radius: 8rpx;
  flex-shrink: 0;
}

.info {
  flex: 1;
  padding: 0 20rpx;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 140rpx;
}

.title {
  font-size: 28rpx;
  color: #333333;
  line-height: 1.5;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.meta {
  display: flex;
  gap: 16rpx;
}

.meta-text {
  font-size: 22rpx;
  color: #999999;
}

.close {
  position: absolute;
  top: 12rpx;
  right: 0;
  font-size: 36rpx;
  color: #cccccc;
  line-height: 1;
}

.empty {
  text-align: center;
  padding: 100rpx 0;
  color: #cccccc;
  font-size: 28rpx;
}
</style>