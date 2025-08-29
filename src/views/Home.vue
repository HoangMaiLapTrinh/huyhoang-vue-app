<script setup>
import DefaultLayout from '../layouts/DefaultLayout.vue'
import Header from '../components/Header.vue'
import About from '../components/About.vue'
import Footer from '../components/Footer.vue'

import TextInput from '../components/form/TextInput.vue'
import NumberInput from '../components/form/NumberInput.vue'
import SelectInput from '../components/form/SelectInput.vue'
import Submit from '../components/form/Submit.vue'

import { useAuthStore } from '../stores/auth'
import { useUserStore } from '../stores/user'
import { storeToRefs } from 'pinia'
import { useCounter } from '../composables/useCounter'

import { defineAsyncComponent, shallowRef, onMounted, reactive, computed } from 'vue'
import useVuelidate from '@vuelidate/core'
import { required, email } from '@vuelidate/validators'

const form = reactive({
  firstName: '',
  lastName: '',
  age: null,
  gender: '',
  email: ''
})

const rules = {
  firstName: { required },
  lastName:  { required },
  age:       { required },
  gender:    { required },
  email:     { required, email }
}
const v$ = useVuelidate(rules, form)
const fullName = computed(() => `${form.firstName} ${form.lastName}`.trim())

const submit = async () => {
  const ok = await v$.value.$validate()
  if (!ok) return alert('Form is invalid!')
  alert(`Submitted: ${fullName.value} | ${form.age} | ${form.gender} | ${form.email}`)
}


const layout = [
  { type: 'text',   key: 'firstName', props: { label: 'Firstname' } },
  { type: 'text',   key: 'lastName',  props: { label: 'Lastname' } },
  { type: 'number', key: 'age',       props: { label: 'Tuổi', min: 1 } },
  { type: 'select', key: 'gender',    props: { label: 'Giới tính', options: ['Nam', 'Nữ'] } },
  { type: 'text',   key: 'email',     props: { label: 'Email', placeholder: 'you@example.com' } },
  { type: 'submit',                  props: { label: 'Gửi' } }
]

const getComponent = (type) => {
  const map = { text: TextInput, number: NumberInput, select: SelectInput, submit: Submit }
  return map[type] ?? null
}

const dynComp = shallowRef(null)
const loadHeavy = () => {
  dynComp.value = defineAsyncComponent(() => import('../components/Contact.vue'))
}

const { count, increment, decrement } = useCounter()

const auth = useAuthStore()
const userStore = useUserStore()
const { user, token } = storeToRefs(auth)

onMounted(() => {
  if (!user.value) auth.login({ user: { name: 'Mai Lê Huy Hoàng' }, token: 'abc123' })
  userStore.fetchUser()
})
</script>

<template>
  <div>
    <DefaultLayout>
      <Header />
      <span v-if="user">Welcome, {{ user.name }}</span>

      <div>
        <p>{{ count }}</p>
        <button @click="increment">+</button>
        <button @click="decrement">-</button>
      </div>

      <p><strong>Full name:</strong> {{ fullName }}</p>
      <form @submit.prevent="submit">
        <template v-for="(item, i) in layout" :key="i">

          <component
            v-if="item.type !== 'submit'"
            :is="getComponent(item.type)"
            v-model="form[item.key]"
            v-bind="item.props"
          />

          <Submit
            v-else
            :label="item.props.label || 'Submit'"
          />
        </template>
      </form>


      <button @click="loadHeavy">Load Contact Component</button>
      <component :is="dynComp" v-if="dynComp" />

      <About />
      <Footer />
    </DefaultLayout>
  </div>
</template>