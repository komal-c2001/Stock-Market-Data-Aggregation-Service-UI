<template>
  <div>
    <h2>Aggregated Candlestick Chart</h2>

    <apexchart
      v-if="series.length"
      type="candlestick"
      height="500"
      :options="chartOptions"
      :series="series"
    />
  </div>
</template>

<script>
export default {
  name: 'CandleChart',

  props: {
    candles: {
      type: Array,
      default: () => []
    }
  },

  computed: {
    series () {
      return [
        {
          data: this.candles.map(c => ({
            x: new Date(c.datetime),
            y: [
              Number(c.open),
              Number(c.high),
              Number(c.low),
              Number(c.close)
            ]
          }))
        }
      ]
    },

    chartOptions () {
      return {
        chart: {
          type: 'candlestick',
          toolbar: {
            show: true
          }
        },

        theme: {
          mode: 'dark'
        },

        title: {
          text: 'Stock Candle Chart',
          align: 'left'
        },

        xaxis: {
          type: 'datetime'
        },

        yaxis: {
          tooltip: {
            enabled: true
          }
        }
      }
    }
  }
}
</script>
