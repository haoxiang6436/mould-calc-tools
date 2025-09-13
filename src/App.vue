<template>
  <div class="app">
    <Nav :navItems="navItems" :currentId="nowChecked" @update:currentId="updateCurrentTab" />
      <Transition name="fade" mode="out-in">
        <InclinedTopCalculator v-if="nowChecked === 1" />
        <TrigonometricCalc v-else-if="nowChecked === 2" />
      </Transition>
  </div>
</template>

<script setup>
import Nav from './components/nav.vue';

import InclinedTopCalculator from './components/InclinedTopCalculator.vue';
import TrigonometricCalc from './components/TrigonometricCalc.vue';
import { onKeyStroke, useStorage } from '@vueuse/core'

const nowChecked = useStorage('nowCheckedTab', 1)

// 定义导航数据
const navItems = [
  { id: 1, name: '斜顶计算' },
  { id: 2, name: '三角函数计算' }
]

// 更新当前选中的标签
const updateCurrentTab = (id) => {
  nowChecked.value = id
}

onKeyStroke(['`'], (e) => {
  if (e.key === '`') {
    if (nowChecked.value >= 2) {
      nowChecked.value = 1
    } else {
      nowChecked.value++
    }
  }
  e.preventDefault()
})
</script>

<style lang="scss" scoped>
.app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  width: 100vw;
  overflow: hidden;
  display: flex;
  flex-flow: column nowrap;
  // background-color: #ffffff;
  max-width: 500px;
  min-height: 400px;
  margin: 0 auto;
  margin-top: 60px;
  padding: 30px;
  // border-radius: 16px;
  // box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  interpolate-size: allow-keywords;
  transition: all 0.3s ease;
  height: fit-content;

  /* 下面我们会解释这些 class 是做什么的 */
  .fade-enter-active,
  .fade-leave-active {
    transition: all 0.2s ease;
  }

  .fade-enter-from,
  .fade-leave-to {
    opacity: 0;
    transform: scale(0.98);
  }
}
</style>