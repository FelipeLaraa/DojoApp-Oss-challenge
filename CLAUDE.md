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
Backend: Supabase (Auth e-mail/senha, Postgres, Storage), cliente em
src/lib/supabase.js (SDK via esm.sh; precisa de VITE_SUPABASE_URL e
VITE_SUPABASE_ANON_KEY). Schema em supabase/schema.sql + supabase/migrations/
(001 activities, 002 next_workout, 003 expiração de foto). Migrations são
rodadas manualmente pelo Felipe no SQL Editor. PWA básico (manifest + sw.js).

Funciona de verdade (Supabase):
- Login/cadastro reais por e-mail e senha (AuthContext: signUp/signIn/signOut,
  perfil em `public.profiles`). A entrada rápida por personagens saiu.
- Perfil: foto (bucket profile-photos), @usuário, bio, modalidade, faixa,
  molduras por esporte com emblema, "próximo treino" — tudo via `updateUser`
  gravando em `profiles`.
- Registrar atividade (/register): esporte, duração, distância, humor,
  comentário e foto (comprimida; expira em 60 dias). Grava em `activities`
  (hook useActivities). Migração única de treinos antigos do localStorage.
- Home (/student): escudo, streak, tira da semana, CTA "treinei hoje", chip de
  próximo treino, stories de amigos, marcos de sequência, ranking e feed.
- Calendário: heatmap anual (3 tons, DaySheet) e histórico mensal
  (/history/:yyyyMM).
- Amigos (/friends, /athlete/:id), Ranking (/ranking). Navegação lateral
  (desktop) e inferior (mobile).

Ainda NÃO real (localStorage / mock):
- Amigos são os 4 personagens fictícios de src/data/characters.js (Felipe,
  Thiago, Nicole, Ciclano) com ~180 dias de treinos sintéticos. A tabela
  `friendships` existe no schema, mas o app ainda não a usa.
- Notificações e incentivos: src/lib/notifications.js e o hook
  useNotifications (Supabase) existem, mas a UI (NotificationBell/Panel,
  Friends) ainda usa localStorage `dojoNotifications_<id>`.
- Reações (Fogo/Força/Cutucar): contador e limite diário em localStorage
  (src/lib/reactions.js). Visualizações de story também em localStorage.
- Telas herdadas do app-academia, sem uso no hub social: TeacherHome,
  AcademyHome, TeacherChecklist.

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
- A criar (backend já existe, com auth e dados reais): code-reviewer e
  security-auditor (ver repo addyosmani/agent-skills). O security é
  obrigatório agora que há senhas, RLS e fotos de usuários.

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

1. Amizades reais — usar `friendships`, trocar os personagens fictícios por
   amigos de verdade (destrava feed, ranking e perfil público reais).
2. Notificações, incentivos e reações no Supabase (hoje em localStorage).
3. Agente designer — cara premium depois do núcleo pronto.
4. Revisores (code-reviewer, security-auditor) e limpeza das telas legadas
   de academia.

(Já feitos: Registrar atividade e backend Supabase com login real.)

## Pendências anotadas

- Decisão de marca (DojoApp vs Oss Challenge vs outro) — resolver perto de
  compartilhar, com pesquisa de nome/domínio/loja livre.
- Limpar ferramentas extras do Node (Visual Studio Build Tools, Python) do
  computador do Felipe no fim do projeto.
