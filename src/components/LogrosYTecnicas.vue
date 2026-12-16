<script setup>
defineProps({
  logros: { type: Object, default: null },
  tecnicas: { type: Array, default: () => [] },
  enfrentamientos: { type: Array, default: () => [] },
})

function badgeResultado(resultado) {
  if (resultado === 'Victoria') {
    return 'bg-success'
  } else if (resultado === 'Derrota') {
    return 'bg-danger'
  } else if (resultado === 'Decisivo') {
    return 'bg-warning text-dark'
  } else {
    return 'bg-secondary'
  }
}
</script>

<template>
  <div>
    <section v-if="logros" class="mb-4">
      <h2 class="h5 text-uppercase fw-bold border-bottom border-2 border-warning pb-2 mb-3">
        Logros destacados
      </h2>

      <blockquote v-if="logros.cita" class="bg-dark text-white p-3 mb-3">
        <p class="fst-italic mb-1">{{ logros.cita.texto }}</p>
        <footer v-if="logros.cita.autor" class="small text-white-50">— {{ logros.cita.autor }}</footer>
      </blockquote>

      <ul v-if="logros.items && logros.items.length > 0" class="list-unstyled mb-0">
        <li v-for="(logro, index) in logros.items" :key="index" class="py-1 border-bottom border-light">
          <span class="badge bg-warning text-dark me-2">{{ index + 1 }}</span>{{ logro }}
        </li>
      </ul>
    </section>

    <section v-if="tecnicas && tecnicas.length > 0" class="mb-4">
      <h2 class="h5 text-uppercase fw-bold border-bottom border-2 border-warning pb-2 mb-3">
        Técnicas y transformaciones
      </h2>
      <div class="d-flex flex-wrap gap-2">
        <span v-for="(tecnica, index) in tecnicas" :key="index" class="badge bg-primary">{{ tecnica }}</span>
      </div>
    </section>

    <section v-if="enfrentamientos && enfrentamientos.length > 0">
      <h2 class="h5 text-uppercase fw-bold border-bottom border-2 border-warning pb-2 mb-3">
        Enfrentamientos destacados
      </h2>
      <div class="table-responsive">
        <table class="table table-striped table-hover mb-0">
          <thead class="table-dark">
            <tr>
              <th scope="col">RIVAL</th>
              <th scope="col">RESULTADO</th>
              <th scope="col">CONTEXTO</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(enfrentamiento, index) in enfrentamientos" :key="index">
              <td class="fw-semibold">{{ enfrentamiento.rival }}</td>
              <td>
                <span class="badge" :class="badgeResultado(enfrentamiento.resultado)">
                  {{ enfrentamiento.resultado }}
                </span>
              </td>
              <td>{{ enfrentamiento.contexto }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </div>
</template>
