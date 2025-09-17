<script setup>
import { ref } from 'vue'

const tariffs = ([
    { price: 'БЕСПЛАТНО', title: 'Starter', advantage: 'Ограниченная функциональность', fund: 'Демо-фонд', strategies: 'Ограниченные стратегии', support: 'Комьюнити поддержка' },
    { price: 'ПОПУЛЯРНО', title: 'Pro', advantage: 'Полный набор инструментов, до 5 бирж,приоритетная поддержка', fund: 'Демо-фонд', strategies: 'Ограниченные стратегии', support: 'Комьюнити поддержка' },
    { price: 'БЕСПЛАТНО', title: 'Starter', advantage: 'Ограниченная функциональность', fund: 'Демо-фонд', strategies: 'Ограниченные стратегии', support: 'Комьюнити поддержка' },
])
</script>

<template>
    <section>
        <div class="container">
            <div class="section-wrapper">
                <h2 class="section-title">Тарифы</h2>
                <p class="section-subtitle">Умные стратегии на базе окарышп рщпавр пащшоп прппрг, рагкуп. РПшармп ршпан
                    - араг. Криптовалюту используют для перевода средств.</p>
                <div class="section-tariffs">
                    <div v-for="tariff in tariffs" class="section-tariff">
                        <p class="tariff-price">{{ tariff.price }}</p>
                        <h2 class="tariff-title">{{ tariff.title }}</h2>
                        <p class="tariff-advantage">{{ tariff.advantage }}</p>
                        <p class="tariff-fund">{{ tariff.fund }}</p>
                        <p class="tariff-strategies">{{ tariff.strategies }}</p>
                        <p class="tariff-support">{{ tariff.support }}</p>
                        <button class="tariff-button">Начать</button>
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
    margin-bottom: 64px;
}

.section-tariffs {
    display: flex;
    align-items: start;
    justify-content: space-between;
}

.section-tariff {
    width: 373px;
    padding: 25px;
    background-color: #080912;
    border-radius: 15px;
}

.tariff-price {
    font-weight: 300;
    font-size: 12px;
    line-height: 152%;
    color: #8D9DB5;
    margin-bottom: 5px;
}

.tariff-title {
    font-weight: 700;
    font-size: 24px;
    line-height: 161%;
    margin-bottom: 5px;
}

.tariff-advantage {
    font-weight: 300;
    font-size: 14px;
    line-height: 152%;
    color: #8D9DB5;
    margin-bottom: 25px;
}

.tariff-fund {
    font-weight: 300;
    font-size: 14px;
    line-height: 152%;
    margin-bottom: 10px;
}


.tariff-strategies {
    font-weight: 300;
    font-size: 14px;
    line-height: 152%;
    margin-bottom: 10px;
}

.tariff-support {
    font-weight: 300;
    font-size: 14px;
    line-height: 152%;
    margin-bottom: 10px;
}

.tariff-button {
    width: 325px;
    height: 48px;
    border-radius: 15px;
    border: none;
    background-color: #171720;
    font-weight: 400;
    font-size: 15.778px;
    line-height: 19px;
    transition: .4s ease;
}

.section-tariff:hover {
    background: linear-gradient(to bottom right,#5B37F7, #9712FA);
}

.section-tariff:hover .tariff-button {
    background: linear-gradient(to left,#9E30FB, #7F45F9);
}

.section-tariff:hover p {
    color: white;
}
</style>