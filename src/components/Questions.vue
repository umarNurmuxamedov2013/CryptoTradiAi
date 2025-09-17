<script setup>

</script>

<template>
    <section>
        <div class="container">
            <div class="section-wrapper">
                <h2 class="section-title">Часто задаваемые вопросы</h2>
                <div class="section-questions">
                    <div class="section-question">
                        <img src="../assets/arrow-icon.png" alt="arrow">
                        <p class="question-title">Где хранятся мои средства?</p>
                    </div>
                    <div class="section-question">
                        <img src="../assets/arrow-icon.png" alt="arrow">
                        <p class="question-title">Где хранятся мои средства?</p>
                    </div>
                    <div class="section-question">
                        <img src="../assets/arrow-icon.png" alt="arrow">
                        <p class="question-title">Где хранятся мои средства?</p>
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
    font-weight: 700;
    font-size: 30px;
    line-height: 161%;
    text-align: center;
}

.section-questions {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    gap: 30px;
}

.section-question {
    display: flex;
    align-items: center;
    gap: 5px;
    width: 764px;
    padding: 15px 25px;
    background-color: #080A12;
    border-radius: 15px;
}

.question-title {
    font-weight: 500;
    font-size: 16px;
    line-height: 161%;
}
</style>