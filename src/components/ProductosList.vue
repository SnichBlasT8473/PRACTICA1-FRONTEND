<template>
  <table>
    <thead>
      <tr>
        <th>Nombre</th>
        <th>Precio</th>
        <th>Acciones</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="p in productos" :key="p.id">
        <td>{{ p.nombre }}</td>
        <td>{{ p.precio }}</td>
        <td>
          <button @click="$emit('edit', p)">Editar</button>
          <button @click="borrar(p.id)">Eliminar</button>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { getProductos, deleteProducto } from '../services/productoService';

const productos = ref([]);
const emit = defineEmits(['edit']);

const cargar = async () => { 
  try {
    const response = await getProductos();
    productos.value = response.data;
  } catch (error) {
    console.error("Error al cargar productos:", error);
  }
};

const borrar = async (id) => { 
  if(confirm('¿Seguro que deseas eliminar este producto?')) { 
    await deleteProducto(id); 
    cargar(); 
  } 
};

onMounted(cargar);
defineExpose({ cargar });
</script>