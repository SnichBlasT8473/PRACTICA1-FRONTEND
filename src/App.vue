<template>
  <div>
    <ProductoForm 
      :productoAEditar="productoSeleccionado" 
      @guardado="refrescarLista" 
    />
    
    <ProductosList 
      ref="listaRef" 
      @edit="productoSeleccionado = $event" 
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ProductoForm from './components/ProductoForm.vue';
import ProductosList from './components/ProductosList.vue';

const listaRef = ref(null);
const productoSeleccionado = ref(null);

const refrescarLista = () => {
  productoSeleccionado.value = null; // Limpiar después de editar
  listaRef.value.cargar();
};
</script>