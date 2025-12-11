<script setup>
import { ref } from 'vue'

const height = ref (0)
const weight = ref (0)
const emit = defineEmits (['stats-entered'])

function statsEntered(){
    //todo add another arguemtn, the weight 
    emit ('stats-entered',height.value , weight.value)
    
}

//todo create a new reactive  variable for weight 

</script>

<template>
 
 <h2>Enter your height and weight </h2>

 <label>Height in meters</label>
 <input v-model="height">

 <br>

 <label>Weight in kilograms</label>
 <input v-model="weight">
 <br>

 <button v-on:click="statsEntered">Calculate</button>

</template>

<style scoped>

</style>
