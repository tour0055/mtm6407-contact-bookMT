<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { getContacts, saveContacts } from '../contacts.js'

const router = useRouter()

const firstName = ref('')
const lastName = ref('')
const email = ref('')
const phone = ref('')

function addContact() {
  const contacts = getContacts()

  const contact = {
    id: Date.now(),
    firstName: firstName.value,
    lastName: lastName.value,
    email: email.value,
    phone: phone.value
  }

  contacts.push(contact)
  saveContacts(contacts)

  router.push(`/contact/${contact.id}`)
}
</script>

<template>
  <h1>Add Contact</h1>

  <form @submit.prevent="addContact">
    <label>First Name</label>
    <input v-model="firstName" required />

    <label>Last Name</label>
    <input v-model="lastName" required />

    <label>Email</label>
    <input v-model="email" type="email" required />

    <label>Phone</label>
    <input v-model="phone" type="tel" />

    <button type="submit">Save Contact</button>
  </form>

  <RouterLink to="/">Cancel</RouterLink>
</template>