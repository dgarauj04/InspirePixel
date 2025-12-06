<script setup>
import { ref } from 'vue';
import logo from '../assets/icons/logo.png';
import { Icon } from '@iconify/vue';

const menuOpen = ref(false);

const toggleMenu = () => {
    menuOpen.value = !menuOpen.value;
};

const closeMenu = () => {
    menuOpen.value = false;
};

</script>

<template>
    <header>
        <div class="logo">
            <router-link to="/" class="nav-logo">
                <img :src="logo" alt="Logo">
            </router-link>
        </div>

        <div class="mobile-controls">
            <a href="" class="search-icon">
                <Icon icon="ion:search-outline" width="35" height="35"/>
            </a>
            <button class="hamburger" @click="toggleMenu" aria-label="Menu">
                <Icon icon="pepicons-pencil:menu" width="40" height="40" />
            </button>
        </div>

        <nav class="desktop-nav">
            <ul>
               <li><a href="#" class="nav-link"><Icon icon="ion:search-outline" width="35" height="35"/></a></li>
                <li><router-link to="/" class="nav-link">Início</router-link></li>
                <li><a href="#" class="nav-link">Galeria</a></li>
                <li><router-link to="/favorites" class="nav-link">Favoritos</router-link></li>
                <li><a href="#" class="nav-link"><Icon icon="ph:user-light" width="40" height="40" /></a></li>
            </ul>
        </nav>

        <transition name="slide">
            <nav v-if="menuOpen" class="mobile-nav">
                <ul>
                    <li><router-link to="/" @click="closeMenu" class="nav-link">Início</router-link></li>
                    <li><a href="#" @click="closeMenu" class="nav-link">Galeria</a></li>
                    <li><router-link to="/favorites" @click="closeMenu" class="nav-link">Favoritos</router-link></li>
                    <li><a href="#" @click="closeMenu" class="nav-link"><Icon icon="ph:user-light" width="40" height="40" /></a></li>
                </ul>
            </nav>
        </transition>

        <transition name="fade">
            <div v-if="menuOpen" class="overlay" @click="closeMenu"></div>
        </transition>
    </header>
</template>

<style scoped lang="scss">
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
    height: 15vh;
    padding: 1rem;
    position: relative;
    .logo {
        display: flex;
        align-items: center;
        justify-content: center;
        height: 100%;
        width: 10%;
        z-index: 10;
        .nav-logo {
            width: 50px;
            height: 50px;
            img {
                width: 100%;
                height: 100%;
            }
        }
    }
 
    .mobile-controls {
        display: none;
        align-items: center;
        justify-content: space-between;
        width: 22%;
        padding-right: 1rem;
        z-index: 11;

        .search-icon {
            color: var(--color-text);
            display: flex;
            align-items: center;
            margin-top: 8px;
            
            &:hover {
                color: var(--color-darkpink);
            }
        }

        .hamburger {
            background: none;
            border: none;
            cursor: pointer;
            padding: 0;
            display: flex;
            align-items: center;
            color: var(--color-pink);
            transform: rotateY(180deg);
            transition: scale 0.2s;

            &:hover {
                color: var(--color-darkpink);
                transform: scale(1.05), rotateY(180deg);
            }
        }
    }

    .desktop-nav {
        width: 50%;
        height: 100%;
       
        ul {
            display: flex;
            justify-content: space-evenly;
            align-items: center;
            width: 100%;
            height: 100%;
            li {
                .nav-link {
                    text-align: center;
                    font-size: 1.5rem;
                    font-weight: 400;
                    color: var(--color-text);
                    transition: all 0.2s ease;
                    &:hover {
                        color: var(--color-darkpink);
                        font-size: 1.51rem;
                    }
                }

                &:nth-child(1) {
                    margin-top: 15px;
                }

                &:nth-child(5) {
                    margin-top: 15px;
                    .nav-link {
                        color: var(--color-pink);
                        &:hover {
                            color: var(--color-darkpink);
                        }
                    }
                    &:hover {
                        transform: scale(1.07);
                    }
                }
            }
        }
    }

    .mobile-nav {
        position: fixed;
        top: 15vh;
        right: 0;
        width: 35%;
        max-width: 300px;
        height: calc(100vh - 15vh);
        background-color: var(--color-white);
        box-shadow: -2px 5px 5px 2px rgba(142, 2, 41, 0.1);
        z-index: 1000;
        padding: 2rem 1rem;

        ul {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-direction: column;
            gap: 2rem;

            li {
                .nav-link {
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    font-size: 1.5rem;
                    font-weight: 400;
                    color: var(--color-text);
                    padding: 0.5rem;
                    transition: all 0.2s;

                    &:hover {
                        color: var(--color-darkpink);
                        transform: translateX(-5px);
                    }
                }

                &:last-child .nav-link {
                    color: var(--color-pink);
                    
                    &:hover {
                        color: var(--color-darkpink);
                    }
                }
            }
        }
    }

    .overlay {
        position: fixed;
        top: 115px;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.5);
        z-index: 999;
    }

    .slide-enter-active,
    .slide-leave-active {
        transition: transform 0.3s ease;
    }

    .slide-enter-from {
        transform: translateX(100%);
    }

    .slide-leave-to {
        transform: translateX(100%);
    }

    .fade-enter-active,
    .fade-leave-active {
        transition: opacity 0.3s ease;
    }

    .fade-enter-from,
    .fade-leave-to {
        opacity: 0;
    }
}

@media (max-width: 200px) {
    header {
        padding: 0 0.5rem;
        padding-top: 2px;
        .logo {
            .nav-logo {
                width: 25px !important;
                height: 25px !important;
            }
        }

        .mobile-controls {
            width: 60% !important;
            .search-icon {
                width: 25px !important;
                height: 25px !important;
                margin-top: 0;
            }
            .hamburger {
                width: 25px !important;
                height: 25px !important;
            }
        }

        .mobile-nav {
            top: 21vh;

            ul {
                height: 100%;

                li {
                    .nav-link {
                        font-size: 0.7rem !important;
                    }
                }
            }
        }

        .overlay {
            top: 22vh;
        }
    }
}

@media (max-width: 568px) {
    header {
        .logo {
            .nav-logo {
                width: 50px;
            }
        }

        .mobile-controls {
            width: 35%;
        }
    }
}

@media (max-width: 768px) {
    header {
        .mobile-controls {
            display: flex;
        }
        .mobile-nav {
            top: 12vh;
            height: 90vh;
        }

        .desktop-nav {
            display: none;
        }

        .logo {
            width: auto;
        }
    }
}

@media (min-width: 769px) {
    header {
        .mobile-nav,
        .overlay {
            display: none !important;
        }
    }
}
 @media (max-width: 870px) {
    header { 
        .desktop-nav {
           width: 70%;  
        }
    }
}
</style>