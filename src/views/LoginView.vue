<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const login = ref('')
const password = ref('')
const erreur = ref(false)

function connexion() {
  // Vérification provisoire, à remplacer plus tard (API / store Pinia)
  if (login.value === 'admin' && password.value === 'admin') {
    erreur.value = false
    router.push('/')
  } else {
    erreur.value = true
  }
}
</script>

<template>
  <v-container class="d-flex justify-center mt-10">
    <v-card width="500">
      <v-card-title>GSB</v-card-title>
      <v-card-subtitle>Identifiez vous</v-card-subtitle>

      <v-card-text>
        <v-text-field v-model="login" label="Login" variant="filled" />
        <v-text-field
          v-model="password"
          label="Mot de passe"
          type="password"
          variant="filled"
        />
      </v-card-text>

      <v-card-actions>
        <v-btn @click="connexion">Connexion</v-btn>
      </v-card-actions>

      <v-alert v-if="erreur" type="error" color="red" rounded="0">
        Erreur Login
      </v-alert>
    </v-card>
  </v-container>
</template>