<script setup>
import { ref } from "vue";

const errors = ref({
    izena: "",
    abizena: "",
    kontaktua: ""
});

const formData = ref({
    izena: "",
    abizena: "",
    kontaktua: ""
});

const isValid = ref(false);

function validateForm() {

    errors.value = {
        name: "",
        abizena: "",
        kontaktua: ""
    };

    if (!formData.value.izena) {
        errors.value.izena = "Izena beharrezkoa da.";
    }

    if (!formData.value.abizena) {
        errors.value.abizena = "Abizena beharrezkoa da.";
    }

    if (!formData.value.kontaktua) {
        errors.value.kontaktua = "Kontaktua beharrezkoa da.";
    }
}

function handleSubmit() {
    validateForm();

    isValid.value =
        !errors.value.izena &&
        !errors.value.abizena &&
        !errors.value.kontaktua;
}
</script>

<template>
    <form @submit.prevent="handleSubmit">
        <label for="izena">Izena:</label>
        <input id="izena" v-model="formData.izena" type="text" />
        <ul v-if="errors.izena">{{ errors.izena }}</ul>

        <label for="abizena">Abizena:</label>
        <input id="abizena" v-model="formData.abizena" type="text" />
        <ul v-if="errors.abizena">{{ errors.abizena }}</ul>

        <label for="kontaktua">Kontaktua:</label>
        <input id="kontaktua" v-model="formData.kontaktua" type="text" />
        <ul v-if="errors.kontaktua">{{ errors.kontaktua }}</ul>

        <button type="submit">Enviar</button>
    </form>
    <p v-if="isValid">Datuak zuzen bidalita</p>

</template>

<style scoped>
form {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

input,
button {
    padding: 8px;
}

ul {
    color: red;
    margin: 0;
    padding: 0;
    list-style: none;
}

p {
    color: green;
    margin: 0;
    padding: 0;
    list-style: none;
}
</style>
