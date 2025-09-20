<script setup>


defineProps(["inicio","fin","maxLength"]);
const emit = defineEmits(['next','prev'])
const actNext = () =>{
    console.log('le diste a next')
    emit('next')
}



</script>

<template>
    <div class="btn-group" role="group" aria-label="Basic example">
        <button
        @click="emit('prev')"
        type="button"
        class="btn btn-outline-primary"
        :disabled="inicio <= 0"
        >Prev: {{ inicio }}</button>
        <button
        @click="actNext"
        type="button"
        class="btn btn-outline-primary"
        :disabled="fin >= maxLength"
        >Next: {{ fin }}</button>
    </div>
</template>