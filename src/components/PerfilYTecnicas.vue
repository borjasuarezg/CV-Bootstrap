<script setup>
defineProps({
  perfil: { type: Object, default: null },
  tecnicas: { type: Array, default: () => [] },
})
</script>

<template>
  <div>
    <div v-if="perfil" class="card border-warning mb-4">
      <div class="card-header bg-warning text-dark fw-bold">
        {{ perfil.titulo }}
      </div>
      <div class="card-body">
        <h3 v-if="perfil.destacado" class="h6 fw-bold">{{ perfil.destacado }}</h3>
        <p v-if="perfil.descripcion" class="mb-0 text-secondary">{{ perfil.descripcion }}</p>
      </div>
    </div>

    <div v-if="tecnicas?.length" class="card border-0">
      <h2 class="h6 text-uppercase fw-bold border-bottom border-2 border-warning pb-2 mb-3">
        TÉCNICAS CLAVE
      </h2>
      <div class="d-flex flex-wrap gap-2">
        <span v-for="(tecnica, index) in tecnicas" :key="index" class="badge bg-dark">{{ tecnica }}</span>
      </div>
    </div>
  </div>
</template>
