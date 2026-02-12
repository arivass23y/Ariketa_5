<script setup>
import { ref, computed } from "vue";

const formData = ref({
    izena: "",
    pasahitza: "",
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
        <label for="izena">Izena:</label>
        <input id="izena" v-model="formData.izena" type="text" />

        <label for="pasahitza">Pasahitza:</label>
        <input id="pasahitza" v-model="formData.pasahitza" type="password" />

        <button type="submit" :disabled="!isFormValid">Bidali</button>
    </form>
</template>

<style scoped>
button:disabled {
    background-color: lightgray;
    cursor: not-allowed;
}
</style>