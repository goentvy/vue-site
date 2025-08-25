<script setup>
import { defineAsyncComponent, ref } from 'vue';
const VueBind = defineAsyncComponent(() => import('./components/Example/vue-bind.vue'));
const VueIf = defineAsyncComponent(() => import('./components/Example/vue-if.vue'));
const VueShow = defineAsyncComponent(() => import('./components/Example/vue-show.vue'));
const VueFor = defineAsyncComponent(() => import('./components/Example/vue-for.vue'));

const pages = { VueBind, VueIf, VueShow, VueFor }
const activeComponent = ref("VueBind");
</script>

<template>
    <button @click="activeComponent = 'VueBind'">bind</button>
    <button @click="activeComponent = 'VueIf'">if</button>
    <button @click="activeComponent = 'VueShow'">show</button>
    <button @click="activeComponent = 'VueFor'">for</button>

    <div id="component_view">
        <KeepAlive>
            <component :is="pages[activeComponent]"></component>
        </KeepAlive>
    </div>
</template>

<style scoped>
#component_view {
    margin-top: 20px;
    border: 1px solid #333;
}
</style>
