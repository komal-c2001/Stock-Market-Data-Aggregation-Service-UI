<template>
  <div>
    <form @submit.prevent="getCandles">
      <input
        v-model="symbol"
        placeholder="RELIANCE"
      >

      <select v-model="timeframe">
        <option value="1m">1 Minute</option>
        <option value="5m">5 Minutes</option>
        <option value="15m">15 Minutes</option>
        <option value="1h">1 Hour</option>
        <option value="1d">1 Day</option>
      </select>

      <input
        type="datetime-local"
        v-model="startDate"
      >

      <input
        type="datetime-local"
        v-model="endDate"
        @change="validateDate"
      >
      <button type="submit">
        Fetch Candles
      </button>
    </form>
    <p v-if="errorMessage" class="error">
      {{ errorMessage }}
    </p>
  </div>
</template>

<script>
export default {
  name: 'CandleForm',
  emits: ['candles-loaded'],

  data () {
    return {
      symbol: 'RELIANCE',
      timeframe: '5m',
      startDate: '',
      endDate: '',
      errorMessage: ''
    }
  },
  methods: {
    validateDate () {
      const start = new Date(this.startDate)
      const end = new Date(this.endDate)

      if (end <= start) {
        this.errorMessage = 'End date must be greater than start date'
      } else {
        this.errorMessage = ''
      }
    },
    async getCandles () {
      try {
        const start =
          this.startDate.replace('T', ' ') + ':00'
        const end =
          this.endDate.replace('T', ' ') + ':00'
        if (end <= start) {
          console.errorMessage =
            'End date must be greater than start date'
          return
        }
        console.errorMessage = ''

        const response = await fetch(
          `http://localhost:8080/api/v1/candles?symbol=${this.symbol}&timeframe=${this.timeframe}&start_date=${encodeURIComponent(start)}&end_date=${encodeURIComponent(end)}`
        )

        const data = await response.json()

        this.$emit(
          'candles-loaded',
          data.candles || []
        )
      } catch (error) {
        console.error(error)
      }
    }
  }
}

</script>
