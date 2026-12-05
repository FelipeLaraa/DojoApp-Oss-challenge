# DojoApp — Manual do Projeto

Lido automaticamente por qualquer sessão que abrir o projeto. Dá o contexto e as
regras de trabalho. Leia antes de agir.

## O que é o DojoApp (visão atual)

Hub social de atividade física, B2C, estilo Gym Rats + Strava. Nasceu como app de
academia de artes marciais (BJJ/Wrestling), mas pivotou para conectar amigos e
suas atividades — com expansão para qualquer modalidade (corrida, musculação,
natação, etc.).

Princípio central: NÃO competir com Instagram. Nada de posts, fotos editadas,
curtidas ou palco. O feed é de atividade automática (nasce do treino) + incentivo
entre amigos (accountability do grupo). O valor é cobrança e apoio, não vaidade.

Futuro possível: juntar o lado social (amigo-pra-amigo) com check-in em academias
(estilo Wellhub). O foco ATUAL é o B2C social.

## Design do DojoApp (contexto pra Nicole)

A Nicole (plugin) traz o julgamento geral. Aqui fica só o específico do Dojo:

- **Toda entrada entrega recompensa visual.** Ansiedade boa de registrar o próximo treino — micro-animação, selo, moldura mudando de cor, sequência subindo. Registro sem recompensa visual é tela não terminada.
- **Peso das referências:** Strava (a mais pesada, uso diário) > Gym Rats (competitivo, hierarquia simples) > Instagram (SIM pra formato de UI familiar; NÃO pro tom) > Duolingo (baixo, só no motor de hábito).
- **Teste de cheiro antes de desenhar:** "isso serve pro cara provar o hábito dele ou pro cara aparecer?". Se é aparecer, corta.
- **Reações são incentivo, não métrica:** Fogo / Força / Cutucar entre amigos próximos — nunca curtida-vaidade.

## Estado real do código

Base gerada por vibe coding (Hostinger Horizons), reconstruída peça a peça.
Stack: React 18 + Vite 4, Tailwind, react-router, framer-motion, lucide-react.
Persistência: Supabase (Auth, Postgres, Storage) para login, perfil e treinos.
Ainda em localStorage/dados fixos: amigos, reações, notificações e histórico dos
amigos (ver "Híbrido" abaixo). SDK do Supabase importado via esm.sh em
src/lib/supabase.js (não está no package.json). Env: VITE_SUPABASE_URL e
VITE_SUPABASE_ANON_KEY. Schema em supabase/schema.sql + supabase/migrations/.
App instalável como PWA (public/manifest.webmanifest + sw.js).

Telas funcionando:
- Login: autenticação real por e-mail/senha (cadastro com nome e @usuário).
  A entrada rápida por personagem saiu.
- Perfil: foto (bucket profile-photos), @usuário, biografia (150 chars),
  modalidade principal, molduras temáticas por esporte (Luta/Levantamento/
  Corrida/Natação) com emblema, escudo. Salva em public.profiles.
- Registrar atividade (/register, aba "Treinar"): esporte, duração, distância,
  humor, comentário e foto (comprimida; expira em 60 dias). Salva em
  public.activities, com modal de confirmação. JÁ É REAL.
- Home (feed social): resumo com streak, tira da semana, "próximo treino"
  (profiles.next_workout), treinos de hoje, histórico anual (YearHeatmap, 3 tons,
  DaySheet) e histórico mensal (/history/:yyyyMM) — tudo a partir de treinos
  reais. Stories (só amigos com foto), "Precisa de um empurrão", feed de
  amigos, 3 reações (Fogo/Força/Cutucar) com limite diário, sininho.
- Ranking (/ranking): amigos + você.
- Amigos: feed, enviar incentivo (item + mensagem), perfil público do atleta
  (/athlete/:id, com heatmap de 6 meses), notificações.
- Navegação: lateral no desktop, inferior no mobile.
- Telas legadas de academia (TeacherHome, AcademyHome, TeacherChecklist) ainda
  estão nas rotas, fora do foco B2C.

Híbrido (ainda NÃO real): os amigos são os 4 personagens fictícios de
src/data/characters.js (Felipe, Thiago, Nicole, Ciclano), com treinos sintéticos.
Reações (src/lib/reactions.js), notificações no sininho/Amigos e views de story
ainda usam localStorage. As tabelas friendships, reactions, notifications e
story_views já existem no schema, e src/lib/notifications.js + useNotifications
já existem, mas a UI ainda não os usa. Próximo passo é ligar isso.

## Modo de trabalho (combinado com o Felipe)

- Correção técnica sem escolha de rumo: FAÇA e explique depois, curto e didático.
- Decisão de rumo (arquitetura, o que construir, trade-off): PARE e pergunte antes.
- O Felipe é o dono do produto, não programador. Explique direto e didático, com
  poucas palavras. Sem floreio, sem puxar saco, sem repetição. Dinamismo.
- Código em inglês (variáveis, funções, commits). Comunicação em português.
  Interface do app em português.
- Commits pequenos e frequentes (uma mudança lógica = um commit). Rode
  `npm run build` antes de commitar pra validar. Sem testes automatizados agora.
- Mudanças incrementais e verificáveis. Nada de reconstruir tudo por uma tela.

## Indicador visual do modo caveman

Quando o modo caveman (skill `caveman`) estiver ativo, o agente começa cada
resposta com um 🪨 em uma linha isolada no topo. Em modo normal, nada. Serve
como "LED" pro Felipe saber visualmente, sem precisar perguntar.

Isso vale como marcador funcional (não decorativo), uma única linha, sem texto
junto — não é um prefixo tipo "Caveman:" (que a skill proíbe), apenas um
indicador discreto no topo. Fora dessa linha, todas as regras da skill valem
como escritas.

## Agentes

- Renan Nagami (.claude/agents/renan-nagami.md): dev + craftsman. Executa
  código com craft visual embutido (hierarquia, respiro, micro-anim, cor
  própria). Para antes de corrigir erro arquitetural; corrige direto erro
  pequeno local; propõe refino de craft só quando tem ganho real, nunca por
  regra. Em tela nova/refeita, chama Nicole pra walkthrough-persona antes de
  commitar.
- Nicole (plugin nicole:nicole): contestadora de produto/UX. Mandato de
  discordar com alternativa pronta. Skills: `nicole:walkthrough-persona` pra
  revisão por persona (Rafael, 36, BJJ roxa, 3-4x/sem) e `nicole:direcao-video`
  pra direção de vídeo curto.
- Alex PM (.claude/agents/alex-pm.md): PM sênior. Opportunity Assessment
  formal pra decisões de produto, veredito Build / Explore / Defer / Kill.
- A criar (backend já existe, ver Próximos passos): code-reviewer e security-auditor (ver repo
  addyosmani/agent-skills). O security vira obrigatório com dados/senhas.

## Fluxo Nicole 2 passos (telas visuais)

Quando a tarefa produz tela/componente visível ao usuário:
1. Primeiro corte do código, com craft embutido.
2. Antes do commit, Nicole revisa com `nicole:walkthrough-persona`.
3. Aplica o que faz sentido do walkthrough. Discorda com argumento quando for
   o caso.
4. Commita.

Pra correção pequena/técnica (bug óbvio, typo, 1 linha), pula Nicole. Ela
entra quando o resultado é visual.

## Próximos passos

1. (Feito) Registrar atividade e backend Supabase para login, perfil e treinos.
2. Amigos reais — friendships, reações e notificações no Supabase, trocando
   os personagens fictícios. É o que falta pro loop social ser multi-aparelho.
3. Agentes code-reviewer e security-auditor — já há auth e dados, entram agora.
4. Agente designer — cara premium depois do núcleo pronto.

## Pendências anotadas

- Decisão de marca (DojoApp vs Oss Challenge vs outro) — resolver perto de
  compartilhar, com pesquisa de nome/domínio/loja livre.
- Limpar ferramentas extras do Node (Visual Studio Build Tools, Python) do
  computador do Felipe no fim do projeto.
