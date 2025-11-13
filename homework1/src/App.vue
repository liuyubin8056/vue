<script setup>
    import {ref} from 'vue'
    import Login from './components/login.vue'
    import Register from './components/register.vue'
    const decide=ref('')
    const decitions=ref(['login','register','None'])
      
</script>
    
<template>
    <div>Decide one : {{ decide }}</div>
    <select v-model="decide">
        <option v-for="decition in decitions">
            {{ decition }}
        </option>
    </select>
    <login v-if="decide === 'login'"></login>
    <register v-else-if="decide === 'register'"></register>
</template>