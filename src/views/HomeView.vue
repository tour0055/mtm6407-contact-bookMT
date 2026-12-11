<script setup>
import { ref, computed } from 'vue'
import { getContacts } from '../contacts.js'

const contacts = ref(getContacts())
const search = ref('')

const filteredContacts = computed(() => {
  return contacts.value
    .filter(contact =>
      `${contact.firstName} ${contact.lastName}`
        .toLowerCase()
        .includes(search.value.toLowerCase())
    )
    .sort((a, b) => a.lastName.localeCompare(b.lastName))
})
</script>

<template>
  <h1>Contact Book</h1>

  <RouterLink to="/add">Add Contact</RouterLink>

  <input
    v-model="search"
    placeholder="Search contacts..."
  />

  <p v-if="filteredContacts.length === 0">
    No contacts found.
  </p>

  <ul>
    <li v-for="contact in filteredContacts" :key="contact.id">
      <RouterLink :to="`/contact/${contact.id}`">
        {{ contact.firstName }} {{ contact.lastName }}
      </RouterLink>
    </li>
  </ul>
</template>