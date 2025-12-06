<script setup>
import fotografo from '../assets/images/fotografo.png';
</script>

<template>
<section class="banner">
    <div class="content">
        <h1>Onde a paisagem vira <strong>inspiração</strong>.</h1>
        <p>Explore paisagens, cores e luzes que inspiram novas histórias através da fotografia.</p>
    </div>

    <div class="image">
        <figure>
            <img :src="fotografo" alt="">
        </figure>
    </div>
</section>
</template>

<style scoped lang="scss">
.banner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    height: auto;
    min-height: 80vh;
    gap: 1rem;
    padding: 3rem 4rem;
    .content {
        display: flex;
        align-items: center;
        justify-content: space-between;
        flex-direction: column;
        width: 48%;
        height: 70%;
        h1 {
            text-align: left;
            font-size: 3.75rem;
            font-weight: 800;
            color: var(--color-text);
            width: 100%;
            strong {
                font-size: 5.31rem;
                color: var(--color-pink);
            }
        }
        p {
            text-align: left;
            font-size: 1.25rem;
            font-weight: 500;
            color: var(--color-text);
            width: 100%;
        }
    }

    .image {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 38%;
        height: 100%;
        figure {
            width: 100%;
            height: 100%;
            img {
                border-radius: 86px;
                width: 100%;
                height: 100%;
            }
        }
    }
}

@media (max-width: 868px) {
    .banner {
        flex-direction: column-reverse;
    }
    .content {
        width: 100% !important;
        height: 27vh;
    }
    .image {
        width: 100% !important;
    }
}

@media (max-width: 668px) {
    .banner {
        padding: 2rem 1rem;
        gap: 1.5rem;
        .content {
            height: 34vh;
            h1 {
                font-size: 2.3rem;
                text-align: center;
                strong {
                    font-size: 2.9rem;
                }
            }
            p {
                text-align: center;
            }
        }
        .image {
            width: 100%;
            height: 42vh;
        }
    }
}

@media (max-width: 200px) {
    .banner {
        padding: 1rem 0.5rem;
        .content {
            height: auto;
            h1 {
                font-size: 1rem;
                strong {
                    font-size: 1.2rem;
                }
            }
            p {
                margin-top: 10px;
                font-size: 0.8rem;
            }
        }

        .image {
            height: auto;
            figure {
                img {
                    border-radius: 50px;
                }
            }
        }
    }
}
</style>