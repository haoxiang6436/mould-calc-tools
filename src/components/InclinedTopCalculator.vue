<template>
  <div class="inclined-top-calculator">
    <h1>斜顶脱模计算</h1>
    <div class="item" v-for="item in inputItems" :key="item.id">
      <label>{{ item.label }}</label>
      <input type="number" v-model="data[item.prop]" :placeholder="item.placeholder" @input="calculate"
        :disabled="nowChecked === item.id" :my-pro="String(item.id)" @keyup.esc="$event.target.blur()" />
      <input type="checkbox" @click="nowChecked = item.id; calculate()" :checked="nowChecked === item.id" tabindex="-1"
        :title="`自动计算${item.label}`">
    </div>
  </div>
</template>

<script setup>
import { tan, unit } from 'mathjs'
import { onMounted } from 'vue';
import { useStorage, onKeyStroke } from '@vueuse/core';

onKeyStroke(['q','Q', 'w','W', 'e','E'], (e) => {
  const key = e.key.toLowerCase()
  if (key === 'q') {
    nowChecked.value = 1
  } else if (key === 'w') {
    nowChecked.value = 2
  } else if (key === 'e') {
    nowChecked.value = 3
  }
  calculate()
})
onKeyStroke(['a','A', 'S','s'], (e) => {
  const key = e.key.toLowerCase()
  switch (nowChecked.value) {
    case 1:
      if (key === 'a') {
        document.querySelector(`input[my-pro="${2}"]`).focus()
      } else if (key === 's') {
        document.querySelector(`input[my-pro="${3}"]`).focus()
      }
      break;
    case 2:
      if (e.key === 'a') {
        document.querySelector(`input[my-pro="${1}"]`).focus()
      } else if (e.key === 's') {
        document.querySelector(`input[my-pro="${3}"]`).focus()
      }
      break;
    case 3:
      if (e.key === 'a') {
        document.querySelector(`input[my-pro="${1}"]`).focus()
      } else if (e.key === 's') {
        document.querySelector(`input[my-pro="${2}"]`).focus()
      }
      break;
  }
  e.preventDefault()
})
// 存储数据
const data = useStorage('mould-tools-data', {
  angle: 10,       // 斜顶角度
  demoldDistance: 0,// 脱模距离
  ejectHeight: 85  // 顶出高度
})

// 选择计算项
const nowChecked = useStorage('mould-tools-nowChecked', 2)

// 输入项配置，集中管理表单信息
const inputItems = [
  { id: 1, label: '斜顶角度(deg)', prop: 'angle', placeholder: '请输入斜顶角度' },
  { id: 2, label: '脱模距离(mm)', prop: 'demoldDistance', placeholder: '请输入脱模距离' },
  { id: 3, label: '顶出高度(mm)', prop: 'ejectHeight', placeholder: '请输入顶出高度' }
]

// 计算逻辑
const calculate = () => {
  // console.log(data.value.angle,data.value.demoldDistance,data.value.ejectHeight);

  // 检查必要的计算条件
  if ((nowChecked.value === 1 && (!data.value.demoldDistance || !data.value.ejectHeight)) ||
    (nowChecked.value === 2 && (!data.value.angle || !data.value.ejectHeight)) ||
    (nowChecked.value === 3 && (!data.value.angle || !data.value.demoldDistance))) {
    return;
  }
  // 根据选中项计算对应值
  switch (nowChecked.value) {
    case 1:
      data.value.angle = Math.atan(data.value.demoldDistance / data.value.ejectHeight) * (180 / Math.PI);
      break;
    case 2:
      data.value.demoldDistance = data.value.ejectHeight * tan(unit(data.value.angle, 'deg'));
      break;
    case 3:
      data.value.ejectHeight = data.value.demoldDistance / tan(unit(data.value.angle, 'deg'));
      break;
  }
}

// 初始化计算
onMounted(calculate);
</script>

<style lang="scss" scoped>
.inclined-top-calculator {
  padding: 20px;
  width: 100%;
  background-color: #ffffff;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);



  .item {
    margin-top: 10px;
    display: flex;
    align-items: center;
    gap: 10px;

    label {
      width: 120px;
      color: #666;
    }

    input[type="number"] {
      width: 200px;
      padding: 5px;
      border: 1px solid #ddd;
      border-radius: 4px;
    }

    input[type="checkbox"] {
      width: 15px;
      height: 15px;
      cursor: pointer;
    }
  }
}
</style>
