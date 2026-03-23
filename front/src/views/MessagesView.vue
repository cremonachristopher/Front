<script setup>
import { ref, computed, onMounted, nextTick } from 'vue'
import { useRoute } from 'vue-router'
import { useUserStore } from '@/stores/user'
import axios from '@/plugins/axios'

const route = useRoute()
const userStore = useUserStore()

const messageContainer = ref(null)
const newMessage = ref('')
const selectedContactId = ref(null)
const allMessages = ref({})
const isLoadingMessages = ref(false)

const fetchContacts = async () => {
  try {
    const response = await axios.get('/contacts')
    userStore.contacts = response.data
    handleInitialSelection()
  } catch (error) {
    console.error(error)
  }
}

const fetchMessages = async (contactId) => {
  isLoadingMessages.value = true
  try {
    const response = await axios.get(`/messages/${contactId}`)
    allMessages.value[contactId] = response.data
    await scrollToBottom()
  } catch (error) {
    console.error(error)
  } finally {
    isLoadingMessages.value = false
  }
}

const handleInitialSelection = () => {
  const idFromUrl = route.query.contactId
  if (idFromUrl) {
    const parsedId = Number(idFromUrl)
    if (contacts.value.some(c => c.id === parsedId)) {
      selectContact(parsedId)
      return
    }
  }
  if (contacts.value.length > 0) {
    selectContact(contacts.value[0].id)
  }
}

onMounted(() => {
  fetchContacts()
})

const contacts = computed(() => userStore.contacts)

const scrollToBottom = async () => {
  await nextTick()
  if (messageContainer.value) {
    messageContainer.value.scrollTop = messageContainer.value.scrollHeight
  }
}

const selectContact = (id) => { 
    selectedContactId.value = id
    userStore.removeMessageNotification(id)
    fetchMessages(id)
}

const selectedContact = computed(() => 
  contacts.value.find(c => c.id === selectedContactId.value)
)

const deleteCurrentContact = async () => {
  if (!selectedContact.value) return
  if (confirm(`Supprimer ${selectedContact.value.name} ?`)) {
    try {
      await axios.delete(`/contacts/${selectedContactId.value}`)
      userStore.removeContact(selectedContactId.value)
      if (userStore.contacts.length > 0) {
        selectContact(userStore.contacts[0].id)
      } else {
        selectedContactId.value = null
      }
    } catch (error) {
      console.error(error)
    }
  }
}

const sendMessage = async () => {
  if (!newMessage.value.trim() || !selectedContactId.value) return
  const currentId = selectedContactId.value
  const textToSend = newMessage.value
  newMessage.value = ''

  try {
    const response = await axios.post('/messages', {
      receiver_id: currentId,
      content: textToSend
    })
    if (!allMessages.value[currentId]) allMessages.value[currentId] = []
    allMessages.value[currentId].push(response.data)
    await scrollToBottom()
  } catch (error) {
    userStore.addSuccessAlert("Erreur d'envoi")
  }
}
</script>

<template>
  <div class="flex h-full w-full bg-white overflow-hidden">
    <div class="w-80 border-r border-slate-100 flex flex-col flex-shrink-0 bg-slate-50/20">
      <div class="p-6 border-b border-slate-100 bg-white">
        <h2 class="text-xl font-black text-slate-900">Discussions</h2>
      </div>
      <div class="flex-1 overflow-y-auto p-2 space-y-1">
        <button 
          v-for="c in contacts" 
          :key="c.id" 
          @click="selectContact(c.id)"
          class="w-full flex items-center gap-3 p-3 rounded-2xl transition-all text-left group relative"
          :class="selectedContactId === c.id ? 'bg-emerald-600 shadow-lg shadow-emerald-100' : 'hover:bg-white'"
        >
          <div v-if="userStore.notifications?.messages.includes(c.id)" 
            class="absolute top-2 right-2 h-5 w-5 bg-red-500 text-white text-[10px] flex items-center justify-center rounded-full border-2 border-white font-bold z-10 animate-bounce">
            1
          </div>
          <div class="relative flex-shrink-0">
            <img :src="`https://ui-avatars.com/api/?name=${encodeURIComponent(c.name)}&background=random`" class="h-12 w-12 rounded-xl shadow-sm">
            <div v-if="c.status === 'online'" 
              class="absolute -bottom-1 -right-1 h-3.5 w-3.5 border-2 border-white rounded-full"
              :class="selectedContactId === c.id ? 'bg-white' : 'bg-emerald-500'"
            ></div>
          </div>
          <div class="flex-1 min-w-0">
            <span class="text-sm font-bold truncate block" :class="selectedContactId === c.id ? 'text-white' : 'text-slate-800'">
              {{ c.name }}
            </span>
            <span class="text-[10px] truncate block" :class="selectedContactId === c.id ? 'text-emerald-100' : 'text-slate-400'">
              {{ c.role }}
            </span>
          </div>
        </button>
      </div>
    </div>

    <div class="flex-1 flex flex-col min-w-0 bg-slate-50/30">
      <div v-if="selectedContact" class="h-full flex flex-col">
        <div class="h-16 border-b border-slate-100 flex items-center px-6 justify-between flex-shrink-0 bg-white">
          <div class="flex items-center gap-3">
            <img :src="`https://ui-avatars.com/api/?name=${encodeURIComponent(selectedContact.name)}&background=random`" class="h-10 w-10 rounded-lg">
            <div>
              <h3 class="font-bold text-slate-800 text-sm">{{ selectedContact.name }}</h3>
              <p class="text-[10px] font-black uppercase tracking-widest text-emerald-500">
                {{ selectedContact.status === 'online' ? 'En ligne' : 'Hors-ligne' }}
              </p>
            </div>
          </div>
          <button @click="deleteCurrentContact" class="text-slate-300 hover:text-red-500 p-2 transition-colors">
            <i class="fa-solid fa-user-minus"></i>
          </button>
        </div>

        <div ref="messageContainer" class="flex-1 overflow-y-auto p-6 space-y-4">
          <div v-if="isLoadingMessages" class="flex justify-center py-10">
            <i class="fa-solid fa-circle-notch animate-spin text-emerald-600 text-2xl"></i>
          </div>
          <template v-else-if="allMessages[selectedContactId]">
            <div v-for="(m, i) in allMessages[selectedContactId]" :key="i" class="flex" :class="m.isMe ? 'justify-end' : 'justify-start'">
              <div class="max-w-[70%] p-4 text-sm shadow-sm transition-all" :class="m.isMe ? 'bg-emerald-600 text-white rounded-2xl rounded-tr-none' : 'bg-white border border-slate-100 text-slate-700 rounded-2xl rounded-tl-none'">
                {{ m.text }}
                <div class="text-[9px] mt-1 text-right opacity-70">{{ m.time }}</div>
              </div>
            </div>
          </template>
        </div>

        <div class="p-4 border-t border-slate-100 bg-white">
          <form @submit.prevent="sendMessage" class="flex gap-2">
            <input v-model="newMessage" type="text" :placeholder="`Répondre à ${selectedContact.name}...`" class="flex-1 bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-emerald-500 focus:bg-white transition-all shadow-inner">
            <button type="submit" class="bg-emerald-600 text-white px-6 rounded-xl hover:bg-emerald-700 transition-all active:scale-95 shadow-lg shadow-emerald-100">
              <i class="fa-solid fa-paper-plane"></i>
            </button>
          </form>
        </div>
      </div>
      <div v-else class="flex-1 flex flex-col items-center justify-center text-slate-400">
        <i class="fa-regular fa-comments text-4xl mb-4 opacity-20"></i>
        <p>Sélectionnez une discussion pour commencer</p>
      </div>
    </div>
  </div>
</template>