<script setup>
    import {ref} from 'vue'
    const userName=ref('')
    const showAlert=()=>{
        alert('login successfully')
    }
</script>

<template>
    <div id="login" class="noti">
        <input type="text" v-model="userName" placeholder="uesrname"/><br>
        <input type="password" placeholder="password"/><br>
        <p>Hello,{{ userName }}</p><br>
        <button @click="showAlert">Okay</button>
    </div>
</template>

<style scoped>
    .noti{
        position: absolute; 
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
    }
</style>