<script setup>
import { ref } from 'vue';
import axios from 'axios';
import Card from './Card.vue';

const images = ref([]);
const loading = ref(true);

const getPhotos = async () => {
    loading.value = true;  

    try {
        const response = await axios.get('https://picsum.photos/v2/list?page=4&limit=48');

        images.value = response.data.map(image => ({
            id: image.id,
            url: image.download_url,
        }));
        loading.value = false;
    }  finally {
        loading.value = false;
    }
}

getPhotos();
</script>

<template>
  <section class="content">
    <h2>Inspire-se</h2>

    <div v-if="loading" class="loading">Carregando...</div>

    <div v-else class="photos">
        <Card v-for="image in images" :key="image.id" :image-id="image.id" :image-url="image.url"/>
    </div>
  </section>
</template>

<style scoped lang="scss">
.content {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-direction: column;
    padding: 1rem 4rem;
    width: 100%;
    height: auto;

    h2 {
        text-align: left;
        font-size: 2.5rem;
        font-weight: 400;
        height: 13vh;
        color: var(--color-text);
        width: 100%;
    }

    .photos {
        display: flex;
        align-items: center;
        justify-content: space-between;
        flex-direction: row;
        flex-wrap: wrap;
        width: 100%;
        height: auto;
    }
}

@media (max-width: 900px) {
    .content {
        padding: 2rem;
    }
}

@media (max-width: 668px) {
    .content {
        padding: 0.5rem;
        
    }
}

@media (max-width: 200px) {
    .content {
        padding: 0.1rem;
        h2 {
            font-size: 1.1rem;
            margin-bottom: 10px;
        }
    }
}

</style>