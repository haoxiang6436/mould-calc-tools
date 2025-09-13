<template>
  <div>
    <!-- 画布容器，设置宽高 -->
    <canvas ref="triangleCanvas" width="400" height="300"></canvas>
  </div>
</template>

<script>
export default {
  mounted() {
    this.drawTriangle();
  },
  methods: {
    drawTriangle() {
      // 获取 Canvas 元素和绘图上下文
      const canvas = this.$refs.triangleCanvas;
      const ctx = canvas.getContext('2d');

      // 绘制直角三角形
      ctx.beginPath();
      // 从点(100, 50)开始，绘制到(300, 50)，再到(100, 250)，最后闭合路径
      ctx.moveTo(100, 50);
      ctx.lineTo(300, 50);
      ctx.lineTo(100, 250);
      ctx.closePath();
      // 设置线条颜色并绘制
      ctx.strokeStyle = 'black';
      ctx.stroke();

      // 标注“斜边c”
      ctx.font = '16px Arial';
      ctx.fillText('斜边c', 200, 180);

      // 标注“邻边b”
      ctx.fillText('邻边b', 50, 150);

      // 标注“对边a”
      ctx.fillText('对边a', 170, 45);

      // 标注顶点A、B、C
      ctx.fillText('A', 90, 40);
      ctx.fillText('B', 310, 40);
      ctx.fillText('C', 90, 270);
    },
  },
};
</script>

<style scoped>
/* 可根据需要添加样式 */
canvas {
  /* border: 1px solid #ccc; */
}
</style>