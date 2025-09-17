<template>
 <inicio></inicio>
 <boddy></boddy>
 <boddy2></boddy2>
</template>

<script>
import inicio from './components/inicio.vue'
import boddy from './components/boddy.vue'
import boddy2 from './components/boddy2.vue'

export default {
  name: 'App',
  components: {
    inicio,
    boddy,
    boddy2
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
