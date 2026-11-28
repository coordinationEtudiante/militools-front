<script setup lang="ts">
import { AtSign, CircleUserRound } from '@lucide/vue'
import UAlert from '@nuxt/ui/components/Alert.vue'
import UContainer from '@nuxt/ui/components/Container.vue'
import UButton from '@nuxt/ui/components/Button.vue'
import UCard from '@nuxt/ui/components/Card.vue'
import UForm from '@nuxt/ui/components/Form.vue'
import UFormField from '@nuxt/ui/components/FormField.vue'
import UInput from '@nuxt/ui/components/Input.vue'
import { computed, reactive, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import { register } from '@/cloud-functions/auth/register'
import InputPassword from '@/components/form/InputPassword.vue'
import InputPhone from '@/components/form/inputPhone.vue'
import ServerSelection from '@/components/form/ServerSelection.vue'
import { router } from '@/router'
import { clearPhone } from '@/tools/phone.utils'
import { check, email, minLength, object, pipe, string } from 'valibot'

const { t } = useI18n()

const schema = object({
  firstName: pipe(
    string(),
    check((value: string) => value.trim().length > 0, t('validation.required')),
  ),
  email: pipe(
    string(),
    check((value: string) => value.trim().length > 0, t('validation.required')),
    email(t('validation.email')),
  ),
  phone: pipe(
    string(),
    check((value: string) => /^\+33[67]\d{8}$/.test(clearPhone(value)), t('validation.phone')),
  ),
  password: pipe(
    string(),
    check((value: string) => value.trim().length > 0, t('validation.required')),
    minLength(5, t('validation.minPasswordLenght')),
  ),
})

type RegisterForm = {
  firstName: string
  phone: string
  email: string
  password: string
}

const state = reactive<RegisterForm>({
  firstName: '',
  phone: '',
  email: '',
  password: '',
})
const selection = ref('')
const creating = ref(false)
const errored = ref<false | number>(false)

const hasError = computed(() => errored.value !== false)

async function createAccount(event: SubmitEvent & { data: RegisterForm }) {
  errored.value = false
  creating.value = true

  try {
    const result = register(
      {
        phone: clearPhone(event.data.phone),
        password: event.data.password,
        name: event.data.firstName,
        email: event.data.email,
      },
      false,
    )

    await result.doFetch()
    errored.value = result.errorCode.value ?? false
  } finally {
    creating.value = false
  }

  if (!hasError.value) {
    router.replace('/auth/login')
  }
}
</script>

<template>
  <UContainer>
    <UCard class="w-full">
      <template #header>
        <h1
          class="mt-2 text-4xl font-semibold tracking-tight text-pretty text-gray-900 sm:text-5xl lg:text-balance"
        >
          {{ t('login.create-account.title') }}
        </h1>
        <p class="mt-6 text-lg/8 text-gray-700">{{ t('login.create-account.subtitle') }}</p>
      </template>
      <UForm :schema="schema" :state="state" class="flex flex-col gap-4" @submit="createAccount">
        <UFormField name="firstName" :label="t('input.firstName')" required>
          <UInput v-model="state.firstName" autocomplete="given-name" class="w-full">
            <template #leading>
              <CircleUserRound :size="16" />
            </template>
          </UInput>
        </UFormField>

        <UFormField name="email" :label="t('input.email')" required>
          <UInput v-model="state.email" type="email" autocomplete="email" class="w-full">
            <template #leading>
              <AtSign :size="16" />
            </template>
          </UInput>
        </UFormField>

        <UFormField name="phone">
          <InputPhone v-model:phone="state.phone" :disabled="creating" />
        </UFormField>

        <UFormField name="password">
          <InputPassword v-model:password="state.password" :disabled="creating" :invalid="false" />
        </UFormField>

        <ServerSelection v-model="selection" :disabled="creating" />

        <UAlert
          v-if="hasError && errored === 409"
          color="error"
          variant="subtle"
          :description="t('error.duplicate-user')"
        />
        <UAlert
          v-else-if="hasError"
          color="error"
          variant="subtle"
          :description="t('error.server-error', { code: errored })"
        />

        <UButton type="submit" :loading="creating" block>
          {{ t('button.create-account') }}
        </UButton>
        <UButton to="/auth/login" color="neutral" variant="outline" :disabled="creating" block>
          {{ t('button.allready-an-account') }}
        </UButton>
      </UForm>
    </UCard>
  </UContainer>
</template>
