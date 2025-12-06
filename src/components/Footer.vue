<script setup>
import { Icon } from '@iconify/vue';
</script>

<template>
    <footer>
        <div class="container">
            <div class="content">
                <div class="contact">
                    <h3>Contato</h3>
                    <ul class="contact__options">
                        <li><a href="">contato@inspiralens.com</a></li>
                        <li><a href="">Central  de ajuda</a></li>
                        <li><p>Rio de Janeiro – Brasil</p></li>
                    </ul>
                </div>

                <div class="about">
                    <h3>Sobre</h3>
                    <ul class="about__options">
                        <li><a href="">Politicas</a></li>
                        <li><a href="">Politicas de privacidade</a></li>
                        <li><a href="">Blog</a></li>
                    </ul>
                </div>
            </div>

            <div class="subscribe">
                <h3>Assine nossa newsletter</h3>
                <input type="text" placeholder="Seu email" required />
                <button class="btn-subscribe">Inscrever-se</button>
            </div>
        </div>

        <div class="footer-links">
            <ul class="links">
                <li><a href=""><Icon icon="brandico:facebook" width="21" height="26" /></a></li>
                <li><a href=""><Icon icon="brandico:linkedin" width="22" height="22" /></a></li>
                <li><a href=""><Icon icon="bxl:instagram-alt" width="30" height="30" /></a></li>
                <li><a href=""><Icon icon="mdi:twitter" width="30" height="30" /></a></li>
            </ul>
        </div>
    </footer>
</template>

<style scoped lang="scss">
footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-direction: column;
    padding: 2rem;
    width: 100%;
    height: auto;
    min-height: 40vh;

    .container {
        display: flex;
        align-items: center;
        justify-content: space-between;
        width: 100%;
        height: 30vh;
        padding-left: 1rem;
        .content {
            display: flex;
            align-items: center;
            justify-content: space-between;
            width: 35%;
            height: 80%;
            margin-left: 1rem;
            .contact, .about {
                display: flex;
                align-items: center;
                justify-content: space-between;
                flex-direction: column;
                width: 50%;
                height: 100%;
                h3 {
                    font-size: 1.5rem;
                    font-weight: 600;
                    color: var(--color-text);
                    width: 100%;
                }
                ul {
                    display: flex;
                    align-items: center;
                    justify-content: space-evenly;
                    flex-direction: column;                    
                    width: 100%;
                    height: 80%;
                    li {
                        text-align: start;
                        width: 100%;
                        a, p {
                            font-size: 1rem;
                            font-weight: 400;
                            color: var(--color-black);
                            transition: all 0.2s ease;
                            &:hover {
                                font-size: 1.05rem;
                                color: var(--color-darkpink);
                            }
                        }
                    }
                }
            }
        }

        .subscribe {
            display: flex;
            align-items: start;
            justify-content: space-between;
            flex-direction: column;
            width: 35%;
            height: 80%;
             h3 {
                font-size: 1.5rem;
                font-weight: 600;
                color: var(--color-text);
                width: 100%;
            }

            input {
                font-size: 1rem;
                font-weight: 500;
                width: 90%;
                height: 50px;
                border: none;
                border-radius: 6px;
                padding: 0 1rem;
                background-color: #e6e6e649;
                &::placeholder {
                    color: #0707077d;
                }
                &:focus {
                    outline: 2px solid var(--color-darkpink);
                    
                }
            }

           .btn-subscribe {
                font-size: 1rem;
                font-weight: bold;
                width: 30%;
                height: 40px;
                border-radius: 6px;
                background-color: var(--color-pink);
                color: var(--color-white);
                transition: all 0.2s ease;
                &:hover {
                    background-color: var(--color-darkpink);
                }
            }
        }
    }

    .footer-links {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 100%;
        height: 10vh;
        margin-top: 10px;
        .links {
            display: flex;
            align-items: center;
            justify-content: space-between;
            width: 20%;
            height: 100%;

            li {
                display: flex;
                align-items: center;
                justify-content: center;
                padding-top: 5px;
                width: 40px;
                height: 40px;
                border-radius: 50%;
                background-color: var(--bg-link);
                a {
                    color: var(--color-white);
                }

                &:nth-child(1) {
                    a {
                        &:hover {
                            color: #1d4fba;
                        }
                    }
                }

                &:nth-child(2) {
                    a {
                        &:hover {
                            color: #14aac1;
                        }
                    }
                }

                &:nth-child(3) {
                    a {
                        &:hover {
                            color: #e13071;
                        }
                    }
                }

                &:nth-child(4) {
                    a {
                        &:hover {
                            color: #4ab0fe;
                        }
                    }
                }
            }
        }
    }
}

@media (max-width: 900px) {
    footer {
        height: 35vh;
        .container {
            padding: 0;
            height: 22vh;
            .content {
               width: 60%; 
               margin: 0;
            }

            .subscribe {
                width: 40%;

                input {
                    width: 100%;
                }

                .btn-subscribe {
                    width: 45%;
                }
            }
        }

        .footer-links {
            height: 8vh;
            .links {
                width: 30%;
            }
        }
    }
}

@media (max-width: 780px) {
    footer {
        .container {
            height: auto;
            padding: 1rem;
            gap: 3rem;
            flex-direction: column-reverse;
            .content {
                flex-direction: column;
                width: 100%;
                height: 40vh;
                margin: 0;
                margin-top: 1rem;
                .contact, .about {
                    width: 100%;
                    height: 18vh;
                    h3 {
                        text-align: center;
                    }

                    ul {
                        li {
                            text-align: center;
                        }
                    }
                    .about__options {
                        margin-top: 15px;
                    }
                }
            }
            .subscribe {
                align-items: center;
                width: 80%;
                height: 18vh;
                h3 {
                    text-align: center;
                }
            }
        }

        .footer-links {
            display: none;
        }
    }
}

@media (max-width: 568px) {
    footer {
        .container {
            .content {
                .contact, .about {
                    ul {
                        li {
                            width: 80%;
                        }
                    }
                }
            }

            .subscribe {
                width: 100%;
                height: 21vh; 
                gap: 10px;
                h3 {
                    font-size: 1.3rem;
                }

                input {
                    width: 100%;
                    height: 40px;
                }

                .btn-subscribe {
                   width: 40%;
                   height: 45px;
                }
            }
        }
    }
}

@media (max-width: 200px) {
    footer {
        height: auto;
        padding: 0.5rem;
        .container {
            padding: 0;
            height: auto;
            .content {
                margin: 0;
                width: 100%;
                height: auto;
                gap: 16px;
                .contact, .about {
                    width: 100%;
                    height: auto;
                    gap: 5px;
                    h3 {
                    font-size: 1rem;
                    }

                    ul {
                        li {
                            width: 100%;
                            a, p {
                                font-size: 0.6rem;
                                &:hover {
                                    font-size: 0.7rem;
                                }
                            }
                        }
                    }
                }
                .about {
                    .about__options {
                        margin-top: 0; 
                    }
                }
            }
            .subscribe {
                width: 100%;
                height: auto;
                h3 {
                    font-size: 1rem;
                }

                .btn-subscribe {
                    width: 100%;
                }
            }
        }
    }
}
</style>