<script setup>
import { ref } from 'vue'
import CabeceraCV from './components/CabeceraCV.vue'
import DatosLista from './components/DatosLista.vue'
import ExperienciaLista from './components/ExperienciaLista.vue'
import FormacionGrid from './components/FormacionGrid.vue'
import LogrosYTecnicas from './components/LogrosYTecnicas.vue'

const cv = ref({
  cabecera: {
    insignia: 'CURRÍCULUM VITAE · ARTES MARCIALES',
    nombre: 'SON GOKU',
    subtitulo: 'Guerrero Saiyan · Maestro de artes marciales · Defensor de la Tierra',
    foto: '/goku.jpg',
    ubicacion: 'Monte Paoz, Tierra / Planeta Tierra',
    disponibilidad: 'Disponibilidad inmediata',
  },
  datosPersonales: [
    { etiqueta: 'Ubicación', valor: 'Monte Paoz, Tierra' },
    { etiqueta: 'Especie', valor: 'Saiyan' },
    { etiqueta: 'Nacimiento', valor: 'Año 737' },
    { etiqueta: 'Especialidad', valor: 'Artes marciales' },
  ],
  competencias: [
    { etiqueta: 'Artes marciales', valor: '5/5' },
    { etiqueta: 'Control del Ki', valor: '5/5' },
    { etiqueta: 'Velocidad', valor: '5/5' },
    { etiqueta: 'Reflejos', valor: '5/5' },
    { etiqueta: 'Trabajo en equipo', valor: '4/5' },
    { etiqueta: 'Estrategia', valor: '4/5' },
  ],
  idiomas: [
    { etiqueta: 'Idioma de la Tierra', valor: 'Nativo' },
    { etiqueta: 'Idioma Saiyan', valor: 'Nativo' },
  ],
  perfil: {
    titulo: 'PERFIL PROFESIONAL',
    destacado: 'Guerrero orientado a la superación',
    descripcion: 'Especialista en combate cuerpo a cuerpo, control del Ki y defensa planetaria. Experiencia en enfrentamientos de máxima exigencia y participación en torneos oficiales. Destaca por su aprendizaje rápido, adaptación en combate y capacidad para superar sus propios límites.',
  },
  tecnicasClave: ['Kamehameha', 'Genkidama', 'Kaio-ken', 'Shunkan Ido', 'Ultra Instinct'],
  experiencia: [
    {
      puesto: 'Defensor de la Tierra',
      lugar: 'Tierra',
      periodo: 'Año 737 - Actualidad',
      estado: 'Puesto actual',
      responsabilidades: [
        'Protección de la Tierra frente a amenazas externas',
        'Combate contra enemigos de nivel planetario y universal',
        'Entrenamiento continuo y desarrollo de nuevas técnicas',
        'Trabajo en equipo con los Guerreros Z',
      ],
    },
    {
      puesto: 'Guerrero Saiyan',
      lugar: 'Planeta Vegeta / Tierra',
      periodo: '',
      estado: 'Experiencia previa',
      responsabilidades: [
        'Entrenamiento físico y dominio progresivo del Ki',
        'Experiencia frente a adversarios de dificultad extrema',
      ],
    },
    {
      puesto: 'Competidor - Tenkaichi Budokai',
      lugar: 'Tierra',
      periodo: '21.°, 22.° y 23.° ediciones',
      estado: 'Alta exigencia · Campeón',
      responsabilidades: [
        '21.°: subcampeón tras enfrentarse a Jackie Chun',
        '22.°: semifinalista y tercer puesto del torneo',
        '23.°: campeón tras derrotar a Piccolo Jr. en la final',
      ],
    },
  ],
  formacion: [
    { numero: '01', nombre: 'Maestro Roshi', lugar: 'Escuela Tortuga', descripcion: 'Kamehameha · fundamentos de Ki' },
    { numero: '02', nombre: 'Korin', lugar: 'Entrenamiento avanzado', descripcion: 'Velocidad, reflejos y capacidades físicas' },
    { numero: '03', nombre: 'Kaio del Norte', lugar: 'Formación avanzada', descripcion: 'Kaio-ken · Genkidama · gravedad' },
    { numero: '04', nombre: 'Whis', lugar: 'Entrenamiento divino', descripcion: 'Ki divino · Ultra Instinct' },
  ],
  logros: {
    cita: {
      texto: '«Siempre hay alguien más fuerte. Por eso nunca dejo de entrenar.»',
      autor: 'Son Goku',
    },
    items: [
      'Campeón del 23.° Tenkaichi Budokai',
      'Primera transformación en Super Saiyan',
      'Defensa de la Tierra en múltiples ocasiones',
      'Participación decisiva en el Torneo del Poder',
      'Dominio del Ultra Instinct',
      'Victoria decisiva contra Majin Buu',
    ],
  },
  tecnicasTransformaciones: [
    'Kamehameha',
    'Shunkan Ido',
    'Genkidama',
    'Kaio-ken',
    'Super Saiyan',
    'Super Saiyan Blue',
    'Ki divino',
    'Ultra Instinct',
  ],
  enfrentamientos: [
    { rival: 'Jackie Chun', resultado: 'Derrota', contexto: '21.° Tenkaichi Budokai' },
    { rival: 'Tenshinhan', resultado: 'Derrota', contexto: '22.° Tenkaichi Budokai' },
    { rival: 'Piccolo Jr.', resultado: 'Victoria', contexto: '23.° Tenkaichi Budokai' },
    { rival: 'Freezer', resultado: 'Victoria', contexto: 'Super Saiyan' },
    { rival: 'Majin Buu', resultado: 'Victoria', contexto: 'Defensa de la Tierra' },
    { rival: 'Jiren', resultado: 'Decisivo', contexto: 'Torneo del Poder' },
  ],
  pie: {
    izquierda: 'SON GOKU · CV DIGITAL',
    derecha: 'PRÁCTICA DE DISEÑO DE INTERFACES WEB',
  },
})
</script>

<template>
  <div class="container my-4">
    <div class="card shadow-lg border-0">
      <CabeceraCV v-if="cv.cabecera" :cabecera="cv.cabecera" />

      <div class="row g-0">
        <aside class="col-lg-4 bg-body-secondary p-3 p-lg-4">
          <DatosLista
            v-if="cv.datosPersonales && cv.datosPersonales.length > 0"
            titulo="DATOS PERSONALES"
            modo="clave-valor"
            :items="cv.datosPersonales"
            class="mb-4"
          />
          <DatosLista
            v-if="cv.competencias && cv.competencias.length > 0"
            titulo="COMPETENCIAS"
            modo="nivel"
            :items="cv.competencias"
            class="mb-4"
          />
          <DatosLista
            v-if="cv.idiomas && cv.idiomas.length > 0"
            titulo="IDIOMAS"
            modo="clave-valor"
            :items="cv.idiomas"
            class="mb-4"
          />

          <div v-if="cv.perfil" class="card border-warning mb-4">
            <div class="card-header bg-warning text-dark fw-bold">
              {{ cv.perfil.titulo }}
            </div>
            <div class="card-body">
              <h3 v-if="cv.perfil.destacado" class="h6 fw-bold">{{ cv.perfil.destacado }}</h3>
              <p v-if="cv.perfil.descripcion" class="mb-0 text-secondary">{{ cv.perfil.descripcion }}</p>
            </div>
          </div>

          <div v-if="cv.tecnicasClave && cv.tecnicasClave.length > 0" class="card border-0">
            <h2 class="h6 text-uppercase fw-bold border-bottom border-2 border-warning pb-2 mb-3">
              TÉCNICAS CLAVE
            </h2>
            <div class="d-flex flex-wrap gap-2">
              <span
                v-for="(tecnica, index) in cv.tecnicasClave"
                :key="index"
                class="badge bg-dark"
              >{{ tecnica }}</span>
            </div>
          </div>
        </aside>

        <section class="col-lg-8 bg-white p-3 p-lg-4">
          <ExperienciaLista
            v-if="cv.experiencia && cv.experiencia.length > 0"
            :experiencia="cv.experiencia"
            class="mb-4"
          />
          <FormacionGrid
            v-if="cv.formacion && cv.formacion.length > 0"
            :formacion="cv.formacion"
            class="mb-4"
          />
          <LogrosYTecnicas
            v-if="cv.logros || (cv.tecnicasTransformaciones && cv.tecnicasTransformaciones.length > 0) || (cv.enfrentamientos && cv.enfrentamientos.length > 0)"
            :logros="cv.logros"
            :tecnicas="cv.tecnicasTransformaciones"
            :enfrentamientos="cv.enfrentamientos"
          />
        </section>
      </div>

      <div v-if="cv.pie" class="card-footer bg-dark text-white-50 d-flex flex-column flex-md-row justify-content-between">
        <span>{{ cv.pie.izquierda }}</span>
        <span>{{ cv.pie.derecha }}</span>
      </div>
    </div>
  </div>
</template>
