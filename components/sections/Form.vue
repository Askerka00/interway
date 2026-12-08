<script setup lang="ts">
import { reactive, ref, computed } from 'vue'
import emailjs from '@emailjs/browser'
// Импортируем иконки для контактов (outline) и для формы (solid - для акцента)
import { MapPinIcon, PhoneIcon, EnvelopeIcon } from '@heroicons/vue/24/outline'
import { UserIcon as UserIconSolid, EnvelopeIcon as EnvelopeIconSolid, PhoneIcon as PhoneIconSolid, ChatBubbleBottomCenterTextIcon as ChatIconSolid } from '@heroicons/vue/20/solid'

// EmailJS Configuration
const EMAILJS_SERVICE_ID = 'service_x3f1azl'
const EMAILJS_TEMPLATE_ID = 'template_iy6x1vg'
const EMAILJS_PUBLIC_KEY = 'hEtoyndiolNG1XBU3'

const form = reactive({
  from: '',
  to: '',
  cargo: '',
  name: '',
  phone: ''
})

const isLoading = ref(false)
const submitStatus = ref<'idle' | 'success' | 'error'>('idle')
const errorMessage = ref('')

const trackFieldInteraction = (fieldName: string, action: 'focus' | 'blur') => {
  const value = (form as Record<string, string>)[fieldName]
  if (typeof window !== 'undefined') {
    if ((window as any).clarity) {
      (window as any).clarity('event', `form_${fieldName}_${action}`)
    }
    if ((window as any).gtag) {
      (window as any).gtag('event', action === 'focus' ? 'form_start' : 'form_field_interaction', {
        event_category: 'contact_form',
        field_name: fieldName,
        has_value: Boolean(value && value.trim().length > 0)
      })
    }
  }
}

const whatsappQuickUrl = computed(() => {
  const details: string[] = []
  if (form.from) details.push(`• Откуда: ${form.from}`)
  if (form.to) details.push(`• Куда: ${form.to}`)
  if (form.cargo) details.push(`• Груз: ${form.cargo}`)
  if (form.name) details.push(`• Имя: ${form.name}`)
  if (form.phone) details.push(`• Телефон: ${form.phone}`)

  const body = details.length > 0
    ? `Здравствуйте! Хочу рассчитать доставку груза:\n${details.join('\n')}\nПодскажите стоимость и сроки.`
    : 'Здравствуйте! Хочу рассчитать стоимость и сроки доставки груза в INTER WAY.'

  return `https://wa.me/77003003390?text=${encodeURIComponent(body)}`
})

const submitForm = async () => {
  // Лояльная валидация: ключевое — контакт для связи
  if (!form.phone || form.phone.trim().length < 5) {
    errorMessage.value = 'Пожалуйста, укажите ваш контактный номер телефона'
    submitStatus.value = 'error'
    return
  }
  if (!form.name || form.name.trim().length < 2) {
    errorMessage.value = 'Пожалуйста, укажите ваше имя'
    submitStatus.value = 'error'
    return
  }

  isLoading.value = true
  submitStatus.value = 'idle'
  errorMessage.value = ''

  try {
    // Отправка через EmailJS
    await emailjs.send(
      EMAILJS_SERVICE_ID,
      EMAILJS_TEMPLATE_ID,
      {
        from_location: form.from || 'Уточняется при звонке',
        to_location: form.to || 'Казахстан',
        cargo: form.cargo || 'Не указано',
        name: form.name,
        phone: form.phone,
        to_email: 'Inter_way@mail.ru'
      },
      EMAILJS_PUBLIC_KEY
    )

    submitStatus.value = 'success'
    
    // Google Analytics 4 (GA4) Конверсия - generate_lead
    if (typeof window !== 'undefined' && (window as any).gtag) {
      ;(window as any).gtag('event', 'generate_lead', {
        event_category: 'form',
        event_label: 'contact_form_submission',
        value: 1
      })
    }

    // Сброс формы
    form.from = ''
    form.to = ''
    form.cargo = ''
    form.name = ''
    form.phone = ''

    // Сбросить статус через 5 секунд
    setTimeout(() => {
      submitStatus.value = 'idle'
    }, 5000)

  } catch (error) {
    console.error('Ошибка отправки:', error)
    submitStatus.value = 'error'
    errorMessage.value = 'Произошла ошибка при отправке. Попробуйте позже или свяжитесь с нами по телефону.'
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <section class="bg-white py-16 md:py-20 lg:py-28" id="contacts">
    <div class="mx-auto max-w-7xl px-6 lg:px-8">
      
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-x-16 gap-y-12">
        
        <div class="flex flex-col justify-between">
          <div>
            <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">
              Свяжитесь с нами
            </h2>
            <p class="mt-4 text-lg text-gray-600 leading-relaxed">
              Готовы обсудить ваш проект? Напишите нам, мы отвечаем в течение 15 минут в рабочее время. Или используйте мессенджеры для мгновенной связи.
            </p>

            <dl class="mt-10 space-y-6 text-base text-gray-600">
              <div class="flex gap-x-4">
                <div class="flex-none pt-1 text-blue-600">
                  <MapPinIcon class="h-6 w-6" aria-hidden="true" />
                </div>
                <div>
                  <span class="font-semibold text-gray-900">Офис</span><br>
                  ТОО "INTER WAY"<br>
                  г. Алматы, Медеуский район,<br>ул. Кунаева, дом 32
                </div>
              </div>

              <div class="flex gap-x-4">
                <div class="flex-none pt-1 text-blue-600">
                  <PhoneIcon class="h-6 w-6" aria-hidden="true" />
                </div>
                <div>
                  <span class="font-semibold text-gray-900">Телефон</span><br>
                  <a href="tel:+77003003390" class="hover:text-blue-500 transition-colors">
                    +7 700 300 3390
                  </a>
                </div>
              </div>

              <div class="flex gap-x-4">
                <div class="flex-none pt-1 text-blue-600">
                  <EnvelopeIcon class="h-6 w-6" aria-hidden="true" />
                </div>
                <div>
                  <span class="font-semibold text-gray-900">Электронная почта</span><br>
                  <a href="mailto:Inter_way@mail.ru" class="hover:text-blue-500 transition-colors">
                    Inter_way@mail.ru
                  </a>
                </div>
              </div>
            </dl>
          </div>

          <div class="mt-10 lg:mt-0">
             <p class="text-sm font-semibold text-gray-900 mb-4">Быстрая связь в мессенджерах:</p>
             <div class="flex gap-4">
               <a href="https://t.me/+77003003390" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 rounded-lg bg-blue-50 px-4 py-2.5 text-sm font-semibold text-blue-700 transition-colors hover:bg-blue-100">
                 <svg class="h-5 w-5" fill="currentColor" viewBox="0 0 24 24"><path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 11.944 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/></svg>
                 Telegram
               </a>
                <a href="https://wa.me/77003003390" target="_blank" class="flex items-center gap-2 rounded-lg bg-green-50 px-4 py-2.5 text-sm font-semibold text-green-700 transition-colors hover:bg-green-100">
                  <svg class="h-5 w-5" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.008-.57-.008-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/></svg>
                  WhatsApp
                </a>
              </div>
          </div>
        </div>

        <form @submit.prevent="submitForm" data-clarity-unmask="true" class="rounded-2xl bg-white p-6 sm:p-8 shadow-lg ring-1 ring-gray-200">
          <div class="grid grid-cols-1 gap-y-4">
            
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="from" class="block text-sm font-semibold leading-6 text-gray-900">Откуда</label>
                <div class="relative mt-1.5">
                  <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3">
                    <MapPinIcon class="h-5 w-5 text-gray-400" aria-hidden="true" />
                  </div>
                  <input 
                    type="text" 
                    name="from" 
                    id="from" 
                    data-clarity-unmask="true"
                    v-model="form.from"
                    @focus="trackFieldInteraction('from', 'focus')"
                    @blur="trackFieldInteraction('from', 'blur')"
                    class="block w-full rounded-md border-0 py-2 pl-10 pr-3.5 text-gray-900 shadow-sm ring-1 ring-inset ring-gray-300 placeholder:text-gray-400 focus:ring-2 focus:ring-inset focus:ring-blue-600 sm:text-sm sm:leading-6 transition-shadow"
                    placeholder="г. Алматы, Казахстан"
                  >
                </div>
              </div>

              <div>
                <label for="to" class="block text-sm font-semibold leading-6 text-gray-900">Куда</label>
                <div class="relative mt-1.5">
                  <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3">
                    <MapPinIcon class="h-5 w-5 text-gray-400" aria-hidden="true" />
                  </div>
                  <input 
                    type="text" 
                    name="to" 
                    id="to" 
                    data-clarity-unmask="true"
                    v-model="form.to"
                    @focus="trackFieldInteraction('to', 'focus')"
                    @blur="trackFieldInteraction('to', 'blur')"
                    class="block w-full rounded-md border-0 py-2 pl-10 pr-3.5 text-gray-900 shadow-sm ring-1 ring-inset ring-gray-300 placeholder:text-gray-400 focus:ring-2 focus:ring-inset focus:ring-blue-600 sm:text-sm sm:leading-6 transition-shadow"
                    placeholder="Москва, Россия"
                  >
                </div>
              </div>
            </div>

            <div>
              <label for="cargo" class="block text-sm font-semibold leading-6 text-gray-900">Опишите груз</label>
              <div class="relative mt-1.5">
                <div class="pointer-events-none absolute inset-y-0 left-0 flex items-start pt-2.5 pl-3">
                  <ChatIconSolid class="h-5 w-5 text-gray-400" aria-hidden="true" />
                </div>
                <textarea 
                  name="cargo" 
                  id="cargo" 
                  rows="2" 
                  data-clarity-unmask="true"
                  v-model="form.cargo"
                  @focus="trackFieldInteraction('cargo', 'focus')"
                  @blur="trackFieldInteraction('cargo', 'blur')"
                  class="block w-full rounded-md border-0 py-2 pl-10 pr-3.5 text-gray-900 shadow-sm ring-1 ring-inset ring-gray-300 placeholder:text-gray-400 focus:ring-2 focus:ring-inset focus:ring-blue-600 sm:text-sm sm:leading-6 transition-shadow"
                  placeholder="Вес, габариты, тип груза, особые требования"
                ></textarea>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="name" class="block text-sm font-semibold leading-6 text-gray-900">Имя</label>
                <div class="relative mt-1.5">
                  <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3">
                    <UserIconSolid class="h-5 w-5 text-gray-400" aria-hidden="true" />
                  </div>
                  <input 
                    type="text" 
                    name="name" 
                    id="name" 
                    data-clarity-unmask="true"
                    v-model="form.name"
                    @focus="trackFieldInteraction('name', 'focus')"
                    @blur="trackFieldInteraction('name', 'blur')"
                    class="block w-full rounded-md border-0 py-2 pl-10 pr-3.5 text-gray-900 shadow-sm ring-1 ring-inset ring-gray-300 placeholder:text-gray-400 focus:ring-2 focus:ring-inset focus:ring-blue-600 sm:text-sm sm:leading-6 transition-shadow"
                    placeholder="Иван Иванов"
                  >
                </div>
              </div>

              <div>
                <label for="phone" class="block text-sm font-semibold leading-6 text-gray-900">Телефон</label>
                <div class="relative mt-1.5">
                  <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3">
                    <PhoneIconSolid class="h-5 w-5 text-gray-400" aria-hidden="true" />
                  </div>
                  <input 
                    type="tel" 
                    name="phone" 
                    id="phone" 
                    data-clarity-unmask="true"
                    v-model="form.phone"
                    @focus="trackFieldInteraction('phone', 'focus')"
                    @blur="trackFieldInteraction('phone', 'blur')"
                    class="block w-full rounded-md border-0 py-2 pl-10 pr-3.5 text-gray-900 shadow-sm ring-1 ring-inset ring-gray-300 placeholder:text-gray-400 focus:ring-2 focus:ring-inset focus:ring-blue-600 sm:text-sm sm:leading-6 transition-shadow" 
                    placeholder="+7 (___) ___-__-__"
                  >
                </div>
              </div>
            </div>
            
            <!-- Сообщение об успехе -->
            <div v-if="submitStatus === 'success'" class="rounded-lg bg-green-50 p-4 ring-1 ring-green-200">
              <div class="flex items-center gap-3">
                <svg class="h-5 w-5 text-green-600" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.857-9.809a.75.75 0 00-1.214-.882l-3.483 4.79-1.88-1.88a.75.75 0 10-1.06 1.061l2.5 2.5a.75.75 0 001.137-.089l4-5.5z" clip-rule="evenodd" />
                </svg>
                <p class="text-sm font-medium text-green-800">Заявка успешно отправлена! Мы свяжемся с вами в ближайшее время.</p>
              </div>
            </div>

            <!-- Сообщение об ошибке -->
            <div v-if="submitStatus === 'error'" class="rounded-lg bg-red-50 p-4 ring-1 ring-red-200">
              <div class="flex items-center gap-3">
                <svg class="h-5 w-5 text-red-600" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.28 7.22a.75.75 0 00-1.06 1.06L8.94 10l-1.72 1.72a.75.75 0 101.06 1.06L10 11.06l1.72 1.72a.75.75 0 101.06-1.06L11.06 10l1.72-1.72a.75.75 0 00-1.06-1.06L10 8.94 8.28 7.22z" clip-rule="evenodd" />
                </svg>
                <p class="text-sm font-medium text-red-800">{{ errorMessage }}</p>
              </div>
            </div>

            <div class="mt-2 space-y-4">
              <button 
                type="submit" 
                :disabled="isLoading"
                :class="[
                  'block w-full rounded-md px-3.5 py-3 text-center text-sm font-semibold text-white shadow-sm transition-all duration-200 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600',
                  isLoading ? 'bg-blue-400 cursor-not-allowed' : 'bg-blue-600 hover:bg-blue-500 cursor-pointer'
                ]"
              >
                <span v-if="isLoading" class="flex items-center justify-center gap-2">
                  <svg class="h-5 w-5 animate-spin" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                  </svg>
                  Отправка...
                </span>
                <span v-else>Отправить заявку менеджерам</span>
              </button>

              <div class="relative flex items-center justify-center py-1">
                <div class="w-full border-t border-gray-200"></div>
                <span class="bg-white px-3 text-[11px] font-semibold text-gray-400 uppercase tracking-wider shrink-0">или в 1 клик</span>
                <div class="w-full border-t border-gray-200"></div>
              </div>

              <a
                :href="whatsappQuickUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="flex w-full items-center justify-center gap-2.5 rounded-md bg-[#25D366] px-3.5 py-3 text-center text-sm font-semibold text-white shadow-sm transition-all duration-200 hover:bg-[#20bd5a] hover:shadow-md cursor-pointer"
              >
                <svg class="h-5 w-5 fill-current shrink-0" viewBox="0 0 24 24">
                  <path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448l-6.305 1.654zm6.597-3.807c1.676.995 3.276 1.591 5.392 1.592 5.448 0 9.886-4.434 9.889-9.885.002-5.462-4.415-9.89-9.881-9.892-5.452 0-9.887 4.434-9.889 9.884-.001 2.225.651 3.891 1.746 5.634l-.999 3.648 3.742-.981zm11.387-5.464c-.074-.124-.272-.198-.57-.347-.297-.149-1.758-.868-2.031-.967-.272-.099-.47-.149-.669.149-.198.297-.768.967-.941 1.165-.173.198-.347.223-.644.074-.297-.149-1.255-.462-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.297-.347.446-.521.151-.172.2-.296.3-.495.099-.198.05-.372-.025-.521-.075-.148-.669-1.611-.916-2.206-.242-.579-.487-.501-.669-.51l-.57-.01c-.198 0-.52.074-.792.372s-1.04 1.016-1.04 2.479 1.065 2.876 1.213 3.074c.149.198 2.095 3.2 5.076 4.487.709.306 1.263.489 1.694.626.712.226 1.36.194 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.695.248-1.29.173-1.414z"/>
                </svg>
                <span>Быстрый расчет в WhatsApp</span>
              </a>

              <p class="mt-3 text-xs text-gray-500 text-center">
                Нажимая кнопку, вы соглашаетесь с нашей <NuxtLink to="/privacy" class="text-blue-600 hover:underline">политикой конфиденциальности</NuxtLink>.
              </p>
            </div>

          </div>
        </form>

      </div>
    </div>
  </section>
</template>
