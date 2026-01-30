<template>
  <div>
    <h2>Chess Hub</h2>

    <!-- simple timer -->
    <p class="timer">Time: {{ minutes }}:{{ seconds < 10 ? '0' + seconds : seconds }}</p>

    <!-- chessboard using table (beginner friendly) -->
    <table class="board">
      <tr v-for="row in 8" :key="row">
        <td
          v-for="col in 8"
          :key="col"
          :class="getColor(row, col)"
        >&nbsp;</td>
      </tr>
    </table>
  </div>
</template>

<script>
export default {
  data() {
    return {
      minutes: 10,
      seconds: 0
    };
  },

  mounted() {
    setInterval(() => {
      if (this.seconds === 0) {
        if (this.minutes > 0) {
          this.minutes--;
          this.seconds = 59;
        }
      } else {
        this.seconds--;
      }
    }, 1000);
  },

  methods: {
    getColor(row, col) {
      return (row + col) % 2 === 0 ? 'white' : 'blue';
    }
  }
};
</script>

<style>
h2 {
  text-align: center;
  font-family: Arial;
  margin-bottom: 10px;
}

.timer {
  text-align: center;
  font-size: 16px;
  margin-bottom: 20px;
}

.board {
  margin: auto;
  border-collapse: collapse;
}

.board td {
  width: 50px;
  height: 50px;
  border: 1px solid black;
}

.white {
  background: #ffffff;
}

.blue {
  background: #3b82f6;
}
</style>