# Modelo — NC Odontologia (Cidade Dutra, São Paulo)

Modelo de site de clínica odontológica em **um único arquivo HTML autocontido**
(`index.html`, ~551 KB), clone reestruturado do redesign "Lumina" que o Clayton já
fez para a NC Odontologia (repo `martiniclayton/lumina-dental-design`). Mesma
identidade visual — sem redesenhar do zero.

## O que é

Página de apresentação da **NC Odontologia** (Rua Rubem Souto de Araújo, 40 —
Cidade Dutra, São Paulo - SP), com os dados reais do site atual
(https://ncodontologia.com/). Nada foi inventado: sem preços, sem depoimentos
criados, sem credenciais, sem antes/depois real. O que não foi confirmado está
marcado como **"a confirmar com a clínica"** ou fora do site.

## Estrutura (nesta ordem)

1. **Navbar fixa** — transparente sobre o hero, branca com blur ao rolar; links
   A clínica, Serviços, Como funciona, Equipe, Depoimentos, FAQ, Localização;
   botão "Agendar consulta" (WhatsApp); menu hambúrguer no mobile.
2. **Hero** — foto em tela cheia com overlay escuro em gradiente; selos "18+
   anos de experiência · 20 mil+ pacientes atendidos · Naturalidade &
   confiança"; H1 e subtítulo literais do site; CTAs "Agendar avaliação"
   (WhatsApp) e "Conhecer serviços". Legenda "Foto ilustrativa".
3. **Tratamentos (#servicos)** — 6 cards numerados 01–06 com descrição literal
   e lista de detalhes expansível ("Saiba mais" abre na página, sem sair dela):
   Harmonização Facial, Ortodontia, Dentística, Periodontia, Implante Dental,
   Prótese Dental.
4. **Como funciona** — 3 passos: Avaliação e escuta → Plano personalizado →
   Tratamento e acompanhamento.
5. **Sobre (#clinica)** — foto real da clínica, título e textos literais,
   checklist de 4 itens, selo "18 anos de confiança" e link "Agendar minha
   avaliação".
6. **Equipe** — Dr. Ygor (Cirurgião-Dentista) e Dra. Mayara (Cirurgiã-Dentista),
   com fotos reais. Nota abaixo: "Sobrenomes e CRO a confirmar com a clínica."
7. **Antes e depois** — comparador deslizante (linha + alça; mouse, toque e
   teclado) com uma foto de sorriso. O lado "antes" é a mesma foto com filtro
   suave (sépia/dessaturado) — **simulação visual**, com legenda avisando que
   os casos reais entram após autorização. Sem nomes de pacientes nem
   resultados inventados.
8. **Depoimentos** — 4 avaliações literais do Google (Gabriel Kineipp,
   Gediel Souza Pereira, Raquel De Freitas Silva, Francisca Alves), 1 em
   destaque + 3 menores, 5 estrelas lilás, "Avaliação no Google".
9. **FAQ** — 7 perguntas em acordeão (ver abaixo).
10. **Agendamento (#agendamento)** — faixa lilás-clara com título e texto
    literais do CTA final, botão escuro "Agendar minha avaliação", telefone e
    horários; abaixo, formulário curto (Nome, Telefone, "Como podemos
    ajudar?").
11. **Localização (#localizacao)** — endereço, horários, referência, e-mail e
    telefone + botão "Como chegar" (Google Maps) + bloco visual estilizado no
    lugar do mapa (não finge ser mapa interativo).
12. **Rodapé** — logo, navegação, contato completo, "© 2026 NC Odontologia".

## De onde veio cada dado

- **Textos do hero, Sobre, tratamentos e CTA final:** literais do site atual
  https://ncodontologia.com/ (copiados sem reescrever).
- **Depoimentos:** textos literais de avaliações no Google, com os nomes dos
  avaliadores. Não foram encurtados nem reescritos.
- **Endereço, telefone/WhatsApp, e-mail e horários:** do site atual.
  WhatsApp: (11) 9 1747-0620 → `wa.me/5511917470620`.
- **Prova social:** "18+ anos de experiência" e "20 mil+ pacientes atendidos"
  (site atual).
- **Equipe:** Dr. Ygor e Dra. Mayara, cirurgiões-dentistas (site atual).
- **Fotos reais** (baixadas do site atual, otimizadas e embutidas em base64):
  - `clinica-nc-odontologia-sao-paulo.webp` — foto da clínica (seção Sobre).
  - `dr-ygor-clinica.jpg` — Dr. Ygor.
  - `dra-mayara.jpg` — Dra. Mayara.
- **Foto ilustrativa** (hero + antes/depois): close de sorriso feminino,
  buscada por image-search e baixada de
  `granitebeltdental.com.au` (JPEG, 2560×1707 original). Rotulada como
  "Foto ilustrativa" no hero e como simulação no antes/depois.

## O que foi cortado como enchimento

- Seção "O que nos torna especiais" como bloco próprio (repetia o Sobre; os
  valores — excelência, naturalidade, atendimento humanizado — já aparecem no
  hero e no Sobre).
- Listas genéricas de "Benefícios" e "Diferenciais / Por que escolher".
- Os 11 depoimentos longos, reduzidos aos 4 literais acima.

## O que falta confirmar com a clínica

- **Sobrenomes** do Dr. Ygor e da Dra. Mayara.
- **CRO** de ambos (não exibido no site — não inventar).
- **Convênios:** a clínica atende? (FAQ responde "A confirmar com a clínica.")
- **Urgências:** a clínica atende? (FAQ responde "A confirmar com a clínica.")
- **Instagram** da clínica (não confirmado — não exibido no site).
- **Casos reais de antes/depois** (ex.: ortodontia) para substituir a simulação
  — só após autorização.
- **Preços:** a clínica não publica tabela; os valores são definidos na
  avaliação (FAQ 5). Não há nenhum "R$" no arquivo.

## Como o formulário funciona

O formulário de agendamento **não envia nada sozinho**. Ao clicar em "Enviar
pelo WhatsApp", o navegador abre `wa.me/5511917470620` com uma mensagem
pré-preenchida:

> Olá! Meu nome é [nome]. Meu telefone é [telefone]. [mensagem]

Nome e telefone são obrigatórios (o foco volta ao campo vazio se faltar um
deles); "Como podemos ajudar?" é opcional. Nada é enviado sem a confirmação
da pessoa no WhatsApp.

## Identidade visual (tokens do redesign Lumina)

- Cores: branco `#ffffff`, offwhite `#fafafc`, ink `#111117`, texto `#1a1a20`,
  secundário `#717078`, roxo `#9372c8`, lilás `#af95df`, lilás-claro
  `#e3d7fb`, lilás-wash `#f6f1ff`, accent `#f2eefb`, texto sobre lilás
  `#362e44`, borda `#e5e4e7`, input `#dedde1`, foco `#ac9ad0`, secundário
  `#f6f4f9`.
- Fontes (Google Fonts, única dependência externa): títulos "Inter Tight"
  500, letter-spacing −0.02em; textos "Inter". H1 2,1rem → 3,2rem;
  H2 1,9rem → 2,6rem. Eyebrow 0,6875rem, caixa alta, tracking 0,16em, lilás.
- Raio quase reto (2px); botões 8px; avatares redondos. Seções com padding
  112px (mobile) / 144px (desktop), container máx. 1400px.
- Botões: primário escuro (`#111117`, hover `#9372c8`); secundário em vidro
  sobre o hero. **Sem botão verde de WhatsApp** — os CTAs de WhatsApp usam o
  estilo do modelo (botão escuro/vidro).

## Arquivos

- `index.html` — o modelo completo (único arquivo; fotos em base64; só o
  Google Fonts é externo).
- `build.py` — script que injeta as fotos em base64 no HTML (regerar com
  `python3 build.py` após trocar alguma foto).
- `assets/` — fotos originais baixadas + otimizadas + arquivos `.b64`
  (clinica, dr-ygor, dra-mayara, sorriso).
- `README.md` — este documento.
