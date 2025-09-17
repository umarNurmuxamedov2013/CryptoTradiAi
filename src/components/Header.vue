<script setup>
import { ref } from 'vue'

import bitcoin from '../assets/bitcoin-icon.png'
import tether from '../assets/tether-icon.png'
import line from '../assets/courses-line.png'

const courses = ([
    { icon: bitcoin, title: 'Bitcoin', cryptocur: 'BTC', price: '115 365,00', mcap: '169 600 381 198', percent: '0.81', line: line },
    { icon: tether, title: 'Tether', cryptocur: 'USDT', price: '1,00', mcap: '169 600 381 198', percent: '0.01', line: line },
    { icon: bitcoin, title: 'Bitcoin', cryptocur: 'BTC', price: '115 365,00', mcap: '169 600 381 198', percent: '0.81', line: line },
    { icon: tether, title: 'Tether', cryptocur: 'USDT', price: '1,00', mcap: '169 600 381 198', percent: '0.01', line: line },
    { icon: bitcoin, title: 'Bitcoin', cryptocur: 'BTC', price: '115 365,00', mcap: '169 600 381 198', percent: '0.81', line: line },
    { icon: tether, title: 'Tether', cryptocur: 'USDT', price: '1,00', mcap: '169 600 381 198', percent: '0.01', line: line },
])
</script>

<template>
    <header>
        <div class="container">
            <div class="header-wrapper">
                <div class="header-left">
                    <h1 class="header-title">Платформа CryptoTrade AI —автоматизация криптоторговли</h1>
                    <p class="header-subtitle">Умные стратегии на базе окарышп рщпавр пащшоп прппрг,
                        рагкуп. Криптовалюту используют для перевода средств, оплаты, хранения и инвестирования, а ее
                        стоимость определяется спросом и предложением на рынке. </p>
                    <div class="header-left-buttons">
                        <button class="header-left-button1">Попробовтаь бесплатно</button>
                        <button class="header-left-button2">Как это работает</button>
                    </div>
                    <div class="header-left-cards">
                        <div class="header-left-card">
                            <p class="header-left-card-title">Бирж</p>
                            <h2 class="header-left-card-subtitle">7+</h2>
                        </div>
                        <div class="header-left-card">
                            <p class="header-left-card-title">Средняя (мес.)</p>
                            <h2 class="header-left-card-subtitle">7+</h2>
                        </div>
                        <div class="header-left-card">
                            <p class="header-left-card-title">Поддержка</p>
                            <h2 class="header-left-card-subtitle">7+</h2>
                        </div>
                    </div>
                    <p class="header-information">Умные стратегии на базе окарышп рщпавр пащшоп прппрг,
                        рагкуп. Криптовалюту используют для перевода средств, оплаты, хранения </p>
                    <div class="header-checkmarks">
                        <div class="header-checkmark">
                            <img class="checkmark-img" src="../assets/checkmark-icon.png" alt="checkmark icon">
                            <p class="checkmark-title">Защита API - ключей</p>
                        </div>
                        <div class="header-checkmark">
                            <img class="checkmark-img" src="../assets/checkmark-icon.png" alt="checkmark icon">
                            <p class="checkmark-title">Защита API - ключей</p>
                        </div>
                        <div class="header-checkmark">
                            <img class="checkmark-img" src="../assets/checkmark-icon.png" alt="checkmark icon">
                            <p class="checkmark-title">Защита API - ключей</p>
                        </div>
                    </div>
                </div>
                <div class="header-right">
                    <div class="header-right-demport">
                        <div class="header-right-demport-top">
                            <div>
                                <p class="header-right-demport-title">Демонстрационный портфель</p>
                                <h2 class="header-right-demport-price">$12,123.44</h2>
                                <p class="header-right-demport-percent">+24.5% за 24 ч</p>
                                <p class="header-right-demport-graphic">График (пример, 48 точек)</p>
                            </div>
                            <div class="header-right-demport-courses">
                                <div>
                                    <img src="../assets/bitcoin-icon.png" alt="bitcoin icon">
                                    <h2>BTC</h2>
                                </div>
                                <div>
                                    <img src="../assets/ethereum-icon.png" alt="bitcoin icon">
                                    <h2>ETH</h2>
                                </div>
                                <div>
                                    <img src="../assets/tether-icon.png" alt="bitcoin icon">
                                    <h2>USDT</h2>
                                </div>
                            </div>
                        </div>
                        <div class="header-right-demport-bottom">
                            <img width="100%" src="../assets/line.png" alt="line">
                            <div class="header-right-demport-bottom-buttons">
                                <button class="header-demport-bottom-button1">Открыть демо</button>
                                <button class="header-demport-bottom-button2">Тарифы</button>
                            </div>
                        </div>
                    </div>
                    <div class="header-courses">
                        <div class="header-courses-top">
                            <p class="header-courses-title">Актуальнеые курсы</p>
                            <p class="header-courses-data">Данные - CoinGecko</p>
                        </div>
                        <div class="header-courses-cards">
                            <div v-for="course in courses" class="header-course">
                                <div>
                                    <div>
                                        <img :src="course.icon" :alt="course.title">
                                        <p class="course-title">Bitoin</p>
                                        <p class="course-cryptocur">{{ course.cryptocur }}</p>
                                    </div>
                                    <p class="course-price">{{ course.price }} $</p>
                                </div>
                                <div>
                                    <p class="course-mcap">MCAP: {{ course.mcap }}</p>
                                    <p class="course-percent">{{ course.percent }} %</p>
                                </div>
                                <img class="course-line-img" :src="course.line" alt="line">
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </header>
</template>

<style scoped>
header {
    padding: 50px 0;
    background-color: #000206;
}

.header-wrapper {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.header-left {}

.header-title {
    width: 570px;
    font-weight: 700;
    font-size: 60px;
    line-height: 124%;
    letter-spacing: 0.01em;
    color: #FFFFFF;
    margin-bottom: 55px;
}

.header-subtitle {
    width: 568px;
    font-weight: 300;
    font-size: 18px;
    line-height: 161%;
    color: #FFFFFF;
    margin-bottom: 30px;
}

.header-left-buttons {
    display: flex;
    align-items: center;
    gap: 20px;
    margin-bottom: 40px;
}

.header-left-buttons button {
    font-weight: 500;
    font-size: 16px;
    line-height: 19px;
}

.header-left-button1 {
    padding: 20px 40px;
    border-radius: 15px;
    border: none;
    background: linear-gradient(to left, #9814FA, #615EFF);
}

.header-left-button2 {
    padding: 20px;
    background-color: transparent;
    border-radius: 15px;
    border: none;
}

.header-left-cards {
    display: flex;
    align-items: center;
    gap: 140px;
    text-align: center;
    margin-bottom: 45px;
}

.header-left-card-title {
    font-weight: 400;
    font-size: 15px;
    line-height: 18px;
    text-align: center;
    color: #8D9DB5;
    margin-bottom: 5px;
}

.header-left-card-subtitle {
    font-weight: 700;
    font-size: 20px;
    line-height: 24px;
    text-align: center;
    color: #FFFFFF;
}

.header-information {
    width: 568px;
    font-weight: 300;
    font-size: 15px;
    line-height: 17px;
    color: #8D9DB5;
    margin-bottom: 50px;
}

.header-checkmarks {
    display: flex;
    align-items: center;
    gap: 55px;
}

.header-checkmark {
    display: flex;
    align-items: center;
    gap: 10px;
}

.checkmark-title {
    font-weight: 300;
    font-size: 12px;
    line-height: 17px;
    letter-spacing: -0.02em;
    color: #8D9DB5;
}

.header-right-demport {
    width: 610px;
}

.header-right {
    display: flex;
    flex-direction: column;
    gap: 45px;
    justify-content: space-between;
}

.header-right-demport-top {
    display: flex;
    align-items: start;
    justify-content: space-between;
}

.header-right-demport-courses {
    display: flex;
    align-items: center;
    gap: 15px;
}

.header-right-demport-courses div {
    display: flex;
    align-items: center;
    gap: 5px;
}

.header-right-demport-courses div h2 {
    font-weight: 400;
    font-size: 15px;
    line-height: 18px;
    letter-spacing: -0.07em;
    color: #FFFFFF;
}

.header-right-demport {
    border-radius: 15px;
    background: linear-gradient(#071226, #04060A);
    padding: 25px;
}

.header-right-demport-title {
    font-weight: 300;
    font-size: 12px;
    line-height: 15px;
    color: #8D9DB5;
    margin-bottom: 5px;
}

.header-right-demport-price {
    font-weight: 700;
    font-size: 29.9933px;
    line-height: 36px;
    color: #FFFFFF;
    margin-bottom: 5px;
}

.header-right-demport-percent {
    font-weight: 400;
    font-size: 15.2px;
    line-height: 18px;
    color: #00D391;
    margin-bottom: 15px;
}

.header-right-demport-graphic {
    font-weight: 300;
    font-size: 12px;
    line-height: 15px;
    color: #8D9DB5;
}

.header-right-demport-bottom {
    display: flex;
    flex-direction: column;
    gap: 15px;
}

.header-right-demport-bottom-buttons {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.header-right-demport-bottom-buttons button {
    width: 250px;
    padding: 15px 0;
    border-radius: 15px;
    border: none;
    font-weight: 500;
    font-size: 15.778px;
    line-height: 19px;
}

.header-demport-bottom-button1 {
    background: linear-gradient(to left, #9814FA, #615EFF);
}

.header-demport-bottom-button2 {
    background-color: #13161C;
}

.header-courses-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 30px;
}

.header-coureses-title {
    font-weight: 500;
    font-size: 17px;
    line-height: 21px;
    color: #FFFFFF;
}

.header-courses-data {
    font-weight: 400;
    font-size: 16px;
    line-height: 19px;
    color: #8D9DB5;
}

.header-courses-cards {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
}

.header-course {
    width: 275px;
    padding: 10px;
    background-color: #15151E;
    border-radius: 15px;
    margin-bottom: 15px;
}

.header-course div {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 15px;
}

.course-title {
    font-weight: 400;
    font-size: 15px;
    line-height: 18px;
    color: #FFFFFF;
    margin-left: 5px;
}

.course-cryptocur {
    font-weight: 300;
    font-size: 12px;
    line-height: 15px;
    color: #8D9DB5;
    margin-left: 5px;
}

.course-price {
    font-weight: 400;
    font-size: 15px;
    line-height: 18px;
    color: #FFFFFF;
}

.course-mcap {
    font-weight: 300;
    font-size: 12px;
    line-height: 15px;
    color: #8D9DB5;
}

.course-percent {
    font-weight: 400;
    font-size: 11.9429px;
    line-height: 14px;
    color: #00D391;
}

.course-line-img {
    width: 257px;
    margin-bottom: 35px;
}
</style>