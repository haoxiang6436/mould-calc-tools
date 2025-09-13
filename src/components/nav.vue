<template>
  <div class="container">
    <div class="tabs" ref="tabsElement">
      <!-- 滑动条背景，应该在最底层 -->
      <span class="glider" :style="gliderStyle"></span>

      <!-- 合并输入框和标签的循环 -->
      <template v-for="item in navItems" :key="item.id">
        <input type="radio" :id="`radio-${item.id}`" name="tabs" :checked="item.id === currentId"
          @change="handleTabChange(item.id)" class="tab-radio" />
        <label class="tab" :for="`radio-${item.id}`" ref="tabRefs[item.id]">
          {{ item.name }}
        </label>
      </template>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, computed, nextTick } from 'vue'

// 定义组件接收的props
const props = defineProps({
  navItems: {
    type: Array,
    required: true,
    default: () => [],
    validator: (value) => {
      return value.every(item => item.hasOwnProperty('id') && item.hasOwnProperty('name'))
    }
  },
  currentId: {
    type: [Number, String],
    required: true
  },
  // 激活文本颜色
  activeTextColor: {
    type: String,
    default: '#4361ee'
  },
  // 动画持续时间
  animationDuration: {
    type: String,
    default: '300ms'
  }
})

// 定义组件发出的事件
const emit = defineEmits(['update:currentId', 'tabChange'])

// 存储元素引用
const tabsElement = ref(null)
const tabRefs = ref({})

// 处理标签切换
const handleTabChange = (id) => {
  emit('update:currentId', id)
  emit('tabChange', id)
}

// 计算滑动条样式
const gliderStyle = computed(() => {
  const activeTab = tabRefs.value[props.currentId]
  if (!activeTab || !tabsElement.value) return {}

  // 获取位置和尺寸信息
  const tabRect = activeTab.getBoundingClientRect()
  const containerRect = tabsElement.value.getBoundingClientRect()

  return {
    transform: `translateX(${tabRect.left - containerRect.left}px)`,
    width: `${tabRect.width}px`,
    height: `${tabRect.height}px`,
    backgroundColor: 'white',
    borderRadius: '10px',
    boxShadow: '0 4px 12px rgba(0, 0, 0, 0.1)',
    transition: `all ${props.animationDuration} ease`
  }
})

// 监听变化，确保滑动条位置正确
watch([() => props.currentId, () => props.navItems], () => {
  nextTick(() => {
    // 强制重新计算
    gliderStyle.value
  })
}, { deep: true })

// 初始渲染时确保滑动条位置正确
watch(tabsElement, () => {
  nextTick(() => {
    gliderStyle.value
  })
})
</script>

<style lang="scss" scoped>
.container {
  width: 100%;
  padding: 0;
  margin-bottom: 20px;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.tabs {
  display: flex;
  position: relative;
  background-color: #f8f9fa;
  border-radius: 12px;
  padding: 6px;
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.05);

  /* 标签样式 */
  .tab {
    position: relative;
    z-index: 2;
    padding: 12px;
    border-radius: 10px;
    cursor: pointer;
    text-align: center;
    font-weight: 600;
    color: #495057;
    transition: all 0.3s ease;
    flex: 1;
    margin-right: 12px;

    &:last-child {
      margin-right: 0;
    }
  }
}

/* 滑动条样式 */
.glider {
  position: absolute;
  z-index: 1;
  will-change: transform, width, height;
}

/* 隐藏原生radio按钮 */
.tab-radio {
  display: none;
}



/* 选中状态样式 */
.tab-radio:checked+.tab {
  color: v-bind(activeTextColor);
  background-color: #ffffff;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

/* 悬停效果 */
.tab:hover {
  color: v-bind(activeTextColor);
  background-color: #ffffff;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

/* 响应式调整 */
@media (max-width: 600px) {
  .tab {
    padding: 10px 16px;
    font-size: 14px;
  }
}
</style>
