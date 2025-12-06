<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import Card from '../components/Card.vue';

const favoriteImages = ref([]);

const loadFavorites = () => {
  favoriteImages.value = JSON.parse(localStorage.getItem('favorites') || '[]');
};

const favoritesUpdate = () => {
  loadFavorites();
  window.dispatchEvent(new Event('favoritos-atualizados'));
};

onMounted(() => {
  loadFavorites();
  window.addEventListener('favorites-updated', favoritesUpdate);
});

onUnmounted(() => {
  window.removeEventListener('favorites-updated', favoritesUpdate);
})


</script>

<template>
  <main>
    <h2>Favoritos</h2>
    <div v-if="favoriteImages.length" class="photos">
      <Card v-for="image in favoriteImages" :key="image.id" :image-id="image.id" :image-url="image.url" :is-favorite="true" />
    </div>
    <p v-else>Nenhum item favorito</p>
</main>
</template>

<style scoped lang="scss">
  main {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    width: 100vw;
    height: auto;
    padding: 2rem 3.5rem;

    h2 {
        width: 100%;
        height: 15vh;
        text-align: center;
        font-size: 2.7rem;
        letter-spacing: 5px;
        font-weight: 600;
        color: var(--color-text);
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

    p {
      width: 100%;
      font-size: 1.2rem;
    }
}
</style>