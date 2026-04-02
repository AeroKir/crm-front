<template>
  <div class="chat-page">
    <div class="chat-card">
      <div class="chat-header">
        <div>
          <h2>Local WebSocket Chat</h2>
          <p>Status: <strong>{{ connectionStatus }}</strong></p>
        </div>

        <div>Online: <strong>{{ onlineCount }}</strong></div>
      </div>

      <div class="join-row">
        <input
          v-model="username"
          :disabled="isConnected"
          placeholder="Enter username"
        >
        <button :disabled="isConnected || !username.trim()" @click="connect">
          Connect
        </button>
        <button :disabled="!isConnected" @click="disconnect">
          Disconnect
        </button>
      </div>

      <div ref="messagesContainer" class="messages">
        <div
          v-for="message in messages"
          :key="message.localId"
          class="message"
          :class="message.kind"
        >
          <template v-if="message.kind === 'chat'">
            <div class="meta">
              <strong>{{ message.username }}</strong>
              <span>{{ formatTime(message.createdAt) }}</span>
            </div>
            <div class="text">{{ message.text }}</div>
          </template>

          <template v-else>
            <div class="system-text">
              {{ message.text }}
            </div>
          </template>
        </div>
      </div>

      <form class="send-row" @submit.prevent="sendMessage">
        <input
          v-model="draft"
          :disabled="!isConnected"
          placeholder="Type a message..."
        >
        <button :disabled="!isConnected || !draft.trim()" type="submit">
          Send
        </button>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
  import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue'

  type ServerEvent
    = | {
      type: 'connected'
      payload: { clientId: string, message: string }
    } | {
      type: 'online_count'
      payload: { count: number }
    } | {
      type: 'system'
      payload: { text: string, createdAt: string }
    } | {
      type: 'chat_message'
      payload: {
        id: string
        text: string
        username: string
        userId: string | null
        createdAt: string
      }
    } | {
      type: 'error'
      payload: { message: string }
    }

  type UiMessage
    = | {
      localId: string
      kind: 'chat'
      text: string
      username: string
      createdAt: string
    } | {
      localId: string
      kind: 'system'
      text: string
      createdAt: string
    }

  const socket = ref<WebSocket | null>(null)
  const username = ref('')
  const draft = ref('')
  const onlineCount = ref(0)
  const messages = ref<UiMessage[]>([])
  const clientId = ref<string | null>(null)
  const messagesContainer = ref<HTMLElement | null>(null)

  const connectionStatus = computed(() => {
    if (!socket.value) return 'disconnected'

    switch (socket.value.readyState) {
      case WebSocket.CONNECTING: {
        return 'connecting'
      }
      case WebSocket.OPEN: {
        return 'connected'
      }
      case WebSocket.CLOSING: {
        return 'closing'
      }
      case WebSocket.CLOSED: {
        return 'closed'
      }
      default: {
        return 'unknown'
      }
    }
  })

  // const isConnected = computed(() => socket.value?.readyState === WebSocket.OPEN)
  const isConnected = ref(false)
  function addSystemMessage (text: string) {
    messages.value.push({
      localId: crypto.randomUUID(),
      kind: 'system',
      text,
      createdAt: new Date().toISOString(),
    })
  }

  function connect () {
    if (socket.value && socket.value.readyState === WebSocket.OPEN) return

    const ws = new WebSocket('ws://localhost:8080')
    socket.value = ws

    ws.addEventListener('open', () => {
      isConnected.value = true

      ws.send(
        JSON.stringify({
          type: 'join',
          payload: {
            username: username.value.trim(),
          },
        }),
      )
    })

    ws.addEventListener('message', event => {
      try {
        const data = JSON.parse(event.data) as ServerEvent

        if (data.type === 'connected') {
          clientId.value = data.payload.clientId
          addSystemMessage(data.payload.message)
          return
        }

        if (data.type === 'online_count') {
          onlineCount.value = data.payload.count
          return
        }

        if (data.type === 'system') {
          messages.value.push({
            localId: crypto.randomUUID(),
            kind: 'system',
            text: data.payload.text,
            createdAt: data.payload.createdAt,
          })
          return
        }

        if (data.type === 'chat_message') {
          messages.value.push({
            localId: data.payload.id,
            kind: 'chat',
            text: data.payload.text,
            username: data.payload.username,
            createdAt: data.payload.createdAt,
          })
          return
        }

        if (data.type === 'error') {
          addSystemMessage(`Error: ${data.payload.message}`)
        }
      } catch {
        addSystemMessage('Received invalid server message')
      }
    })

    ws.addEventListener('close', () => {
      addSystemMessage('Disconnected from server')
    })

    ws.addEventListener('error', () => {
      addSystemMessage('WebSocket connection error')
    })
  }

  function disconnect () {
    socket.value?.close()
    socket.value = null
  }

  function sendMessage () {
    const text = draft.value.trim()

    if (!text || !socket.value || socket.value.readyState !== WebSocket.OPEN) return

    socket.value.send(
      JSON.stringify({
        type: 'chat_message',
        payload: {
          text,
        },
      }),
    )

    draft.value = ''
  }

  function formatTime (value: string) {
    return new Intl.DateTimeFormat('uk-UA', {
      hour: '2-digit',
      minute: '2-digit',
      second: '2-digit',
    }).format(new Date(value))
  }

  watch(
    messages,
    async () => {
      await nextTick()
      if (messagesContainer.value) {
        messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
      }
    },
    { deep: true },
  )

  onBeforeUnmount(() => {
    socket.value?.close()
  })
</script>

<style scoped>
.chat-page {
  min-height: 100vh;
  background: #0f172a;
  padding: 24px;
  color: #e2e8f0;
}

.chat-card {
  max-width: 900px;
  margin: 0 auto;
  background: #111827;
  border: 1px solid #334155;
  border-radius: 16px;
  padding: 20px;
}

.chat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  margin-bottom: 16px;
}

.join-row,
.send-row {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
}

.messages {
  height: 420px;
  overflow-y: auto;
  border: 1px solid #334155;
  border-radius: 12px;
  padding: 12px;
  background: #020617;
  margin-bottom: 16px;
}

.message {
  margin-bottom: 12px;
  padding: 10px 12px;
  border-radius: 10px;
}

.message.chat {
  background: #1e293b;
}

.message.system {
  background: #172554;
  color: #bfdbfe;
}

.meta {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  margin-bottom: 6px;
  color: #94a3b8;
}

.system-text,
.text {
  word-break: break-word;
}

input,
button {
  border-radius: 10px;
  border: 1px solid #475569;
  padding: 10px 12px;
  font-size: 14px;
}

input {
  flex: 1;
  background: #0f172a;
  color: #e2e8f0;
}

button {
  cursor: pointer;
  background: #2563eb;
  color: white;
  border: none;
}

button:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}
</style>
