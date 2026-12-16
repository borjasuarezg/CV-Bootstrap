<script setup>
defineProps({
  titulo: { type: String, required: true },
  items: { type: Array, default: () => [] },
  modo: { type: String, default: 'clave-valor' },
})
</script>

<template>
  <div v-if="items && items.length > 0" class="card border-0">
    <h2 class="h6 text-uppercase fw-bold text-dark border-bottom border-2 border-warning pb-2 mb-3">
      {{ titulo }}
    </h2>

    <ul v-if="modo === 'nivel'" class="list-unstyled mb-0">
      <li
        v-for="(item, index) in items"
        :key="index"
        class="d-flex justify-content-between align-items-center py-1 border-bottom border-light"
      >
        <span>{{ item.etiqueta }}</span>
        <span class="badge bg-warning text-dark">{{ item.valor }}</span>
      </li>
    </ul>

    <ul v-else class="list-unstyled mb-0">
      <li
        v-for="(item, index) in items"
        :key="index"
        class="d-flex justify-content-between py-1 border-bottom border-light"
      >
        <span class="text-secondary">{{ item.etiqueta }}</span>
        <span class="fw-semibold text-end">{{ item.valor }}</span>
      </li>
    </ul>
  </div>
</template>
