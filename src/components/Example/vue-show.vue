<script setup>
import { ref } from 'vue';

let math = ref(0);

const RandomMath = () => {
    console.log('btn click');
    math.value = Math.random();
}
</script>

<template>
    <div>
        <button @click="RandomMath">랜덤함수</button>
        <div>{{ math.toFixed(2) }}</div>
        <div v-if="math > 0.5" class="blue">
        랜덤함수 클릭 -> 0.5 ↑
        </div>
        <div v-else class="yellow">
        랜덤함수 클릭 -> 0.5 ↓
        </div>
    </div>
</template>


<style scoped>
.blue {
    color: blue;
}
.yellow {
    color: red;
}
</style>