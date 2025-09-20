<script setup>
  import BlogPost from './components/BlogPost.vue';
  import {ref, computed, onMounted} from 'vue';
import PaginatePost from './components/PaginatePost.vue';
import LoadingSpinner from './components/LoadingSpinner.vue';


  const posts = ref([]);
  const postXpage = 10;
  const Favorito = ref("");
  const inicio = ref(0);
  const fin = ref(postXpage);

  const loading = ref(true);


  const cambiarFavorito = (title) =>{
    Favorito.value = title
  }

  onMounted(async()=>{
    loading.value=true;
    try {
      const res = await fetch("https://jsonplaceholder.typicode.com/posts")
      posts.value = await res.json();
    } catch (error) {
      console.log(error);
    }finally{
      setTimeout(()=>{
        loading.value=false;
      },1000);
    }
     
  })

/*  fetch('https://jsonplaceholder.typicode.com/posts')
    .then(res =>res.json())
    .then(data => {posts.value=data;

    })
    .finally(()=>{
      setTimeout(()=>{
        loading.value=false;
      },1000);
    }); */

  

  const next = () =>{
    inicio.value=inicio.value+postXpage;
    fin.value =fin.value + postXpage;

  }
  const prev = () =>{
    inicio.value=inicio.value-postXpage;
    fin.value =fin.value - postXpage;

  }
  
  const maxLength = computed (()=> posts.value.length)

</script>

<template>
  <LoadingSpinner v-if="loading"></LoadingSpinner>
  <div class="container" v-else>
    <h1>APP</h1>
    <h2>mi post favorito: {{ Favorito }}</h2>
    
    <PaginatePost 
      @next="next"
      @prev="prev"
      :inicio="inicio"
      :fin="fin"
      :maxLength=maxLength
      class="mb-2" />

    <BlogPost
      v-for="post in posts.slice(inicio,fin)"
      :key="post.id"
      :title="post.title" 
      :id="post.id"
      :body="post.body"
      @cambiarFavoritoNombre="cambiarFavorito"
      class="mb-2"
    ></BlogPost>

  </div>
</template>

