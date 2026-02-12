<script setup>
import { ref, computed } from "vue";

const formData = ref({
    tituloa: "",
    luzera: "",
    zuzendaria: "",
});

const movies = ref([]);

const isFormValid = computed(() => {
    return formData.value.tituloa && formData.value.luzera && formData.value.zuzendaria;
});

function handleSubmit() {
    console.log("Formulario enviado:", formData.value);

    addMovies();
}

function addMovies() {
    movies.value.push({ ...formData.value });
    
    formData.value.tituloa = "";
    formData.value.luzera = "";
    formData.value.zuzendaria = "";
}

function deleteMovie(index) {
    movies.value.splice(index, 1);
}

</script>

<template>
    <div class="container">
        <form @submit.prevent="handleSubmit">
            <div>
                <label for="tituloa">Tituloa:</label>
                <input id="tituloa" v-model="formData.tituloa" type="text" />
            </div>
            <div>
                <label for="luzera">Luzera:</label>
                <input id="luzera" v-model="formData.luzera" type="number" />
            </div>
            <div>
                <label for="zuzendaria">Zuzendaria:</label>
                <input id="zuzendaria" v-model="formData.zuzendaria" type="text" />
            </div>
            <button type="submit" :disabled="!isFormValid">Bidali</button>
        </form>
    </div>
    <div class="container">
        <table border="1">
            <thead>
                <tr>
                    <th>Tituloa</th>
                    <th>Luzera</th>
                    <th>Zuzendaria</th>
                    <th>Kudeaketak</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="(movie, index) in movies" :key="index">
                    <td>{{ movie.tituloa }}</td>
                    <td>{{ movie.luzera }}</td>
                    <td>{{ movie.zuzendaria }}</td>
                    <button @click="deleteMovie(index)">Ezabatu</button>
                </tr>
                <tr v-if="movies.length === 0">
                    <td colspan="4">Pelikularik ez daude</td>
                </tr>
            </tbody>
        </table>
    </div>
</template>

<style scoped>
button:disabled {
    background-color: lightgray;
    cursor: not-allowed;
}

form div {
    margin-bottom: 30px;
}

button {
    cursor: pointer;
}

table {
    margin-top: 30px;
}
</style>