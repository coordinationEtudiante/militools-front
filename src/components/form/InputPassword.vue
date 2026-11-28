<script setup lang="ts">
import { Eye, EyeOff, KeyRound } from '@lucide/vue'
import UButton from '@nuxt/ui/components/Button.vue'
import UInput from '@nuxt/ui/components/Input.vue'
import { ref } from 'vue'
import { useI18n } from 'vue-i18n'

const password = defineModel<string>('password', { required: true })
defineProps<{ disabled: boolean; invalid: boolean }>()

const { t } = useI18n()
const visible = ref(false)
</script>

<template>
  <div class="flex flex-col gap-1">
    <label for="password" class="text-sm font-medium text-gray-700">{{
      t('input.password')
    }}</label>
    <UInput
      id="password"
      v-model="password"
      :type="visible ? 'text' : 'password'"
      :disabled
      :color="invalid ? 'error' : undefined"
      :highlight="invalid"
      autocomplete="current-password"
    >
      <template #leading>
        <KeyRound :size="15" />
      </template>
      <template #trailing>
        <UButton
          color="neutral"
          variant="link"
          size="xs"
          :aria-label="visible ? 'Masquer le mot de passe' : 'Afficher le mot de passe'"
          @click="visible = !visible"
        >
          <EyeOff v-if="visible" :size="16" />
          <Eye v-else :size="16" />
        </UButton>
      </template>
    </UInput>
  </div>
</template>
