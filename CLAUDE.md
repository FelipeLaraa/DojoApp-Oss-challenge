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
Stack: React 18 + Vite 4, Tailwind, react-router, framer-motion, lucide-react,
Supabase (supabase-js via esm.sh). PWA instalável (manifest + sw.js).
Persistência: Supabase (Auth e-mail/senha, tabelas profiles/activities/
notifications, buckets de foto; RLS). Schema em supabase/schema.sql e
supabase/migrations/. Variáveis em .env (VITE_SUPABASE_URL / _ANON_KEY).
AINDA em localStorage: amigos fictícios, reações e notificações enviadas aos
amigos (ver HANDOFF.md). Backend próprio e testes automatizados não existem.

Telas funcionando:
- Login: cadastro e entrada reais (Supabase Auth). Os 4 personagens fictícios
  (Felipe, Thiago, Nicole, Ciclano, em src/data/characters.js) NÃO são mais
  login: viram amigos fictícios do feed e perfis públicos, com ~180 dias de
  treinos sintéticos.
- Treinar (/register, RegisterActivity): registra treino de verdade (esporte,
  duração, km, comentário, humor, foto com compressão e expiração de 60 dias),
  com modal de confirmação. Grava em `activities` e alimenta streak, tira de
  frequência e heatmap. Migra treinos antigos do localStorage no login.
- Perfil: foto, @usuário, bio, modalidade, escudo/moldura por esporte,
  estatísticas reais, heatmap anual (3 tons + DaySheet), histórico mensal
  (/history/:yyyyMM). Salva em `profiles`.
- Amigos: feed, "Incentivar amigos" (lista compacta: empurrão/em alta),
  perfil público (/athlete/:id) com heatmap de 6 meses, sininho.
- Home (feed social): resumo real do usuário, "Treinar" (câmera direto),
  próximo treino (chip), stories da semana (só amigos com story), marcos de
  sequência, feed de amigos, 3 reações (Fogo/Força/Cutucar), sininho.
- Ranking: período (semana/mês), mini-ranking nos amigos.
- Navegação: lateral no desktop, inferior no mobile (Treinar, Ranking, Amigos...).
- Existem rotas legadas do app-academia (/teacher, /academy,
  /teacher-checklist) ainda no código; fora do foco B2C atual.

Ainda fixo/mock: amigos (characters.js), reações e notificações entre perfis
(localStorage, só local), tabelas `friendships`/`reactions` criadas no schema
mas ainda sem uso no front.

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
- A criar quando entrar backend: code-reviewer e security-auditor (ver repo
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

Feito: Registrar atividade; backend Supabase (login real, atividades,
perfis, notificações em lib/hooks); PWA.
1. Amigos reais — usar `friendships`/`reactions` no front e ligar o sininho
   (NotificationBell/Panel, Friends) ao Supabase; tirar o mock de characters.js.
2. Metas semanais e enriquecimento da Home (ver HANDOFF.md).
3. Agente designer — cara premium.
4. Criar code-reviewer e security-auditor (backend já existe; segurança é
   obrigatória com dados/senhas).

## Pendências anotadas

- Decisão de marca (DojoApp vs Oss Challenge vs outro) — resolver perto de
  compartilhar, com pesquisa de nome/domínio/loja livre.
- Limpar ferramentas extras do Node (Visual Studio Build Tools, Python) do
  computador do Felipe no fim do projeto.
