<script lang="ts">
  import "../app.css";
  import { page } from '$app/stores';
</script>

<div class="min-h-screen flex flex-col bg-[#030712] text-slate-100">
  <nav class="fixed top-4 md:top-8 left-1/2 -translate-x-1/2 z-[100] w-[95%] max-w-4xl">
    <div class="glass rounded-full px-4 md:px-10 py-3 md:py-4 flex justify-between items-center border border-white/10 shadow-2xl backdrop-blur-xl">
      
      <a href="/" class="flex items-center gap-3 group pr-4 shrink-0">
        <div class="w-8 h-8 md:w-10 md:h-10 overflow-hidden rounded-lg group-hover:scale-110 transition-transform duration-300">
          <img 
            src="/logo.png" 
            alt="Logo" 
            class="w-full h-full object-contain"
          />
        </div>
        
        <span class="text-lg md:text-2xl font-black italic tracking-tighter bg-gradient-to-r from-blue-400 to-purple-500 bg-clip-text text-transparent group-hover:brightness-125 transition-all">
          DIETROJ
        </span>
      </a>
      
      <div class="flex gap-x-3 md:gap-x-10 text-[8px] md:text-[10px] font-bold uppercase tracking-[0.1em] md:tracking-[0.2em] items-center">
        <a href="/" class="transition-colors {$page.url.pathname === '/' ? 'text-blue-400' : 'text-slate-400 hover:text-blue-400'}">Home</a>
        <a href="/portfolio" class="transition-colors {$page.url.pathname === '/portfolio' ? 'text-blue-400' : 'text-slate-400 hover:text-blue-400'}">Portfolio</a>
        <a href="/about" class="transition-colors {$page.url.pathname === '/about' ? 'text-blue-400' : 'text-slate-400 hover:text-blue-400'}">About</a>
        <a href="/contact" class="transition-colors {$page.url.pathname === '/contact' ? 'text-blue-400' : 'text-slate-400 hover:text-blue-400'}">Contact</a>
      </div>
    </div>
  </nav>

  <main class="flex-grow">
    <slot />
  </main>

  <footer class="py-10 border-t border-white/5 text-center">
    <div class="glass inline-block px-6 py-2 rounded-full mb-4 border border-white/5">
      <p class="text-[10px] font-mono tracking-[0.3em] uppercase text-slate-500">
        © 2026 <span class="text-blue-400 font-bold">DietRoj</span> • Coding with Purpose
      </p>
    </div>
    <div class="flex justify-center gap-6 mt-2">
      <a href="https://github.com/chavdiet22" target="_blank" class="text-slate-500 hover:text-white transition-colors text-xs uppercase tracking-widest font-bold italic">Github</a>
      <a href="https://linkedin.com" target="_blank" class="text-slate-500 hover:text-white transition-colors text-xs uppercase tracking-widest font-bold italic">LinkedIn</a>
    </div>
  </footer>
</div>