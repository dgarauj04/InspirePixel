<script setup>
import { onMounted, ref } from 'vue';
import { Icon } from '@iconify/vue';

const props = defineProps({
    imageId: {
        type: Number,
        default: null
    },
    imageUrl: {
        type: String,
        required: true
    }
})

const isSaved = ref(false);

const checkIfFavorite = () => {
  const favoriteImages = JSON.parse(localStorage.getItem('favorites')) || [];
  isSaved.value = favoriteImages.some(fav => fav.id === props.imageId);
};

const saveImage = () => {
  const favoriteImages = JSON.parse(localStorage.getItem('favorites')) || [];
  
  if (isSaved.value) {
    const updatedFavorites = favoriteImages.filter(fav => fav.id !== props.imageId);
    localStorage.setItem('favorites', JSON.stringify(updatedFavorites));
    isSaved.value = false;
  } else {
    favoriteImages.push({
      id: props.imageId,
      url: props.imageUrl
    });
    localStorage.setItem('favorites', JSON.stringify(favoriteImages));
    isSaved.value = true;
  }
  
  window.dispatchEvent(new Event('favorites-updated'));
};

const removeFavorite = () => {
  const favoriteImages = JSON.parse(localStorage.getItem('favorites')) || [];
  const updatedFavorites = favoriteImages.filter(fav => fav.id !== props.imageId);
  localStorage.setItem('favorites', JSON.stringify(updatedFavorites));
  isSaved.value = false;
};

onMounted(() => {
    checkIfFavorite();
});
</script>

<template>
   <div class="card">
        <button class="btn-save" :class="{active: isSaved}" @click="isSaved ? removeFavorite() : saveImage()" :aria-label="isSaved ? 'Remover imagem dos favoritos' : 'Adicionar aos favoritos'">
            <Icon class="icon" icon="fluent:heart-32-filled" width="40" height="40" />
        </button>
        
        <img :src="imageUrl" :alt="`Imagem ${imageId}`">
    </div>
</template>

<style scoped lang="scss">
.card {
    position: relative;
    width: 22vw;
    height: 70vh;
    border-radius: 10px;
    margin-bottom: 1.5em;
    transition: all 0.8s;
    &:hover {
        transform: scale(1.05);
        box-shadow: 0px 0px 8px 2px #e43b5d6b;
    }
    img {
        width: 100%;
        height: 100%;
        border-radius: 10px;
    }
    .btn-save {
        position: absolute;
        top: 0.5rem;
        right: 0.5rem;
        background-color: transparent;
        color: var(--color-white);
        padding: 5px;
        border-radius: 50%;
        transition: all 0.5s;
        z-index: 5;
        &:hover {
            transform: scale(1.1);
           color: #dc4d7d;
        }
        &:active {
            color: #c02558;
            transform: scale(0.9);
        }
    }
    .active {
        color: #c02558;
    }
}



@media (max-width: 900px) {
   .card {
    width: 43vw;
    height: 55vh;
   }
}

@media (max-width: 568px) {
   .card {
    width: 47vw;
   }
}

@media (max-width: 200px) {
    .card {
        width: 45vw;
        .btn-save {
            top: 0px;
            right: 0px;
            .icon {
            width: 20px;
            height: 20px;
            }
        }
    }
}
</style>