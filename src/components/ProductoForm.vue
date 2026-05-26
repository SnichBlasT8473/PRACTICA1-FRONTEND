<template>
  <form @submit.prevent="guardar">
    <input v-model="form.nombre" placeholder="Nombre" required>
    <input v-model="form.descripcion" placeholder="Descripción">
    <input v-model="form.precio" type="number" step="0.01" placeholder="Precio" required>
    <input v-model="form.stock" type="number" placeholder="Stock" required>
    <button type="submit">Guardar</button>
  </form>
</template>

<script setup>
import { ref, watch } from 'vue';
import { createProducto, updateProducto } from '../services/productoService';

const props = defineProps(['productoAEditar']);
const emit = defineEmits(['guardado']);
const form = ref({ nombre: '', descripcion: '', precio: 0, stock: 0 });

// Observa si cambia el producto a editar
watch(() => props.productoAEditar, (val) => { 
  if(val) form.value = { ...val }; 
});

const guardar = async () => {
  try {
    if (form.value.id) {
      // Si existe ID, actualizamos
      await updateProducto(form.value.id, form.value);
    } else {
      // Si no existe ID, creamos uno nuevo
      await createProducto(form.value);
    }
    
    alert("Operación exitosa");
    form.value = { nombre: '', descripcion: '', precio: 0, stock: 0 }; // Limpiar
    emit('guardado'); // Avisa al padre (App.vue) para refrescar la tabla
  } catch (error) {
    console.error("Error al guardar:", error);
    alert("Ocurrió un error al guardar. Revisa la consola.");
  }
};
</script>