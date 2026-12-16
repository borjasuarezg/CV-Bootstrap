<script setup>
defineProps({
  experiencia: { type: Array, default: () => [] },
})
</script>

<template>
  <div v-if="experiencia && experiencia.length > 0">
    <h2 class="h5 text-uppercase fw-bold border-bottom border-2 border-warning pb-2 mb-3">
      Experiencia profesional
    </h2>

    <div v-for="(puesto, index) in experiencia" :key="index" class="card border-0 shadow-sm mb-3">
      <div class="card-body">
        <div class="d-flex flex-wrap justify-content-between align-items-start gap-2">
          <div>
            <h3 class="h5 fw-bold mb-1">{{ puesto.puesto }}</h3>
            <p class="small text-secondary mb-0">
              <template v-if="puesto.lugar">{{ puesto.lugar }}</template>
              <template v-if="puesto.lugar && puesto.periodo"> · </template>
              <template v-if="puesto.periodo">{{ puesto.periodo }}</template>
            </p>
          </div>
          <span v-if="puesto.estado" class="badge bg-primary">{{ puesto.estado }}</span>
        </div>

        <ul v-if="puesto.responsabilidades && puesto.responsabilidades.length > 0" class="mt-3 mb-0">
          <li v-for="(responsabilidad, i) in puesto.responsabilidades" :key="i">
            {{ responsabilidad }}
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>
