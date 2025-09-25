<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Projeto Ecovida</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
</head>
<body class="min-h-screen bg-gradient-to-b from-green-50 to-green-100 text-gray-900 font-sans">
  <!-- Header -->
  <header class="max-w-6xl mx-auto p-6 flex items-center justify-between">
    <div class="flex items-center gap-4">
      <div class="w-14 h-14 rounded-2xl bg-white shadow-md flex items-center justify-center">
        <svg class="w-10 h-10 text-green-600" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
          <path d="M3 12h18" />
          <path d="M12 3v18" />
        </svg>
      </div>
      <div>
        <h1 class="text-lg font-extrabold">Projeto <span class="text-green-700">Ecovida</span></h1>
        <p class="text-sm text-gray-600">Conhecimento é para todos</p>
      </div>
    </div>
    <nav class="hidden md:flex gap-6 items-center">
      <a class="px-4 py-2 rounded-full bg-green-600 text-white text-sm font-semibold" href="#topicos">Minicurso</a>
      <a class="px-4 py-2 text-sm text-gray-700 hover:text-green-700" href="#recursos">Recursos</a>
      <a class="px-4 py-2 text-sm text-gray-700 hover:text-green-700" href="#sobre">Sobre</a>
    </nav>
  </header>

  <!-- Hero -->
  <main class="max-w-6xl mx-auto p-6 grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
    <section>
      <div class="inline-block bg-white rounded-full px-4 py-2 shadow-sm text-sm font-extrabold">CONHECIMENTO É PARA TODOS!</div>
      <h2 class="mt-6 text-4xl md:text-5xl font-extrabold tracking-tight">Aprenda sustentabilidade e inteligência artificial com vídeos curtos e gratuitos.</h2>
      <p class="mt-4 text-gray-700 leading-relaxed">Junte-se a estudantes de engenharia no Projeto Ecovida: mini-aulas práticas, materiais para impressão, workshop ao vivo e um kit de sementes para incentivar a preservação do meio ambiente.</p>
      <div class="mt-6 flex gap-4">
        <a href="#topicos" class="inline-flex items-center gap-3 bg-green-600 hover:bg-green-700 text-white px-5 py-3 rounded-2xl font-semibold shadow">Acesse o minicurso</a>
        <a href="#video" class="inline-flex items-center gap-2 px-4 py-3 rounded-2xl border border-green-600 text-green-700 font-semibold">Assista - vídeo curto</a>
      </div>
      <div class="mt-6 flex flex-wrap gap-4 items-center">
        <div class="bg-white/60 px-3 py-2 rounded-xl shadow-sm">100% GRATUITO</div>
        <div class="bg-white/60 px-3 py-2 rounded-xl shadow-sm">Vídeos curtos e simples</div>
        <div class="bg-white/60 px-3 py-2 rounded-xl shadow-sm">Kit de sementes incluso</div>
      </div>
      <form class="mt-8 flex gap-3 items-center">
        <input placeholder="Seu melhor e-mail" class="px-4 py-3 rounded-xl flex-1 border border-green-200 focus:outline-none" />
        <button type="submit" class="px-5 py-3 rounded-xl bg-green-700 text-white font-semibold">Quero participar</button>
      </form>
      <p class="mt-4 text-sm text-gray-500">Acesse com o QR code no panfleto ou use o link para começar agora.</p>
    </section>

    <!-- Card -->
    <section class="flex flex-col items-center gap-6">
      <div class="w-full bg-gradient-to-br from-green-50 to-white rounded-2xl shadow-lg p-6">
        <div class="rounded-lg overflow-hidden grid md:grid-cols-2">
          <div class="p-6 flex flex-col justify-between">
            <div>
              <h3 class="text-2xl font-extrabold">Projeto Ecovida</h3>
              <p class="mt-3 text-gray-600">Conscientização, sustentabilidade e conhecimento combinando meio ambiente e inteligência artificial.</p>
            </div>
            <div class="mt-6">
              <a href="#recursos" class="inline-block px-4 py-2 rounded-full bg-green-600 text-white font-semibold">Veja recursos</a>
            </div>
          </div>
          <div class="p-6 bg-green-700 text-white flex flex-col justify-between">
            <div>
              <h4 class="font-bold">Apoie o planeta</h4>
              <p class="mt-2 text-sm opacity-90">Materiais simples — vídeos curtos — aprendizado prático</p>
            </div>
            <div class="mt-4 flex gap-3">
              <div class="bg-white/10 px-3 py-2 rounded">QR</div>
              <div class="bg-white/10 px-3 py-2 rounded">Seed kit</div>
            </div>
          </div>
        </div>
      </div>
      <div class="w-full grid grid-cols-1 md:grid-cols-2 gap-4">
        <div class="p-4 rounded-lg bg-white shadow-sm">
          <h5 class="font-bold">Minicurso gratuito</h5>
          <p class="text-sm text-gray-600 mt-2">Tópicos curtos sobre sustentabilidade, engenharia ambiental e inteligência artificial.</p>
        </div>
        <div class="p-4 rounded-lg bg-white shadow-sm">
          <h5 class="font-bold">Recursos</h5>
          <p class="text-sm text-gray-600 mt-2">Guias, código de exemplo e QR codes para acessar materiais impressos.</p>
        </div>
      </div>
    </section>

    <!-- Tópicos -->
    <section id="topicos" class="col-span-1 md:col-span-2 mt-6">
      <h3 class="text-2xl font-extrabold text-center">Minicurso — Tópicos Ecovida</h3>
      <div class="mt-8 grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="p-6 rounded-2xl bg-white shadow-md hover:shadow-lg transition text-center">
          <div class="w-20 h-20 mx-auto bg-green-100 rounded-full flex items-center justify-center mb-4">
            <span class="text-3xl">🌱</span>
          </div>
          <h4 class="font-bold text-lg">Bem-vindo ao Ecovida</h4>
          <p class="text-sm text-gray-600 mt-2">Introdução ao projeto e à importância do conhecimento acessível para todos.</p>
        </div>
        <div class="p-6 rounded-2xl bg-white shadow-md hover:shadow-lg transition text-center">
          <div class="w-20 h-20 mx-auto bg-green-100 rounded-full flex items-center justify-center mb-4">
            <span class="text-3xl">🌍</span>
          </div>
          <h4 class="font-bold text-lg">Engenharia Ambiental em Ação</h4>
          <p class="text-sm text-gray-600 mt-2">Explicações simples sobre sustentabilidade, preservação e impacto positivo no meio ambiente.</p>
        </div>
        <div class="p-6 rounded-2xl bg-white shadow-md hover:shadow-lg transition text-center">
          <div class="w-20 h-20 mx-auto bg-green-100 rounded-full flex items-center justify-center mb-4">
            <span class="text-3xl">🤖</span>
          </div>
          <h4 class="font-bold text-lg">Inteligência Artificial Sustentável</h4>
          <p class="text-sm text-gray-600 mt-2">Introdução à IA feita por engenheiros de computação, mostrando como a tecnologia pode apoiar soluções ambientais.</p>
        </div>
      </div>
    </section>

    <!-- Recursos -->
    <section id="recursos" class="col-span-1 md:col-span-2 mt-8 grid md:grid-cols-2 gap-8">
      <div>
        <h3 class="text-2xl font-extrabold">Recursos</h3>
        <p class="mt-3 text-gray-600">Guias, plantas, links rápidos e o QR code para o material impresso.</p>
        <div class="mt-4 grid grid-cols-2 gap-3">
          <a class="p-3 rounded-lg bg-white shadow-sm">Guia rápido</a>
          <a class="p-3 rounded-lg bg-white shadow-sm">Código exemplo</a>
          <a class="p-3 rounded-lg bg-white shadow-sm">Lista de materiais</a>
          <a class="p-3 rounded-lg bg-white shadow-sm">PDF para imprimir</a>
        </div>
        <div class="mt-6 flex items-center gap-4">
          <div class="w-36 h-36 rounded-lg bg-white shadow-inner flex items-center justify-center">QR<br/>CODE</div>
          <div>
            <h5 class="font-bold">Escaneie o QR</h5>
            <p class="text-sm text-gray-600">Use a câmera do seu telefone para acessar direto no seu celular.</p>
          </div>
        </div>
      </div>
      <div>
        <h3 class="text-2xl font-extrabold">Perguntas frequentes</h3>
        <div class="mt-4 space-y-3">
          <div class="bg-white p-4 rounded-lg shadow-sm">
            <p class="font-semibold">O que é o Projeto Ecovida?</p>
            <p class="mt-2 text-sm text-gray-600">Um projeto de extensão por acadêmicos de engenharia que une sustentabilidade e inteligência artificial, oferecendo minicursos gratuitos e materiais educativos.</p>
          </div>
          <div class="bg-white p-4 rounded-lg shadow-sm">
            <p class="font-semibold">Como acesso os minicursos?</p>
            <p class="mt-2 text-sm text-gray-600">Cadastre seu e-mail, assista aos vídeos curtos na seção de recursos ou escaneie o QR code disponibilizado.</p>
          </div>
          <div class="bg-white p-4 rounded-lg shadow-sm">
            <p class="font-semibold">Os cursos são realmente gratuitos?</p>
            <p class="mt-2 text-sm text-gray-600">Sim — 100% gratuitos e desenvolvidos para serem simples, curtos e acessíveis a todos.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer id="sobre" class="col-span-1 md:col-span-2 mt-12 bg-green-900 text-white rounded-2xl p-6">
      <div class="max-w-6xl mx-auto flex flex-col md:flex-row items-center justify-between gap-4">
        <div>
          <h4 class="text-xl font-extrabold">Junto ao panfleto: sementes da Flor Amor</h4>
          <p class="text-sm opacity-90 mt-2">Perfeito para incentivar a preservação do meio ambiente. Ao participar você aprende e ainda recebe um kit para plantar em casa.</p>
        </div>
        <div class="flex gap-3">
          <a class="px-4 py-2 rounded-lg bg-white text-green-900 font-semibold" href="#">Quero meu kit</a>
          <a class="px-4 py-2 rounded-lg border border-white/30" href="#">Contato</a>
        </div>
      </div>
    </footer>
  </main>
</body>
</html>
