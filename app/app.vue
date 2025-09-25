<template>
  <div ref="playersPerServer" style="width: 100%; height: 400px;"></div>
</template>

<script setup>
import * as echarts from 'echarts';
import { ref, onMounted, onBeforeUnmount } from 'vue';

const playersPerServer = ref(null);
let chartInstance = null;
let socket = null;
const serverData = {};

const option = {
  title: { text: 'Players per server (last 30 seconds)' },
  tooltip: {
    trigger: 'axis',
    formatter: (params) => {
      let tooltipText = params[0].axisValueLabel + '<br/>';
      params.forEach(item => {
        tooltipText += `${item.seriesName}: ${item.data[1]} players<br/>`;
      });
      return tooltipText;
    }
  },
  xAxis: {
    type: 'time',
    boundaryGap: false,
  },
  yAxis: {
    type: 'value',
    minInterval: 1,
    name: 'Players',
  },
  series: []
};

const updateChart = () => {
  const now = Date.now();

  for (const server in serverData) {
    serverData[server] = serverData[server].filter(item => item[0] >= now - 30000);
  }

  option.series = Object.entries(serverData).map(([server, data]) => ({
    name: server,
    type: 'line',
    showSymbol: false,
    data: data,
    smooth: true,
  }));

  chartInstance.setOption(option, true);
};

onMounted(() => {
  chartInstance = echarts.init(playersPerServer.value);
  chartInstance.setOption(option);

  socket = new WebSocket('ws://localhost:8080/ws');

  socket.onopen = () => {
    console.log('WebSocket connected');
  };

  socket.onmessage = (event) => {
    try {
      const data = JSON.parse(event.data);
      const now = Date.now();

      for (const [server, count] of Object.entries(data)) {
        if (!serverData[server]) serverData[server] = [];
        serverData[server].push([now, count]);
        serverData[server] = serverData[server].filter(item => item[0] >= now - 30000);
      }

      updateChart();
    } catch (e) {
      console.error('Error parsing WebSocket message:', e);
    }
  };

  socket.onerror = (error) => {
    console.error('WebSocket error:', error);
  };

  socket.onclose = () => {
    console.log('WebSocket disconnected');
  };
});

onBeforeUnmount(() => {
  if (socket) {
    socket.close();
  }
  if (chartInstance) {
    chartInstance.dispose();
  }
});
</script>
