<script setup>
defineProps({
  formacion: { type: Array, default: () => [] },
})
</script>

<template>
  <div v-if="formacion && formacion.length > 0">
    <h2 class="h5 text-uppercase fw-bold border-bottom border-2 border-warning pb-2 mb-3">
      Formación y entrenamiento
    </h2>

    <div class="row g-3">
      <div v-for="(item, index) in formacion" :key="index" class="col-md-6">
        <div class="card h-100 border-warning">
          <div class="card-body">
            <span v-if="item.numero" class="badge bg-warning text-dark mb-2">{{ item.numero }}</span>
            <h3 class="h6 fw-bold mb-1">{{ item.nombre }}</h3>
            <p class="small text-secondary mb-1">{{ item.lugar }}</p>
            <p class="small mb-0">{{ item.descripcion }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
