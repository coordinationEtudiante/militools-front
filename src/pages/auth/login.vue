<script setup lang="ts">
import UCard from '@nuxt/ui/components/Card.vue'
import UContainer from '@nuxt/ui/components/Container.vue'
import UAlert from '@nuxt/ui/components/Alert.vue'
import UButton from '@nuxt/ui/components/Button.vue'
import UForm from '@nuxt/ui/components/Form.vue'
import UFormField from '@nuxt/ui/components/FormField.vue'
import { isValidPhoneNumber } from 'libphonenumber-js'
import { reactive, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import ServerSelection from '@/components/form/ServerSelection.vue'
import { useUserStore } from '@/stores/user.store'
import { router } from '@/router'
import InputPassword from '@/components/form/InputPassword.vue'
import { login } from '@/cloud-functions/auth/login'
import { check, object, pipe, string } from 'valibot'
import InputPhone from '@/components/form/inputPhone.vue'

const { t } = useI18n()
const userStore = useUserStore()

const connecting = ref(false)
const errored = ref<number>(200)

const schema = object({
  phone: pipe(
    string(),
    check((value: string) => value.trim().length > 0, t('validation.required')),
    check(
      (value: string) => value.trim().length === 0 || isValidPhoneNumber(value),
      t('validation.phone-number'),
    ),
  ),
  password: pipe(
    string(),
    check((value: string) => value.trim().length > 0, t('validation.required')),
  ),
})

type LoginForm = {
  phone: string
  password: string
}

const state = reactive<LoginForm>({
  phone: '',
  password: '',
})

watch([() => state.phone, () => state.password], () => {
  if (errored.value !== 200) errored.value = 200
})

async function loginUser(event: SubmitEvent & { data: LoginForm }) {
  errored.value = 400
  connecting.value = true

  try {
    const result = login(
      {
        phone: event.data.phone,
        password: event.data.password,
      },
      false,
    )

    await result.doFetch()
    errored.value = result.errorCode.value ?? 200
    if (errored.value == 200 && result.data.value !== undefined) {
      const { token, ...user } = result.data.value
      await userStore.login(user, token)
      await router.push('/user/')
    }
  } finally {
    connecting.value = false
  }

  if (errored.value !== 200) {
    console.error('error on login')
    router.replace('/auth/login')
  }
}
</script>

<template>
  <UContainer>
    <UCard class="mx-auto w-full max-w-xl">
      <template #header>
        <h1
          class="mt-2 text-4xl font-semibold tracking-tight text-pretty text-gray-900 sm:text-5xl lg:text-balance"
        >
          {{ t('login.title') }}
        </h1>
        <p class="mt-6 text-lg/8 text-gray-700">{{ t('login.subtitle') }}</p>
      </template>
      <UForm
        :schema="schema"
        :state="state"
        :disabled="userStore.loading"
        novalidate
        class="flex flex-col gap-4"
        @submit="loginUser"
      >
        <UFormField name="phone">
          <InputPhone v-model:phone="state.phone" :disabled="connecting" />
        </UFormField>
        <UFormField v-slot="{ error }" name="password">
          <InputPassword
            v-model:password="state.password"
            :disabled="connecting"
            :invalid="!!error"
          />
        </UFormField>

        <ServerSelection :disabled="userStore.loading || connecting" />
        <UAlert
          v-if="errored !== 200"
          color="error"
          variant="subtle"
          :description="
            errored === 401 ? t('error.login.incorrect') : t('error.login.error', { code: errored })
          "
        />
        <UButton
          type="submit"
          :loading="connecting || userStore.loading"
          :disabled="userStore.loading"
          block
        >
          {{ t('button.connect') }}
        </UButton>
        <UButton
          to="/auth/register"
          color="neutral"
          variant="outline"
          :disabled="userStore.loading || connecting"
          block
        >
          {{ t('button.create-accont') }}
        </UButton>
      </UForm>
    </UCard>
  </UContainer>
</template>
