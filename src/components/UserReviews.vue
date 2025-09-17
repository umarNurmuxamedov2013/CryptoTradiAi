<script setup>
import { ref } from 'vue'

const reviews = ([
    { message: '“Удобная платформа, отлично подходят готовые стратегии. Поддержка отвечает быстро.”', author: 'Анна, трейдер' },
    { message: '“Удобная платформа, отлично подходят готовые стратегии. Поддержка отвечает быстро.”', author: 'Илья, инвестор' },
    { message: '“Удобная платформа, отлично подходят готовые стратегии. Поддержка отвечает быстро.”', author: 'Анна, трейдер' },
])
</script>

<template>
    <section>
        <div class="container">
            <div class="section-wrapper">
                <h2 class="section-title">Отзывы пользователей</h2>
                <p class="section-subtitle">Интеграции по API с крупнейшими площадками</p>
                <div class="section-reviews">
                    <div v-for="review in reviews" class="section-review">
                        <p class="review-message">{{ review.message }}</p>
                        <p class="review-author">{{ review.author }}</p>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
section {
    padding: 50px 0;
    background-color: black;
}

.section-title {
    font-weight: 700;
    font-size: 30px;
    line-height: 161%;
    text-align: center;
    margin-bottom: 10px;
}

.section-subtitle {
    font-weight: 300;
    font-size: 15px;
    line-height: 161%;
    text-align: center;
    color: #8D9DB5;
    margin-bottom: 65px;
}

.section-reviews {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.section-review {
    width: 375px;
    padding: 25px;
    background-color: #080A12;
    border-radius: 15px;
}

.review-message {
    font-weight: 300;
    font-size: 16px;
    line-height: 145%;
    text-align: center;
    margin-bottom: 25px;
}

.review-author {
    font-weight: 400;
    font-size: 14px;
    line-height: 145%;
    text-align: center;
}
</style>