<script setup>
import {ref, computed} from 'vue'
  const name = "Vue 3";
  const counter =ref(0);
  const arrayfavoritos = ref([]);

const increment = () =>{
  counter.value++;
};

const decrement = () =>{
  counter.value--;
};

const resetCount = () =>counter.value = 0;

const classCounter = computed(() => {
  if(counter.value === 0){
    return 'zero'
  }
  else if (counter.value>0) {
    return 'positive'
  } else {
    return 'negative'
  }
});

const add= () =>{
  arrayfavoritos.value.push(counter.value);
}

const bloquearBtnAdd = computed(()=>{
  const numSearch = arrayfavoritos.value.find((num) => num === counter.value)
  return numSearch || numSearch === 0
});

</script>

<template>
  <div class="container text-center mt-3">
    <h1>Bienvenido a {{ name.toUpperCase() }}!</h1>
    <h2 :class="classCounter">{{ counter }}</h2>
    <div class="btn-group">
      <button @click="increment()" class="btn btn-success">Aumentar</button>
      <button @click="decrement()" class="btn btn-danger">Disminuir</button>
      <button @click="resetCount" class="btn btn-secondary">Resetear cuenta</button>
      <button @click="add" :disabled="bloquearBtnAdd" class="btn btn-primary">Add</button>
    </div>
    <ul class="list-group mt-4">
      <li class="list-group-item"
        v-for="(num, index) in arrayfavoritos":key="index">
        {{ num }}
      </li>
    </ul>
  </div>
</template>

<style>
h1{
  color:whitesmoke;
}
.positive{
  color: forestgreen;
}
.negative{
  color: red;
}
.zero{
  color: yellow;
}
</style>