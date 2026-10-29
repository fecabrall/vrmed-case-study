# VRMed — Estudo de Caso de Engenharia de Software e IA em Saúde

![Next.js](https://img.shields.io/badge/Next.js%2016-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-black?style=for-the-badge&logo=three.js&logoColor=white)
![WebXR](https://img.shields.io/badge/WebXR-Meta%20Quest%203-0081FB?style=for-the-badge&logo=meta&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)

> **Plataforma web imersiva de estudo anatômico volumétrico 3D, Realidade Virtual (WebXR) e tutoria médica com Inteligência Artificial Generativa fundamentada em literatura acadêmica.**
> 
> Projeto desenvolvido no âmbito de **Iniciação Científica (IC)** e apresentado com demonstração ao vivo no festival de tecnologia e inovação **FIAP NEXT**.

---

## 📌 Sumário Executivo

O **VRMed** nasceu para transformar o ensino de anatomia e fisiologia humana no ensino superior de saúde e medicina. Tradicionalmente, o estudo anatômico depende de peças cadavéricas de difícil acesso ou ilustrações bidimensionais em atlas estáticos, limitando a compreensão de relações topográficas tridimensionais complexas.

Para solucionar esse desafio, concebemos uma plataforma que combina:
1. **Visualização 3D Volumétrica no Navegador** com modelos `.glb` fatiáveis e manipuláveis em tempo real.
2. **Imersão em Realidade Virtual (WebXR)** direta em headsets como o Meta Quest 3, sem necessidade de instalar aplicativos nativos.
3. **IA Tutor Médica Conversacional** com streaming de respostas ancoradas estritamente em tratados de referência (*Gray's Anatomy*, *Moore*, *Sobotta*, *Guyton & Hall*).
4. **Camada Pedagógica e Telemetria Científica** com modo quiz gamificado, comparação saudável vs. patológica, geração de laudos/relatórios em PDF e coleta de dados anônimos para pesquisa acadêmica (em conformidade com a LGPD).

---

## 🖼️ Demonstração e Mídias em Evento (FIAP NEXT)

A plataforma foi submetida a rigorosos testes práticos e bancas avaliadoras de alto nível durante o festival de tecnologia e inovação **FIAP NEXT**, permitindo que acadêmicos, líderes de tecnologia em saúde e visitantes experimentassem a solução em desktop e via Meta Quest 3.

<div align="center">
  <img src="assets/fiap-next-team.jpg" alt="Equipe VRMed no FIAP NEXT com Gustavo Guanabara e Penegui" width="850px" style="border-radius: 8px;" />
  <p><em>Equipe de desenvolvimento e mentoria do projeto VRMed durante o festival FIAP NEXT, prestigiada e avaliada pelos influenciadores de tecnologia <strong>Gustavo Guanabara</strong> e <strong>Penegui</strong>.</em></p>
</div>

<br/>

### Galeria de Demonstração e Validação Institucional

| Imersão com Meta Quest 3 | Estande Nº 5 VRMED — Modelo 3D Crânio |
| :---: | :---: |
| <img src="assets/vr-experience-quest3.jpg" width="400px" style="border-radius: 8px;" alt="Experiência VR Quest 3" /> | <img src="assets/demo-stand-skull-3d.jpg" width="400px" style="border-radius: 8px;" alt="Estande VRMed e crânio 3D" /> |
| *Usuário explorando estruturas anatômicas em VR imersivo, com testes práticos no Estande Nº 5 elogiados por **Gustavo Guanabara** e **Penegui**.* | *Estande oficial Nº 5 com estação interativa de Realidade Virtual e visualização volumétrica 3D.* |

| Avaliação Acadêmica de Alto Nível | Demonstração Técnica & Validação Clínica |
| :---: | :---: |
| <img src="assets/demo-presentation-evaluator.jpg" width="400px" style="border-radius: 8px;" alt="Apresentação para Wagner Sanchez e John Paul Lima" /> | <img src="assets/demo-unimed-presentation.jpg" width="400px" style="border-radius: 8px;" alt="Demonstração para Adalton Ramos (Unimed)" /> |
| *Apresentação do fluxo de tutoria e planos de corte anatômico avaliada por **Wagner Sanchez** (PhD e liderança acadêmica da FIAP) e **John Paul Lima**.* | *Demonstração técnica da aplicação e validação clínica conduzida diretamente para **Adalton Ramos** (Head Tech da Unimed).* |

<div align="center">
  <img src="assets/demo-showcase-1.jpg" alt="Demonstração do VRMed" width="600px" style="border-radius: 8px;" />
  <p><em>Sessão de testes práticos no Estande Nº 5 com o público e especialistas utilizando o headset Meta Quest 3 e o visualizador integrado.</em></p>
</div>

### Demonstrações em Vídeo

- **[Assistir Demonstração de Interação e Visualizador 3D (MP4)](assets/demo-interaction.mp4)**: Exibição da navegação espacial, planos de corte anatômicos e interface com o tutor inteligente.
- **[Assistir Demonstração de Sincronização e Uso com Headset VR (MP4)](assets/demo-headset.mp4)**: Gravação da sincronização entre o headset Meta Quest e o monitor externo durante a sessão de estudo.

---

## 🛠️ Stack Tecnológica e Arquitetura de Software

A arquitetura do VRMed foi projetada para alto desempenho gráfico e responsividade imediata no navegador, aproveitando os recursos mais modernos do ecossistema React e WebGL:

| Camada | Tecnologias Utilizadas | Papel no Projeto |
| :--- | :--- | :--- |
| **Framework Web & SSR** | **Next.js 16 (App Router)**, React 19, TypeScript 5 | Arquitetura moderna de rotas, Server & Client Components, renderização otimizada e Route Handlers de alta performance. |
| **Computação Gráfica 3D** | **Three.js**, **React Three Fiber (R3F)**, `@react-three/drei` | Pipeline de renderização WebGL, gerenciamento de cena, iluminação estúdio, sombras suaves e materiais PBR. |
| **Realidade Virtual (XR)** | **WebXR Device API**, `@react-three/xr` | Execução imersiva no Meta Quest Browser, controllers 6DoF, mira espacial (`XR reticle`) e painéis diegéticos 3D. |
| **Modelos Anatômicos** | **Formato GLTF / GLB**, Malhas Procedurais, Draco Compression | Carregamento otimizado de órgãos e sistemas corpóreos, com normalização de escala e centralização automática. |
| **Design System & UI** | **Tailwind CSS v4**, Radix UI / shadcn/ui, **Framer Motion**, Lucide | Interface clínica escura de alto contraste, dock flutuante de ferramentas estilo glassmorphism, gavetas retráteis e micro-interações fluidas. |
| **Inteligência Artificial** | **OpenAI SDK (GPT-4o)** com Streaming (SSE) | Raciocínio clínico contextualizado pelo modelo 3D ativo, com System Prompt estritamente regulado para literatura médica. |
| **Áudio & Multimodalidade**| **Web Speech API** (SpeechSynthesis & SpeechRecognition) | Síntese de voz em português brasileiro para narração anatômica e ditado por voz para perguntas hands-free. |
| **Gerenciamento de Estado**| **Zustand** (com middleware `persist`) | Estado global reativo desacoplado (órgão selecionado, camadas ativas, histórico do chat, métricas e configurações). |
| **Relatórios & Validação** | **jsPDF**, **Zod** | Validação estrita de contratos de API e geração client-side de relatórios e laudos de sessão de estudo em PDF vetorial. |

---

## 👨‍💻 Minhas Contribuições em Engenharia Front-end

Atuando na linha de frente do desenvolvimento da interface e da camada gráfica do VRMed, liderei e implementei os seguintes pilares técnicos:

### 1. Visualizador 3D Reativo e Ferramentas Anatômicas (`components/viewer/`)
- **Pipeline de Carregamento e Normalização GLB**: Desenvolvi o componente [`GLBModel`](components/viewer/GLBModel.tsx) responsável por iterar sobre a hierarquia de malhas (`traverse`), identificar camadas anatômicas por nomenclatura clínica e associar materiais com suporte a *DoubleSide rendering* (essencial para cortes anatômicos sem superfícies ocas).
- **Cortes Anatômicos em 3 Eixos (Clipping Planes)**: Implementei planos de corte ortogonais em tempo real (Sagital, Coronal e Axial), permitindo ao aluno inspecionar a topografia interna de órgãos e sistemas sem perda de taxa de quadros.
- **Vista Explodida Anatômica (`ExplosaoControl.tsx`)**: Criei o controlador de explosão radial/vetorial, que separa matematicamente as camadas superficiais e profundas dos modelos para revelar estruturas adjacentes.
- **Modo Raio-X e Inspetor Estrutural (`InspectBar.tsx`)**: Implementei a transição dinâmica de opacidade para simular radiografia e tomografia, com detecção por raycasting do elemento clicado para identificar o nome da estrutura e tecido.

### 2. Design System Clínico e Interface Responsiva (`components/layout/`, `components/landing/`)
- **Dock de Ferramentas Estilo Glassmorphism (`GlassDock.tsx`)**: Projetei e construí um dock flutuante inferior inspirado em interfaces de ponta (macOS e visionOS), proporcionando acesso instantâneo a ferramentas (corte, raio-X, rotação, explosão, notas e tutor) sem obstruir o campo de visão da cena 3D.
- **Landing Page de Alto Impacto (`app/page.tsx`, `components/landing/*`)**: Desenvolvi a página de entrada com grid no formato *Bento Grid*, animações de rolagem baseadas em Framer Motion (`Reveal.tsx`, `Marquee.tsx`), painel de tratados médicos verificados (`SourcesPanel.tsx`) e mockups responsivos.
- **Arquitetura Adaptativa**: Garantia de usabilidade e ergonomia tanto em monitores ultrawide de alta resolução quanto em telas mobile e no viewport restrito de headsets VR.

### 3. Integração com WebXR & Ergonomia para Meta Quest 3 (`components/xr/`, `components/sala/`)
- **Adaptação para Dispositivos Imersivos**: Configurei a esteira WebXR com `@react-three/xr`, permitindo transição contínua entre o modo desktop comum e a imersão completa no Meta Quest 3 ao toque de um botão.
- **Mira Espacial e Raycasting em VR**: Programei a mira reticular (`XR reticle`) e o tratamento de eventos dos controladores 6DoF, garantindo seleção precisa de estruturas pequenas mesmo com variações de movimentação do usuário.
- **Sala de Estudos Diegética (`components/sala/`)**: Modelei a interface da sala de estudos virtual com monitor integrado, bancada anatômica e painéis flutuantes dispostos de forma ergonômica para visualização em pé ou sentado.

### 4. Integração do Chat com IA Tutor e Recursos de Voz (`components/chat/`)
- **Chat com Streaming SSE em Tempo Real**: Construí a gaveta de conversação do assistente (`ChatPanel.tsx` e `Message.tsx`), tratando a ingestão contínua de tokens via Server-Sent Events para latência percebida quase nula.
- **Contexto Dinâmico de Anatomia**: O chat injeta automaticamente metadados do órgão e das estruturas que estão visíveis na tela no momento da pergunta, garantindo que o GPT-4o responda com precisão clínica específica para o modelo em foco.
- **Ditado Hands-free & Síntese de Voz**: Integrei a Web Speech API para permitir que o usuário faça perguntas por áudio sem soltar os controles de VR ou o mouse, recebendo respostas narradas por voz neural em português do Brasil.
- **Mecanismo de Avaliação para Pesquisa**: Implementei os controles de feedback pontual (👍/👎 com classificação de problemas como precisão, clareza ou fontes) diretamente nas mensagens, gerando dados empíricos para o estudo de Iniciação Científica.

### 5. Comparativo Saudável vs. Patológico e Exportação de Sessões
- **Câmeras Sincronizadas (`components/compare/`)**: Desenvolvi o visualizador de duplo painel com sincronização estrita de rotação, inclinação e zoom entre o órgão saudável e o espécime com patologia (ex.: rim policístico), facilitando a identificação imediata de anomalias teciduais.
- **Relatórios Vetoriais em PDF com jsPDF**: Criei o gerador client-side que compila métricas da sessão de estudo, estruturas identificadas, tempo de permanência e histórico de dúvidas em um relatório formatado em PDF para download direto pelo estudante.

---

## 🔬 Engenharia de Prompt e Confiabilidade Médica

Em aplicações de saúde, o combate a alucinações de modelos de linguagem é um requisito de segurança crítico. O system prompt do VRMed foi arquitetado em torno de seis diretrizes mandatórias:

1. **Papel Acadêmico Restrito**: O tutor atua exclusivamente como facilitador pedagógico para estudantes de graduação médica e de saúde.
2. **Grounding Bibliográfico Exclusivo**: As respostas baseiam-se unicamente nos tratados clássicos de referência (Gray's, Moore, Netter, Sobotta, Guyton & Hall, Robbins), vedando citações de blogs, fóruns ou fontes não verificadas.
3. **Barreira Clínica e Ética**: Proibição terminante de fornecer diagnósticos, dosagens ou condutas terapêuticas para casos clínicos reais, emitindo aviso automático para consulta a um médico assistente.
4. **Respostas Concisas e Diretas**: Limitação a 2-5 frases claras em português do Brasil, adequadas para renderização rápida e síntese de voz (TTS).
5. **Injeção Dinâmica de Estado**: Metadados estruturais do modelo 3D sob inspeção são mesclados em tempo de execução ao prompt, aproveitando o *Prompt Caching* da OpenAI para otimização de custo e velocidade.

---

## 📈 Impacto e Resultados Obtidos

- **Validação com Usuários Reais**: Excelente recepção de alunos e professores no FIAP NEXT, que destacaram a facilidade de rotação e visualização de camadas profundas em comparação a métodos tradicionais.
- **Acessibilidade WebXR**: Demonstração de que a Realidade Virtual educacional pode rodar com alta fidelidade diretamente no browser do Meta Quest 3, eliminando o atrito de instalação de softwares de dezenas de gigabytes.
- **Engenharia de Baixa Latência**: A combinação de renderização R3F com streaming de tokens da OpenAI garantiu uma experiência imersiva sem engasgos ou quebras de presença.

---

## 🔒 Aviso de Propriedade Intelectual

> [!IMPORTANT]
> **O código-fonte é mantido em repositório privado por motivos de propriedade intelectual e acadêmica.**
> 
> Este repositório destina-se a fins de estudo de caso, portfólio de engenharia de software e documentação técnica das soluções arquiteturais e contribuições de front-end desenvolvidas para o projeto VRMed.

---

<div align="center">
  <sub>VRMed · Projeto de Iniciação Científica (IC) & Inovação em Saúde · Desenvolvido por <strong>Felipe Cabral</strong> & Equipe VRMed</sub>
</div>
