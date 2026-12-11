<script setup>
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { getContacts, saveContacts } from '../contacts.js'

const route = useRoute()
const router = useRouter()

const contacts = getContacts()

const contact = contacts.find(
  item => item.id === Number(route.params.id)
)

const firstName = ref(contact?.firstName || '')
const lastName = ref(contact?.lastName || '')
const email = ref(contact?.email || '')
const phone = ref(contact?.phone || '')

function updateContact() {
  contact.firstName = firstName.value
  contact.lastName = lastName.value
  contact.email = email.value
  contact.phone = phone.value

  saveContacts(contacts)

  router.push(`/contact/${contact.id}`)
}
</script>

<template>
  <h1>Edit Contact</h1>

  <form v-if="contact" @submit.prevent="updateContact">
    <label>First Name</label>
    <input v-model="firstName" required />

    <label>Last Name</label>
    <input v-model="lastName" required />

    <label>Email</label>
    <input v-model="email" type="email" required />

    <label>Phone</label>
    <input v-model="phone" type="tel" />

    <button type="submit">Update Contact</button>
  </form>

  <p v-else>Contact not found.</p>

  <RouterLink to="/">Cancel</RouterLink>
</template>