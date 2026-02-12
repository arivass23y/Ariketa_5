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
        <div>
            <label for="izena">Izena:</label>
            <input id="izena" v-model="formData.izena" type="text" />
        </div>
        <div>
            <label for="pasahitza">Pasahitza:</label>
            <input id="pasahitza" v-model="formData.pasahitza" type="password" />
        </div>
        <button type="submit" :disabled="!isFormValid">Bidali</button>
    </form>
</template>

<style scoped>
button:disabled {
    background-color: lightgray;
    cursor: not-allowed;
}

form div {
    margin-bottom: 30px;
}
</style>