<script setup>
import { ref } from 'vue'

import settings from '../assets/settings-icon.png'
import safety from '../assets/safety-icon.png'
import community from '../assets/community-icon.png'
import IIanalysis from '../assets/II-analysis-icon.png'
import database from '../assets/database-icon.png'

const offers = ([
    { icon: settings, title: 'Гибкие стратегии', subtitle: 'Комбинация свечных параметров, объём и ML-моделей для точного определения точек входа. ' },
    { icon: safety, title: 'Безопасность', subtitle: 'Комбинация свечных параметров, объём и ML-моделей для точного определения точек входа. ' },
    { icon: community, title: 'Комьюнити', subtitle: 'Комбинация свечных параметров, объём и ML-моделей для точного определения точек входа. ' },
    { icon: IIanalysis, title: 'ИИ-анализ рынка', subtitle: 'Комбинация свечных параметров, объём и ML-моделей для точного определения точек входа. ' },
    { icon: IIanalysis, title: 'ИИ-анализ рынка', subtitle: 'Комбинация свечных параметров, объём и ML-моделей для точного определения точек входа. ' },
    { icon: database, title: 'Интеграция', subtitle: 'Комбинация свечных параметров, объём и ML-моделей для точного определения точек входа. ' },
])
</script>

<template>
    <section>
        <div class="container">
            <div class="section-wrapper">
                <h2 class="section-title">Что предлагает платформа</h2>
                <p class="section-subtitle">Умные стратегии на базе окарышп рщпавр пащшоп прппрг, рагкуп. РПшармп ршпан
                    - араг. Криптовалюту используют для перевода средств.</p>
                <div class="section-offers">
                    <div v-for="offer in offers" class="section-offer">
                        <div class="section-offer-top">
                            <img :src="offer.icon" :alt="offer.title" class="offer-icon">
                            <h2 class="offer-title">{{ offer.title }}</h2>
                        </div>
                        <p class="offer-subtitle">{{ offer.subtitle }}</p>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
section {
    padding: 100px;
    background-color: black;
}

.section-title {
    font-weight: 700;
    font-size: 30px;
    line-height: 161%;
    text-align: center;
    color: #FFFFFF;
}

.section-subtitle {
    width: 658px;
    font-weight: 300;
    font-size: 15px;
    line-height: 161%;
    text-align: center;
    color: #8D9DB5;
    margin: 0 auto;
}

.section-offer {
    margin-top: 65px;
}

.section-offers {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
}

.section-offer-top {
    display: flex;
    align-items: center;
    gap: 15px;
    margin-bottom: 15px;
}

.offer-title {
    font-weight: 600;
    font-size: 16px;
    line-height: 161%;
    color: #FFFFFF;
}

.offer-subtitle {
    width: 370px;
    font-weight: 300;
    font-size: 14px;
    line-height: 152%;
    color: #FFFFFF;
}

.offer-icon {
    padding: 15px;
    background-color: #12151B;
    border-radius: 10px;
}
</style>