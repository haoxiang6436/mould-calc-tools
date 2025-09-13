<template>
  <div class="TrigonometricCalc">
    <h1>三角函数计算</h1>
    <TriangleCanvas />

    <div class="checkedBox">
      <div class="checkedBoxItem">
        <label for="sin">SinA=a/c</label>
        <input type="radio" name="checkedModule" id="sin" @change="nowChecked = 'sin'" :checked="nowChecked === 'sin'">
      </div>
      <div class="checkedBoxItem">
        <label for="cos">CosA=b/c</label>
        <input type="radio" name="checkedModule" id="cos" @change="nowChecked = 'cos'" :checked="nowChecked === 'cos'">
      </div>
      <div class="checkedBoxItem">
        <label for="tan">TanA=a/b</label>
        <input type="radio" name="checkedModule" id="tan" @change="nowChecked = 'tan'" :checked="nowChecked === 'tan'">
      </div>
    </div>
    <div class="inputBox">
      <div class="inputBoxItem" v-for="(item, index) in listItemJS" :key="item.id" v-show="!(item.dis === nowChecked)">
        <label :for="item.id">{{ item.label }}</label>
        <input type="number" v-model="CalcData[index]" :placeholder="item.placeholder" @input="calculate"
          :disabled="nowCheckedModule === index" :my-pro="String(item.id)" @keyup.esc="$event.target.blur()"
          @keyup="(e) => e.key !== 'Escape'" />
        <input type="checkbox" @click="nowCheckedModule = index;" :checked="nowCheckedModule === index" tabindex="-1"
          :title="`自动计算${item.label}`">
      </div>
    </div>
  </div>
</template>

<script setup>
import TriangleCanvas from './TriangleCanvas.vue'
import { useStorage } from '@vueuse/core'
import { ref, onMounted, computed } from 'vue'
import { sin, cos, tan, unit } from 'mathjs'
const nowChecked = useStorage('TrigonometricCalc-nowChecked', 'sin')
const nowCheckedModule = useStorage('TrigonometricCalc-nowCheckedModule', 1)
const CalcData = useStorage('TrigonometricCalc-CalcData', [0, 0, 0])
// const data = ref({
//   Deg: 0,
//   a: 0,
//   b: 0,
//   c: 0
// })
const calculate = () => {
  switch (nowChecked.value) {
    case 'sin':
      switch (nowCheckedModule.value) {
        case 0:
          CalcData.value[0] = unit(Math.asin(CalcData.value[1] / CalcData.value[2]), 'rad').toNumber('deg') || 0
          break;
        case 1:
          CalcData.value[1] = sin(unit(CalcData.value[0], 'deg')) * CalcData.value[2] || 0
          break;
        case 2:
          CalcData.value[2] = sin(unit(CalcData.value[0], 'deg')) * CalcData.value[1] || 0
          break;
      }
      break;
    case 'cos':
      switch (nowCheckedModule.value) {
        case 0:
          CalcData.value[0] = unit(Math.acos(CalcData.value[1] / CalcData.value[2]), 'rad').toNumber('deg') || 0
          break;
        case 1:
          CalcData.value[1] = cos(unit(CalcData.value[0], 'deg')) * CalcData.value[2] || 0
          break;
        case 2:
          CalcData.value[2] = cos(unit(CalcData.value[0], 'deg')) * CalcData.value[1] || 0
          break;
      }
      break;
    case 'tan':
      switch (nowCheckedModule.value) {
        case 0:
          CalcData.value[0] = unit(Math.atan(CalcData.value[1] / CalcData.value[2]), 'rad').toNumber('deg') || 0
          break;
        case 1:
          CalcData.value[1] = tan(unit(CalcData.value[0], 'deg')) * CalcData.value[2] || 0
          break;
        case 2:
          CalcData.value[2] = tan(unit(CalcData.value[0], 'deg')) * CalcData.value[1] || 0
          break;
      }
      break;
  }
}
const inputItems = [
  {
    id: 1,
    label: '角度A',
    placeholder: '请输入角度A',
    dis: ''
  },
  {
    id: 2,
    label: '对边a',
    placeholder: '请输入边长a',
    dis: 'cos'
  },
  {
    id: 2,
    label: '邻边b',
    placeholder: '请输入边长b',
    dis: 'sin'
  },
  {
    id: 3,
    label: '斜边c',
    placeholder: '请输入边长c',
    dis: 'tan'
  }
]

const listItemJS = computed(() => {
  return inputItems.filter(item => item.dis !== nowChecked.value)
})

onMounted(() => {
  calculate()
})
</script>

<style lang="scss" scoped>
.TrigonometricCalc {
  padding: 20px;
  width: 100%;
  display: flex;
  flex-flow: column nowrap;
  gap: 15px;
  background-color: #ffffff;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);

  .checkedBox {
    display: flex;

    .checkedBoxItem {
      margin-right: 15px;
      display: flex;
      align-items: center;

      label {
        margin-right: 5px;
      }
    }
  }

  .inputBox {
    display: flex;
    flex-flow: column nowrap;

    .inputBoxItem {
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
}
</style>