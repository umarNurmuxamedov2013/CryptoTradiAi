<script setup>
import { ref } from 'vue'

const keys = ([
    { letter: 'A', title: 'Binance' },
    { letter: 'B', title: 'Binance' },
    { letter: 'C', title: 'Binance' },
    { letter: 'D', title: 'Binance' },
    { letter: 'F', title: 'Binance' },
    { letter: 'G', title: 'Binance' },
])
</script>

<template>
    <section>
        <div class="container">
            <div class="section-wrapper">
                <h2 class="section-title">Поддерживаемые биржи</h2>
                <p class="section-subtitle">Интеграции по API с крупнейшими площадками</p>
                <div class="section-keys">
                    <div v-for="key in keys" class="section-key">
                        <p class="key-letter">{{ key.letter }}</p>
                        <p class="key-title">{{ key.title }}</p>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
section {
    padding: 50px;
    background-color: black;
}

.section-title {
    font-weight: 700;
    font-size: 30px;
    line-height: 161%;
    text-align: center;
}

.section-subtitle {
    width: 658px;
    font-weight: 300;
    font-size: 15px;
    line-height: 161%;
    margin: 0 auto;
    text-align: center;
    color: #8D9DB5;
}

.section-keys {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.section-key {
    display: flex;
    align-items: center;
    gap: 10px;
}

.key-letter {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    border-radius: 10px;
    background-color: #171920;
    font-weight: 600;
    font-size: 16px;
    line-height: 161%;
}

.key-title {
    font-weight: 400;
    font-size: 16px;
    line-height: 161%;
}
</style>