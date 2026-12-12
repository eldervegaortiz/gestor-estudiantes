<script setup>
import { ref, reactive, computed } from 'vue'

const CUPO_MAXIMO = 10
const carreras = ['Sistemas', 'Diseño', 'Administración', 'Contabilidad']
const estudiantes = ref([])
let siguienteId = 1

// Parte 1: Formulario reactivo
const formulario = reactive({
  nombre: '',
  carrera: '',
  calificacion: ''
})

// Parte 3: Estados de los filtros
const filtroCarrera = ref('Todas')
const filtroNombre = ref('')
const filtroEstado = ref('Todos')

// Parte 1: Validaciones computadas
const errorNombre = computed(() => {
  if (formulario.nombre.length === 0) return 'El nombre es obligatorio'
  if (formulario.nombre.length < 3) return 'El nombre debe tener al menos 3 letras'
  return ''
})

const errorCarrera = computed(() => {
  return formulario.carrera === '' ? 'Debe seleccionar una carrera' : ''
})

const errorCalificacion = computed(() => {
  if (formulario.calificacion === '' || formulario.calificacion === null || isNaN(formulario.calificacion)) {
    return 'La calificación es obligatoria'
  }
  if (formulario.calificacion < 0 || formulario.calificacion > 10) {
    return 'La calificación debe estar entre 0 y 10'
  }
  return ''
})

const esDuplicado = computed(() => {
  if (!formulario.nombre || !formulario.carrera) return false
  return estudiantes.value.some(
    est =>
      est.nombre.toLowerCase() === formulario.nombre.toLowerCase() &&
      est.carrera === formulario.carrera
  )
})

const lugaresDisponibles = computed(() => CUPO_MAXIMO - estudiantes.value.length)

const puedeAgregar = computed(() => {
  return (
    errorNombre.value === '' &&
    errorCarrera.value === '' &&
    errorCalificacion.value === '' &&
    !esDuplicado.value &&
    lugaresDisponibles.value > 0
  )
})

// Parte 3: Filtros combinados en una sola computada
const estudiantesFiltrados = computed(() => {
  return estudiantes.value.filter(est => {
    const coincideCarrera =
      filtroCarrera.value === 'Todas' || est.carrera === filtroCarrera.value
    const coincideNombre = est.nombre
      .toLowerCase()
      .includes(filtroNombre.value.toLowerCase())
    const coincideEstado =
      filtroEstado.value === 'Todos' ||
      (filtroEstado.value === 'Aprobados' && est.calificacion >= 6) ||
      (filtroEstado.value === 'Reprobados' && est.calificacion < 6)

    return coincideCarrera && coincideNombre && coincideEstado
  })
})

// Parte 4: Resumen del grupo
const total = computed(() => estudiantes.value.length)

const promedio = computed(() => {
  if (estudiantes.value.length === 0) return '—'
  const suma = estudiantes.value.reduce((acc, est) => acc + est.calificacion, 0)
  return (suma / estudiantes.value.length).toFixed(1)
})

const aprobados = computed(
  () => estudiantes.value.filter(est => est.calificacion >= 6).length
)

const reprobados = computed(
  () => estudiantes.value.filter(est => est.calificacion < 6).length
)

const mejorEstudiante = computed(() => {
  if (estudiantes.value.length === 0) return '—'
  const mejor = estudiantes.value.reduce((max, est) =>
    est.calificacion > max.calificacion ? est : max
  )
  return `${mejor.nombre} (${mejor.calificacion})`
})

// Funciones de acción (Partes 1, 2 y 6)
const agregarEstudiante = () => {
  if (!puedeAgregar.value) return
  estudiantes.value.push({
    id: siguienteId++,
    nombre: formulario.nombre,
    carrera: formulario.carrera,
    calificacion: Number(formulario.calificacion)
  })
  formulario.nombre = ''
  formulario.carrera = ''
  formulario.calificacion = ''
}

const eliminarEstudiante = id => {
  estudiantes.value = estudiantes.value.filter(est => est.id !== id)
}

const cambiarNota = (est, delta) => {
  const nuevaNota = est.calificacion + delta
  if (nuevaNota >= 0 && nuevaNota <= 10) {
    est.calificacion = nuevaNota
  }
}

const claseCalificacion = nota => {
  if (nota >= 6) return 'texto-verde'
  if (nota >= 4) return 'texto-naranja'
  return 'texto-rojo'
}

const borrarTodo = () => {
  estudiantes.value = []
}
</script>

<template>
  <div class="contenedor">
    <h1>Gestor de Estudiantes</h1>

    <!-- PARTE 4: Resumen del grupo -->
    <section class="resumen">
      <div class="tarjeta">
        <span>Total</span>
        <strong>{{ total }}</strong>
      </div>
      <div class="tarjeta">
        <span>Promedio</span>
        <strong :class="{ 'texto-rojo': total > 0 && Number(promedio) < 6 }">
          {{ promedio }}
        </strong>
      </div>
      <div class="tarjeta">
        <span>Aprobados</span>
        <strong class="texto-verde">{{ aprobados }}</strong>
      </div>
      <div class="tarjeta">
        <span>Reprobados</span>
        <strong class="texto-rojo">{{ reprobados }}</strong>
      </div>
      <div class="tarjeta">
        <span>Mejor estudiante</span>
        <strong>{{ mejorEstudiante }}</strong>
      </div>
    </section>

    <!-- PARTE 1: Formulario de registro -->
    <section class="formulario">
      <h2>Registrar Estudiante</h2>
      <form @submit.prevent="agregarEstudiante">
        <div class="campo">
          <label>Nombre:</label>
          <input type="text" v-model.trim="formulario.nombre" placeholder="Ej. Ana Gómez">
          <small class="error" v-if="errorNombre">{{ errorNombre }}</small>
        </div>

        <div class="campo">
          <label>Carrera:</label>
          <select v-model="formulario.carrera">
            <option value="">Seleccione una carrera</option>
            <option v-for="c in carreras" :key="c" :value="c">{{ c }}</option>
          </select>
          <small class="error" v-if="errorCarrera">{{ errorCarrera }}</small>
        </div>

        <div class="campo">
          <label>Calificación (0 - 10):</label>
          <input type="number" step="0.1" v-model.number="formulario.calificacion">
          <small class="error" v-if="errorCalificacion">{{ errorCalificacion }}</small>
        </div>

        <small class="error" v-if="esDuplicado">Ese estudiante ya existe</small>

        <div class="acciones-form">
          <button type="submit" :disabled="!puedeAgregar">Agregar Estudiante</button>
          <span class="cupo">
            {{ lugaresDisponibles > 0 ? `Quedan ${lugaresDisponibles} lugares` : 'El curso está lleno' }}
          </span>
        </div>
      </form>
    </section>

    <!-- PARTE 3: Filtros combinados -->
    <section class="filtros">
      <select v-model="filtroCarrera">
        <option value="Todas">Todas</option>
        <option v-for="c in carreras" :key="c" :value="c">{{ c }}</option>
      </select>

      <input type="text" v-model.trim="filtroNombre" placeholder="Buscar por nombre...">

      <div class="botones-estado">
        <button 
          type="button" 
          :class="{ activo: filtroEstado === 'Todos' }" 
          @click="filtroEstado = 'Todos'">Todos</button>
        <button 
          type="button" 
          :class="{ activo: filtroEstado === 'Aprobados' }" 
          @click="filtroEstado = 'Aprobados'">Aprobados</button>
        <button 
          type="button" 
          :class="{ activo: filtroEstado === 'Reprobados' }" 
          @click="filtroEstado = 'Reprobados'">Reprobados</button>
      </div>
    </section>

    <div class="barra-info">
      <p>Mostrando {{ estudiantesFiltrados.length }} de {{ total }} estudiantes</p>
      <!-- PARTE 6: Botón Borrar todo -->
      <button 
        type="button" 
        class="btn-borrar" 
        v-show="estudiantes.length > 0" 
        :disabled="estudiantes.length === 0" 
        @click="borrarTodo">
        Borrar todo
      </button>
    </div>

    <!-- PARTE 5: Mensajes de lista vacía y PARTE 2: Lista de estudiantes -->
    <p class="mensaje-vacio" v-if="estudiantes.length === 0">
      Aún no hay estudiantes
    </p>
    <p class="mensaje-vacio" v-else-if="estudiantesFiltrados.length === 0">
      No hay estudiantes con esos filtros
    </p>
    <table v-else class="tabla">
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Carrera</th>
          <th>Calificación</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="est in estudiantesFiltrados" :key="est.id">
          <td>
            {{ est.nombre }} <span v-if="est.calificacion === 10">⭐</span>
          </td>
          <td>{{ est.carrera }}</td>
          <td :class="claseCalificacion(est.calificacion)">
            <strong>{{ est.calificacion }}</strong>
          </td>
          <td class="acciones-fila">
            <button type="button" :disabled="est.calificacion <= 0" @click="cambiarNota(est, -1)">−1</button>
            <button type="button" :disabled="est.calificacion >= 10" @click="cambiarNota(est, 1)">+1</button>
            <button type="button" class="btn-eliminar" @click="eliminarEstudiante(est.id)">✕</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
  font-family: system-ui, -apple-system, sans-serif;
}

.contenedor {
  max-width: 850px;
  margin: 20px auto;
  background: #ffffff;
  color: #1f2937;
  padding: 24px;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

h1, h2 {
  margin-top: 0;
}

.resumen {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 12px;
  margin-bottom: 24px;
}

.tarjeta {
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  padding: 12px;
  border-radius: 6px;
  text-align: center;
}

.tarjeta span {
  display: block;
  font-size: 0.85rem;
  color: #6b7280;
}

.tarjeta strong {
  font-size: 1.25rem;
}

.formulario {
  border-top: 1px solid #e5e7eb;
  border-bottom: 1px solid #e5e7eb;
  padding: 16px 0;
  margin-bottom: 20px;
}

.campo {
  margin-bottom: 12px;
}

.campo label {
  display: block;
  font-weight: 600;
  margin-bottom: 4px;
}

input, select {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
}

.error {
  color: #dc2626;
  display: block;
  margin-top: 4px;
  font-size: 0.85rem;
}

.acciones-form {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-top: 12px;
}

button {
  padding: 8px 14px;
  border: 1px solid #d1d5db;
  background: #ffffff;
  border-radius: 4px;
  cursor: pointer;
}

button[type="submit"] {
  background: #2563eb;
  color: #ffffff;
  border-color: #2563eb;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.filtros {
  display: grid;
  grid-template-columns: 1fr 1fr auto;
  gap: 12px;
  margin-bottom: 16px;
}

.botones-estado {
  display: flex;
  gap: 6px;
}

.botones-estado button.activo {
  background: #1f2937;
  color: #ffffff;
  border-color: #1f2937;
}

.barra-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.btn-borrar, .btn-eliminar {
  color: #dc2626;
  border-color: #fca5a5;
}

.tabla {
  width: 100%;
  border-collapse: collapse;
}

.tabla th, .tabla td {
  padding: 10px;
  border-bottom: 1px solid #e5e7eb;
  text-align: left;
}

.acciones-fila {
  display: flex;
  gap: 6px;
}

.texto-verde { color: #16a34a; }
.texto-naranja { color: #d97706; }
.texto-rojo { color: #dc2626; }

.mensaje-vacio {
  text-align: center;
  color: #6b7280;
  padding: 20px;
}
</style>