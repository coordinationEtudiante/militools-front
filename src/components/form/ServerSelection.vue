<template>
  <div
    class="server-selection flex flex-col gap-1"
    :class="{
      'rounded-md border border-gray-300 p-1':
        serverSelection === t('custom-server') || helperVisible,
    }"
  >
    <UAlert
      v-if="helperVisible"
      color="info"
      variant="subtle"
      :description="t('server-selection.helper')"
    />
    <div class="flex gap-2">
      <USelect
        v-model="serverSelection"
        :items="serverOptions"
        :placeholder="t('server-selection.placeholder')"
        :disabled="disabled"
        class="flex-1"
      />
      <UButton
        color="info"
        variant="subtle"
        :disabled="disabled"
        aria-label="Afficher l'aide de sélection du serveur"
        @click="toggle"
      >
        <Info class="h-4 w-4" />
      </UButton>
    </div>
    <div v-if="serverSelection === t('custom-server')" class="flex flex-col gap-1">
      <label for="custom-server" class="text-sm font-medium text-gray-700">
        {{ t('input.custom-server') }}
      </label>
      <UInput
        id="custom-server"
        v-model="customServer"
        :placeholder="t('custom-server.placeholder')"
        :color="customServerError ? 'error' : undefined"
        :highlight="customServerError"
        :disabled="disabled"
      >
        <template #leading>
          <Cloud class="h-4 w-4" />
        </template>
      </UInput>
    </div>

    <UAlert
      v-if="customServerError"
      color="error"
      variant="subtle"
      :description="t('custom-server.error-format')"
    />
  </div>
</template>

<script setup lang="ts">
import UAlert from '@nuxt/ui/components/Alert.vue'
import UButton from '@nuxt/ui/components/Button.vue'
import UInput from '@nuxt/ui/components/Input.vue'
import USelect from '@nuxt/ui/components/Select.vue'
import { computed, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { Cloud, Info } from '@lucide/vue'
import { useServerStore } from '@/stores/server.store'

const { t } = useI18n()
const serverStore = useServerStore()

defineProps<{ disabled?: boolean }>()

const urlPattern =
  /^(https:\/\/[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}(\/.*)?)|(http:\/\/\d{1,3}(\.\d{1,3}){3}:\d{1,5}(\/.*)?)$/

const helperVisible = ref(false)
const serverOptions: string[] = [serverStore.defaultServer, t('custom-server')]
const serverSelection = ref(
  serverStore.selectedServer === serverStore.defaultServer
    ? serverStore.defaultServer
    : t('custom-server'),
)
const customServer = ref(
  serverStore.selectedServer === serverStore.defaultServer ? '' : serverStore.selectedServer,
)

if (import.meta.env.MODE === 'development') {
  serverOptions[0] = 'http://127.0.0.1:8080/'
}

const toggle = () => {
  helperVisible.value = !helperVisible.value
}

const finalValue = computed(() => {
  if (serverSelection.value === t('custom-server')) {
    if (customServer.value !== '' && urlPattern.test(customServer.value)) {
      return customServer.value
    }
    return null
  }
  return serverSelection.value || serverOptions[0]!
})

const customServerError = computed(() => {
  if (serverSelection.value !== t('custom-server')) {
    return false
  }

  return customServer.value !== '' && !urlPattern.test(customServer.value)
})

watch(
  [serverSelection, customServer],
  () => {
    if (finalValue.value) {
      serverStore.setServer(finalValue.value)
    }
  },
  { immediate: true },
)
</script>
