<script setup>
import { ref, computed } from "vue";

const formData = ref({
    tituloa: "",
    luzera: "",
    zuzendaria: "",
});

const isFormValid = computed(() => {
    return formData.value.izena && formData.value.pasahitza;
});

function handleSubmit() {
    console.log("Formulario enviado:", formData.value);
}
</script>

<template>
    <form @submit.prevent="handleSubmit">
        <label for="tituloa">Tituloa:</label>
        <input id="tituloa" v-model="formData.tituloa" type="text" />

        <label for="luzera">Luzera:</label>
        <input id="luzera" v-model="formData.luzera" type="text" />

        <label for="zuzendaria">Zuzendaria:</label>
        <input id="zuzendaria" v-model="formData.zuzendaria" type="text" />

        <button type="submit" :disabled="!isFormValid">Bidali</button>
    </form>
</template>

<style scoped>
button:disabled {
    background-color: lightgray;
    cursor: not-allowed;
}
</style>