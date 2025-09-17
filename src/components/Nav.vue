<script setup>

</script>

<template>
    <nav>
        <div class="container">
            <div class="nav-wrapper">
                <div class="logo">
                    <img class="logo-img" src="../assets/logo.png" alt="logo">
                    <div class="logo-text">
                        <h2 class="logo-title">CryptoTrade AI</h2>
                        <p class="logo-subtitle">Платформа автоматической торговли</p>
                    </div>
                </div>

                <ul class="nav-ul">
                    <li><a href="#">Функции</a></li>
                    <li><a href="#">Как это работает</a></li>
                    <li><a href="#">Тарифы</a></li>
                    <li><a href="#">FAQ</a></li>
                    <button class="nav-button">Попробовать</button>
                </ul>
            </div>
        </div>
    </nav>
</template>

<style scoped>
nav {
    background-color: black;
    padding: 25px 0;
}

.nav-wrapper {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    display: flex;
    align-items: center;
    gap: 10px;
}

.logo-title {
    font-weight: 700;
    font-size: 16px;
    line-height: 19px;
    color: #FFFFFF;
}

.logo-subtitle {
    font-weight: 300;
    font-size: 12px;
    line-height: 15px;
    color: #8D9DB5;
}

.nav-ul {
    display: flex;
    align-items: center;
    gap: 25px;
}

.nav-button {
    padding: 10px 15px;
    background: linear-gradient(to left, #9814FA, #615EFF);
    border: none;
    border-radius: 15px;
    margin-right: 30px;
}
</style>