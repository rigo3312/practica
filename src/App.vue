<template>
 <inicio></inicio>
 <boddy></boddy>
</template>

<script>
import inicio from './components/inicio.vue'
import boddy from './components/boddy.vue'

export default {
  name: 'App',
  components: {
    inicio,
    boddy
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
