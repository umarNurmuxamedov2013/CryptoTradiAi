<script setup>
import { ref } from 'vue'

const workflows = ([
    { number: 1, title: 'Подключите биржу', subtitle: 'Комбинация свечных параметров, объём и ML-моделей для точного определения точек.' },
    { number: 2, title: 'Выберите стратегию', subtitle: 'Комбинация свечных параметров, объём и ML-моделей для точного определения точек.' },
    { number: 3, title: 'Запустите и контролируйте', subtitle: 'Комбинация свечных параметров, объём и ML-моделей для точного определения точек.' },
])
</script>

<template>
    <section>
        <div class="container">
            <div class="section-wrapper">
                <h2 class="section-title">Как это работает</h2>
                <div class="section-workflows">
                    <div v-for="workflow in workflows" class="section-workflow">
                        <div class="workflow-top">
                            <h3 class="workflow-number">{{ workflow.number }}</h3>
                            <h3 class="workflow-title">{{ workflow.title }}</h3>
                        </div>
                        <p class="workflow-subtitle">{{ workflow.subtitle }}</p>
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
    text-align: center;
    margin-bottom: 65px;
    font-weight: 700;
    font-size: 30px;
    line-height: 161%;
    color: #FFFFFF;
}

.section-workflows {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.section-workflow {
    width: 370px;
    padding: 25px;
    background-color: #080B12;
    border-radius: 15px;
}

.workflow-top {
    display: flex;
    align-items: center;
    gap: 15px;
    margin-bottom: 10px;
}

.workflow-number {
    width: 35px;
    height: 35px;
    text-align: center;
    background: linear-gradient(#8624F8, #6334F5);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 600;
    font-size: 16px;
    line-height: 161%;
}

.workflow-title {
    font-weight: 600;
    font-size: 16px;
    line-height: 161%;
}

.workflow-subtitle {
    font-weight: 300;
    font-size: 14px;
    line-height: 152%;
}
</style>