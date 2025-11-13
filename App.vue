<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const dolar=ref([])
const tipodolar=ref("")
const opcion=ref("")
const montodolares=ref("")
const montopesos=ref("")
const compradolares=ref("")
const ventadolares=ref("")
const DolarSeleccionado=ref("")

async function mostrardolares() {
  try {
    const respuesta = await axios.get("https://dolarapi.com/v1/dolares")
    dolar.value = respuesta.data
  } catch (error) {
    console.log("Error!", error)
  }
}

onMounted(() => {
  mostrardolares()
})

function Calcular() {
  DolarSeleccionado.value = dolar.value.find(d =>
    d.nombre.toLowerCase().includes(tipodolar.value.toLowerCase())
  )

  if (DolarSeleccionado.value) {
    const compra= DolarSeleccionado.value.compra
    const venta = DolarSeleccionado.value.venta

    if (opcion.value==='Comprar') {
      compradolares.value = (montopesos.value/venta).toFixed(2)
    } else if (opcion.value==='Vender') {
      ventadolares.value=(montodolares.value*compra).toFixed(2)
    }
  }
}
</script>

<template>
  <h1>--- Dolar API ---</h1>
  <div class="caja1">
    <div class="caja" v-for="i in dolar" :key="i.nombre">
      <h2>{{ i.nombre }}</h2>
      <p>Compra: {{ i.compra }}</p>
      <p>Venta: {{ i.venta }}</p>
    </div>
  </div>
  <h1>Convertidor</h1>
  <form>
    <label>Elige el tipo de dolar:</label>
    <select v-model="tipodolar">
      <option value="Oficial">Dolar oficial</option>
      <option value="blue">Dolar blue</option>
      <option value="Mayorista">Dolar mayorista</option>
      <option value="tarjeta">Dolar tarjeta</option>
      <option value="bolsa">Dolar bolsa</option>
      <option value="cripto">Dolar cripto</option>
      <option value="ccl">Dolar CCL</option>
    </select><br>
    <label>Elige si quiere comprar o vender:</label>
    <select v-model="opcion">
      <option value="">¿Comprar o vender?</option>
      <option value="Comprar">Comprar</option>
      <option value="Vender">Vender</option>
    </select><br>
    <label>Monto en pesos:</label>
    <input type="text" v-model="montopesos"><br>
    <label>Monto en dólares:</label>
    <input type="text" v-model="montodolares"><br>
    <input type="button" value="Calcular()" @click="Calcular">
    <p v-if="opcion==='Comprar'">Usted puede comprar USD {{ compradolares }}</p>
    <p v-if="opcion==='Vender'">Si vende dólares recibirá ${{ ventadolares }}</p>
  </form>
</template>

<style scoped>

:root {
  --bg: #0d1117;
  --card: #161b22;
  --accent: #3b82f6;
  --accent-light: #60a5fa;
  --text: #e5e7eb;
  --muted: #9ca3af;
  --radius: 10px;
}

body {
  background-color: var(--bg);
  color: var(--text);
  font-family: 'Inter', 'Segoe UI', Roboto, sans-serif;
  margin: 0;
  padding: 0;
}

h1 {
  text-align: center;
  color: var(--accent);
  margin-top: 20px;
  font-size: 1.8rem;
}

.caja1 {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 16px;
  margin: 20px auto;
  max-width: 1000px;
}

.caja {
  background-color: var(--card);
  border-radius: var(--radius);
  padding: 15px 20px;
  width: 250px;
  text-align: center;
  box-shadow: 0 4px 12px rgba(164, 151, 151, 0.25);
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.caja:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 18px rgba(144, 139, 139, 0.35);
}

.caja h2 {
  color: var(--accent-light);
  margin-bottom: 6px;
  font-size: 1.1rem;
}

.caja p {
  margin: 2px 0;
  color: var(--muted);
}

form {
  background-color: var(--card);
  border-radius: var(--radius);
  max-width: 450px;
  margin: 30px auto;
  padding: 20px 25px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.25);
}

label {
  font-weight: 500;
  margin-top: 5px;
  color: var(--text);
}

select,
input[type="text"] {
  width: 100%;
  padding: 8px 10px;
  border-radius: var(--radius);
  border: 1px solid #30363d;
  background-color: #566172;
  color: var(--text);
  font-size: 0.95rem;
}

select:focus,
input[type="text"]:focus {
  border-color: var(--accent-light);
  outline: none;
  box-shadow: 0 0 4px var(--accent-light);
}

input[type="button"] {
  background-color: var();
  color: white;
  border: none;
  border-radius: var(--radius);
  padding: 10px;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.15s ease;
}

input[type="button"]:hover {
  background-color: #3d5269;
}

p {
  text-align: center;
  margin-top: 8px;
  font-size: 1rem;
}

p[v-if] {
  color: var(--accent-light);
}

@media (max-width: 600px) {
  .caja1 {
    flex-direction: column;
    align-items: center;
  }
  
  form {
    width: 90%;
  }
}
</style>

