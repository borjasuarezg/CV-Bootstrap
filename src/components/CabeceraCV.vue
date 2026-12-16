<script setup>
import { ref } from 'vue'

defineProps({
  cabecera: { type: Object, required: true },
})

const fotoError = ref(false)
</script>

<template>
  <header class="card-header bg-dark text-white border-bottom border-warning border-2 p-4">
    <div class="row align-items-center g-4">
      <div class="col-auto">
        <img
          v-if="cabecera.foto && !fotoError"
          :src="cabecera.foto"
          alt="Foto de Son Goku"
          class="img-fluid rounded border border-warning border-2"
          width="120"
          height="150"
          @error="fotoError = true"
        />
      </div>
      <div class="col">
        <span v-if="cabecera.insignia" class="badge bg-warning text-dark mb-2">{{ cabecera.insignia }}</span>
        <h1 v-if="cabecera.nombre" class="h2 mb-1 fw-bold text-warning">{{ cabecera.nombre }}</h1>
        <p v-if="cabecera.subtitulo" class="mb-3 text-white-50">{{ cabecera.subtitulo }}</p>
        <div class="d-flex flex-wrap gap-2">
          <span v-if="cabecera.ubicacion" class="badge bg-secondary">{{ cabecera.ubicacion }}</span>
          <span v-if="cabecera.disponibilidad" class="badge bg-success">{{ cabecera.disponibilidad }}</span>
        </div>
      </div>
    </div>
  </header>
</template>
