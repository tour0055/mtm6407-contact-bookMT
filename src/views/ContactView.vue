<script setup>
import { useRoute, useRouter } from 'vue-router'
import { getContacts, saveContacts } from '../contacts.js'

const route = useRoute()
const router = useRouter()

const contacts = getContacts()

const contact = contacts.find(
  contact => contact.id === Number(route.params.id)
)

function deleteContact() {
  if (confirm('Delete this contact?')) {
    const updatedContacts = contacts.filter(
      item => item.id !== contact.id
    )

    saveContacts(updatedContacts)
    router.push('/')
  }
}
</script>

<template>
  <div v-if="contact">
    <h1>{{ contact.firstName }} {{ contact.lastName }}</h1>

    <p><strong>First Name:</strong> {{ contact.firstName }}</p>
    <p><strong>Last Name:</strong> {{ contact.lastName }}</p>
    <p><strong>Email:</strong> {{ contact.email }}</p>
    <p><strong>Phone:</strong> {{ contact.phone }}</p>

    <RouterLink :to="`/edit/${contact.id}`">
      Edit Contact
    </RouterLink>

    <button @click="deleteContact">
      Delete Contact
    </button>
  </div>

  <p v-else>Contact not found.</p>

  <RouterLink to="/">Back to Contacts</RouterLink>
</template>