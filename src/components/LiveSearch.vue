<template>
  <div class="search-container">
    <input
      type="text"
      v-model="search"
      placeholder="Search product..."
    />

    <ul ref="dropdown">
      <li v-for="product in filteredProducts" :key="product.id">
        {{ product.name }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed, onUpdated } from 'vue'

const search = ref('')

const products = ref([
  { id: 1, name: 'Laptop' },
  { id: 2, name: 'Phone' },
  { id: 3, name: 'Headphones' },
  { id: 4, name: 'Keyboard' },
  { id: 5, name: 'Mouse' }
])

const dropdown = ref(null)

/* Live filtering */
const filteredProducts = computed(() => {
  return products.value.filter(product =>
    product.name.toLowerCase().includes(search.value.toLowerCase())
  )
})

/* Runs after DOM updates */
onUpdated(() => {
  console.log('Filtered results:', filteredProducts.value)

  if (dropdown.value) {
    console.log('Dropdown height:', dropdown.value.offsetHeight)
  }
})
</script>

<style scoped>
.search-container {
  width: 300px;
}

input {
  width: 100%;
  padding: 8px;
}

ul {
  border: 1px solid #ccc;
  margin-top: 5px;
}

li {
  padding: 6px;
}
</style>
