<script lang="ts">
  // Array ng iyong mga Projects (3 Total)
  const projects = [
    { 
      title: "ERDucate Module", 
      desc: "A specialized interactive learning engine designed to deconstruct complex Database ERD concepts. It translates abstract entity-relationship logic into digestible, visual modules.", 
      tech: ["HTML5", "CSS3", "JavaScript"],
      category: "Web Development",
      image: "/erducate.png",
      link: "https://prence0633.github.io/github/?fbclid=IwY2xjawPesztleHRuA2FlbQIxMABicmlkETFPOFowWGREM3liY1JRS3M0c3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHpZ3Qa8SY7ZVVHh1Kckg6bOShnXTs3ROz4D1aESUhAQeR5dY0faBUhdhi-Z7_aem_dTltMWGw2tgxG9BlokE8Ow" 
    },
    { 
      title: "CodeLearn Master", 
      desc: "Master web development the interactive way. This platform allows users to practice live, visualize real-time code execution, and track their front-end development journey.", 
      tech: ["HTML5", "CSS3", "JavaScript"],
      category: "Interactive Learning",
      image: "/codelearn.png",
      link: "#"
    },
    { 
      title: "Bangon Game Hub", 
      desc: "An all-in-one interactive gaming platform featuring Tower Defense, Platformer, and Tycoon modules. Engineered to provide an engaging way to test logic and reflexes through various game genres.", 
      tech: ["HTML5", "CSS3", "JavaScript"],
      category: "Game Development",
      image: "/bangongamehub.png",
      link: "#" 
    },
  ];

  // Array para sa iyong mga Certificates (Color Version)
  // PAALALA: Siguraduhin na ang file names sa static folder ay cpp.png, python.png, at csharp.png
  const certificates = [
    {
      title: "C++ Certificate",
      issuer: "SoloLearn",
      year: "2025",
      image: "/cpp.png", 
    },
    {
      title: "Python Certificate",
      issuer: "SoloLearn",
      year: "2024",
      image: "/python.png"
    },
    {
      title: "C# Certificate",
      issuer: "SoloLearn",
      year: "2024",
      image: "/csharp.png"
    }
  ];
</script>

<main class="min-h-screen pt-32 pb-20 px-6 max-w-6xl mx-auto">
  <section class="mb-32">
    <div class="mb-20 text-center md:text-left">
      <h1 class="text-5xl md:text-7xl font-black tracking-tighter uppercase leading-none italic">
        Works of <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-purple-500 text-glow">DietRoj</span>
      </h1>
      <p class="text-slate-400 mt-6 max-w-2xl italic font-light text-lg border-l-2 border-blue-500/30 pl-6 leading-relaxed">
        "Architecting <span class="text-white font-medium not-italic">scalable digital solutions</span> through complex logic, driven by a mission to <span class="text-blue-400 font-medium not-italic">simplify technology</span> for the future of learning."
      </p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">
      {#each projects as project}
        <div class="glass p-[1px] rounded-[2.5rem] group hover:scale-[1.03] transition-all duration-500 shadow-2xl relative">
          <a href={project.link} target="_blank" rel="noopener noreferrer" class="absolute inset-0 z-20">
              <span class="sr-only">Open {project.title}</span>
          </a>
          <div class="bg-[#0a0f1d]/90 p-8 rounded-[2.4rem] h-full border border-white/5 flex flex-col backdrop-blur-xl relative overflow-hidden text-white">
            <div class="h-52 bg-slate-900 rounded-[2rem] mb-8 overflow-hidden relative border border-white/5">
               <img src={project.image} alt={project.title} class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
               <div class="absolute inset-0 flex items-center justify-center opacity-30 group-hover:opacity-100 transition-all duration-500 bg-black/40 text-white font-mono text-[10px] tracking-[0.6em] uppercase">Project View</div>
            </div>
            <h3 class="text-3xl font-black mb-4 group-hover:text-blue-400 transition-colors uppercase italic tracking-tighter leading-tight">{project.title}</h3>
            <p class="text-slate-400 text-sm mb-8 flex-grow leading-relaxed font-light">{project.desc}</p>
            <div class="flex flex-wrap gap-2 pt-4 border-t border-white/5">
              {#each project.tech as t}
                <span class="text-[9px] bg-blue-500/10 border border-blue-500/20 px-4 py-1.5 rounded-full font-mono uppercase text-blue-300">{t}</span>
              {/each}
            </div>
          </div>
        </div>
      {/each}
    </div>
  </section>

  <section class="mt-40">
    <div class="mb-16 text-center md:text-left">
      <h2 class="text-4xl md:text-5xl font-black tracking-tighter uppercase italic text-white">
         <span class="text-blue-500">Certifications</span>
      </h2>
      <p class="text-slate-500 mt-4 font-mono text-sm uppercase tracking-widest">Verified Expertise & Continuous Learning</p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      {#each certificates as cert}
        <div class="glass p-[1px] rounded-3xl group transition-all duration-500 hover:shadow-[0_0_30px_rgba(59,130,246,0.2)]">
          <div class="bg-[#0a0f1d]/80 p-6 rounded-[calc(1.5rem-1px)] h-full border border-white/5 flex flex-col gap-6 items-center">
            
            <div class="w-full h-40 bg-slate-800 rounded-xl overflow-hidden border border-white/10 shrink-0 relative">
               <img 
                  src={cert.image} 
                  alt={cert.title} 
                  class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" 
               />
            </div>

            <div class="text-center">
              <span class="text-blue-400 font-mono text-[10px] tracking-widest uppercase">{cert.year}</span>
              <h4 class="text-xl font-bold text-white uppercase italic mt-1 leading-tight group-hover:text-blue-400 transition-colors">{cert.title}</h4>
              <p class="text-slate-500 text-sm mt-2">{cert.issuer}</p>
            </div>
          </div>
        </div>
      {/each}
    </div>
  </section>
</main>

<style>
  .text-glow { filter: drop-shadow(0 0 15px rgba(59, 130, 246, 0.4)); }
  .glass { background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.02)); }
</style>