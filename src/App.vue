<template>
  <div class="container">
    <h1>Stock Market Candle Aggregation</h1>

    <CandleForm
      @candles-loaded="updateCandles"
    />

    <CandleChart
      :candles="candles"
    />
  </div>
</template>
<script>
import CandleForm from './components/CandleForm.vue'
import CandleChart from './components/CandleChart.vue'

export default {
  name: 'App',

  components: {
    CandleForm,
    CandleChart
  },

  data () {
    return {
      candles: []
    }
  },

  methods: {
    updateCandles (data) {
      this.candles = data
    }
  }
}
</script>
