<script setup>
import LogoMark from './components/LogoMark.vue'

const services = [
  {
    title: 'Automatización de tareas',
    tag: 'Procesos',
    icon: '⚙️',
    description: 'Elimino tareas repetitivas y las convierto en flujos simples y automáticos.',
  },
  {
    title: 'Bots de WhatsApp',
    tag: 'Atención',
    icon: '💬',
    description: 'Respuestas automáticas, captura de datos y organización de solicitudes.',
  },
  {
    title: 'Reportes automáticos',
    tag: 'Excel / PDF',
    icon: '📊',
    description: 'Reportes, planillas y documentos listos para enviar sin trabajo manual.',
  },
  {
    title: 'Correos inteligentes',
    tag: 'Email',
    icon: '✉️',
    description: 'Correos, recordatorios y notificaciones automáticas para tus clientes.',
  },
]
</script>

<template>
  <main class="relative min-h-screen overflow-hidden bg-[#f7f2ff] text-slate-900">
    <!-- FONDO -->
    <div class="absolute inset-0 -z-10">
      <div class="absolute inset-0 bg-[radial-gradient(circle_at_top_left,#f0abfc_0,#ddd6fe_26%,#e0f2fe_55%,#fff7ed_100%)]"></div>
      <div class="absolute left-[-8rem] top-[-8rem] h-80 w-80 rounded-full bg-fuchsia-300/40 blur-3xl"></div>
      <div class="absolute right-[-6rem] bottom-[-8rem] h-96 w-96 rounded-full bg-sky-300/40 blur-3xl"></div>
      <div class="absolute inset-0 opacity-[0.06] bg-[radial-gradient(#111827_1px,transparent_1px)] [background-size:18px_18px]"></div>
    </div>

    <!-- NAVBAR -->
    <header class="border-b border-white/60 bg-white/65 backdrop-blur-xl">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-6 py-3">
        <LogoMark />

        <nav class="hidden items-center gap-6 text-xs font-bold text-slate-600 md:flex">
          <a href="#servicios" class="hover:text-fuchsia-600">Servicios</a>
          <a href="#contacto" class="hover:text-fuchsia-600">Contacto</a>
        </nav>

        <a
          href="#contacto"
          class="rounded-full bg-slate-950 px-5 py-2 text-xs font-black text-white shadow-lg shadow-slate-900/20 transition hover:-translate-y-0.5 hover:bg-fuchsia-600"
        >
          Cotizar
        </a>
      </div>
    </header>

    <!-- CONTENIDO COMPACTO -->
    <section class="mx-auto grid max-w-7xl gap-8 px-6 py-8 lg:grid-cols-[1fr_0.9fr] lg:items-center">
      <!-- HERO -->
      <div>
        <span class="inline-flex rounded-full border border-fuchsia-200 bg-white/80 px-4 py-2 text-xs font-black text-fuchsia-700 shadow-sm">
          Automatizaciones simples para negocios ocupados
        </span>

        <h1 class="mt-5 max-w-2xl text-4xl font-black leading-[0.95] tracking-tight text-slate-950 sm:text-5xl xl:text-6xl">
          Menos tareas manuales. Más tiempo para vender.
        </h1>

        <p class="mt-5 max-w-xl text-sm leading-6 text-slate-700 sm:text-base">
          Diseño automatizaciones para ahorrar horas de trabajo: bots, reportes,
          correos, organización de datos y procesos internos.
        </p>

        <div class="mt-6 flex flex-col gap-3 sm:flex-row">
          <a
            href="#servicios"
            class="rounded-2xl bg-gradient-to-r from-fuchsia-600 to-indigo-600 px-6 py-3 text-center text-sm font-black text-white shadow-xl shadow-fuchsia-500/25 transition hover:-translate-y-1"
          >
            Ver servicios
          </a>

          <a
            href="https://wa.me/569XXXXXXXX"
            target="_blank"
            class="rounded-2xl border border-white/80 bg-white/80 px-6 py-3 text-center text-sm font-black text-slate-800 shadow-sm transition hover:-translate-y-1"
          >
            Hablar por WhatsApp
          </a>
        </div>
      </div>

      <!-- PANEL TIPO APP -->
      <div class="rounded-[2rem] border border-white/70 bg-slate-950 p-4 shadow-2xl shadow-indigo-900/20">
        <div class="mb-3 flex items-center justify-between">
          <div class="flex gap-2">
            <span class="h-3 w-3 rounded-full bg-red-400"></span>
            <span class="h-3 w-3 rounded-full bg-yellow-400"></span>
            <span class="h-3 w-3 rounded-full bg-green-400"></span>
          </div>
          <span class="rounded-full bg-white/10 px-3 py-1 text-[0.65rem] font-bold text-white/70">
            workflow.js
          </span>
        </div>

        <div class="rounded-3xl bg-slate-900 p-5 font-mono text-xs text-slate-200 sm:text-sm">
          <p class="text-cyan-300">const automatizacion = {{ '{' }}</p>
          <div class="mt-4 space-y-2 pl-4">
            <p><span class="text-fuchsia-300">problema:</span> "tareas repetitivas",</p>
            <p><span class="text-fuchsia-300">solucion:</span> "flujo automático",</p>
            <p><span class="text-fuchsia-300">beneficio:</span> "más tiempo libre"</p>
          </div>
          <p class="mt-2 text-cyan-300">{{ '}' }}</p>

          <div class="mt-5 rounded-2xl border border-emerald-400/20 bg-emerald-400/10 p-4 text-emerald-300">
            ✓ Lista para usar en tu negocio
          </div>
        </div>
      </div>
    </section>

    <!-- SERVICIOS -->
    <section id="servicios" class="mx-auto max-w-7xl px-6 pb-6">
      <div class="mb-5 flex items-end justify-between gap-4">
        <div>
          <p class="text-xs font-black uppercase tracking-widest text-fuchsia-600">Servicios</p>
          <h2 class="mt-1 text-2xl font-black text-slate-950 sm:text-3xl">
            Automatizaciones que puedes vender
          </h2>
        </div>
      </div>

      <div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
        <article
          v-for="service in services"
          :key="service.title"
          class="group relative overflow-hidden rounded-3xl border border-white/80 bg-white/75 p-5 shadow-lg shadow-indigo-100/60 backdrop-blur transition hover:-translate-y-2 hover:bg-white hover:shadow-2xl hover:shadow-fuchsia-200/60"
        >
          <div class="absolute right-[-1.5rem] top-[-1.5rem] h-20 w-20 rounded-full bg-gradient-to-br from-fuchsia-200 to-indigo-200 opacity-70"></div>

          <div class="relative">
            <div class="mb-4 flex items-center justify-between">
              <span class="grid h-11 w-11 place-items-center rounded-2xl bg-gradient-to-br from-fuchsia-500 to-indigo-600 text-xl shadow-lg shadow-fuchsia-300">
                {{ service.icon }}
              </span>

              <span class="rounded-full bg-fuchsia-50 px-3 py-1 text-[0.65rem] font-black text-fuchsia-700">
                {{ service.tag }}
              </span>
            </div>

            <h3 class="text-base font-black text-slate-950">
              {{ service.title }}
            </h3>

            <p class="mt-2 text-xs leading-5 text-slate-600">
              {{ service.description }}
            </p>

            <button class="mt-4 rounded-full bg-slate-950 px-4 py-2 text-xs font-black text-white transition group-hover:bg-fuchsia-600">
              Ver detalle →
            </button>
          </div>
        </article>
      </div>
    </section>

    <!-- CONTACTO COMPACTO -->
    <section id="contacto" class="mx-auto max-w-7xl px-6 pb-6">
      <div class="flex flex-col items-center justify-between gap-4 rounded-[2rem] bg-gradient-to-r from-slate-950 via-indigo-950 to-fuchsia-700 px-6 py-6 text-center text-white shadow-2xl shadow-fuchsia-300/40 sm:flex-row sm:text-left">
        <div>
          <h2 class="text-2xl font-black">¿Tienes una tarea repetitiva?</h2>
          <p class="mt-1 text-sm text-white/75">
            La convertimos en una automatización clara, útil y fácil de usar.
          </p>
        </div>

        <a
          href="https://wa.me/569XXXXXXXX"
          target="_blank"
          class="rounded-2xl bg-white px-6 py-3 text-sm font-black text-fuchsia-700 shadow-lg transition hover:-translate-y-1"
        >
          Cotizar por WhatsApp
        </a>
      </div>
    </section>
  </main>
</template>