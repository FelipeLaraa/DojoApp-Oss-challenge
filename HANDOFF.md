# HANDOFF — DojoApp (estado atual)

> Este documento substitui o handoff original (que descrevia o app como "só
> frontend, nada funciona"). Aquele retrato está DESATUALIZADO. Abaixo, o que
> realmente funciona hoje, testado no navegador pelo Felipe.

Data: 12/12/2026. Leia junto com o CLAUDE.md.

## Resumo em uma linha

O DojoApp é um hub social de atividade física (B2C, estilo Gym Rats + Strava).
Já tem backend Supabase com login real e registro de treinos reais. O lado
social (amigos, notificações, reações) ainda roda sobre dados fictícios e
localStorage.

## O que JÁ funciona (Supabase)

- Login e cadastro reais (e-mail + senha). Sessão persiste. A entrada rápida
  por personagens foi removida.
- Perfil SALVA de verdade em `public.profiles` via `updateUser`: nome,
  @usuário, bio, modalidade, peso, altura, faixa, moldura, emblema, foto
  (bucket `profile-photos`) e "próximo treino".
- Registrar atividade (/register): esporte, duração, distância, humor,
  comentário e foto (comprimida, expira em 60 dias via migration 003). Grava
  em `activities`. Confirmação antes de salvar. Treinos antigos do
  localStorage migram sozinhos no login (uma vez).
- Home (/student): escudo com moldura, streak, tira da semana, CTA "treinei
  hoje" (coral antes, verde depois), chip de próximo treino, stories de amigos,
  marcos de sequência, ranking de amigos e feed. Os números do SEU resumo são
  reais (vêm de `activities`).
- Calendário: heatmap anual (3 tons, toque abre DaySheet) e histórico mensal
  navegável (/history/:yyyyMM).
- Molduras temáticas por esporte (Luta, Levantamento, Corrida, Natação).
- Navegação lateral no desktop, inferior no mobile. PWA básico (manifest +
  service worker).
- Build: `npm run build` (precisa das variáveis VITE_SUPABASE_URL e
  VITE_SUPABASE_ANON_KEY). Rode sempre antes de commitar.

## O que ainda é FIXO/localStorage (não é dado real)

- Amigos: os 4 personagens de `src/data/characters.js`, com ~180 dias de
  treinos sintéticos. Feed, ranking, stories e perfil público (/athlete/:id)
  mostram esses dados, não pessoas reais. A tabela `friendships` existe no
  schema mas não é usada.
- Notificações e incentivos: a UI (sininho, painel, aba Amigos) grava em
  localStorage (`dojoNotifications_<id>`, `dojoNotifSeen_<id>`). O módulo
  Supabase (`src/lib/notifications.js`, `useNotifications`) está pronto, mas
  não foi ligado à UI.
- Reações Fogo/Força/Cutucar: contador e limite diário em localStorage
  (`dojoReactionDeltas`, `dojoReactSent_<id>`).
- Stories vistos: localStorage.
- Telas herdadas do app-academia sem uso no hub (TeacherHome, AcademyHome,
  TeacherChecklist) — ainda rotas ativas.

## Arquitetura de dados (hoje)

Supabase (schema em `supabase/schema.sql`, migrations em `supabase/migrations/`,
rodadas manualmente no SQL Editor):
- Tabelas: `profiles`, `activities`, `friendships`, `reactions`,
  `notifications`, `story_views`.
- Storage: buckets `training-photos` e `profile-photos`.
- Em uso pelo app hoje: `profiles`, `activities` e os dois buckets.

localStorage (só o que ainda não migrou): notificações, reações, stories vistos
e o mapa de perfis dos personagens fictícios (`dojoProfile_<id>`).

## Próximos passos

### Curto prazo — enriquecer a Home (o Felipe pediu, 13/10/2026)

A Home ganhou peças importantes (streak, tira de frequência, contador de
reações com limite), mas ainda está simples. Sugestões, por impacto × esforço.
Status em 12/12/2026 (conferido no código): A já feito (o resumo "aulas" não
existe mais na Home), B feito (CTA "treinei hoje"), D feito (MilestoneCard,
marcos 7/14/30/50/100/365), G feito (heatmap no perfil público). C, E e F não
foram verificados como completos — revisar antes de tratar como pendentes.

A. REMOVER / SUBSTITUIR a "20/60 aulas · 33%" do resumo
   É resquício do app-academia antigo. Hoje confunde — "aulas" não faz sentido
   num hub genérico. Opções: substituir por "meta da semana" (ex: 4 treinos,
   1/4 ✓) OU remover até existir meta real.

B. "Treinou hoje?" em destaque no resumo
   Antes do treino de hoje: botão grande "Treinei hoje" direto no resumo.
   Depois do treino: "✓ Treino de hoje · há Xh · Natação" como memória.
   Pequeno, muda MUITO a sensação de uso diário.

C. Selo "✓ hoje" nos amigos que treinaram no dia
   Prova social forte. Olhar na Home e ver quem já se mexeu puxa a sua vez.

D. Marcos de sequência celebrados
   7 / 14 / 30 / 100 dias ganham badge visual (brilho, confete, cor especial)
   em vez de só mudar o número do hit. Hoje 1 e 42 têm "o mesmo peso visual".

E. "Último treino" no resumo
   Linha curta: "último: há 2h · Natação · 45 min". Transforma o registro em
   memória viva, não só número que subiu.

F. Hierarquia no feed
   Quem bateu marco hoje aparece no topo com destaque. Quem está em alta
   (streak subindo) ganha ênfase. Hoje tudo tem o mesmo peso.

G. Perfil público do atleta (/athlete/:id) ganha a tira de frequência
   Já aparece na Home e Ranking. Falta esse último lugar.

### Médio prazo

H. Sistema de metas semanais/mensais
   "Sua meta: 4 treinos esta semana · 1/4 ✓". Alimenta uma barra de
   progressão REAL (substitui a de "aulas" chumbada). Combustível do motor
   Duolingo.

I. Ideia guardada: moldura reage à ausência
   Moldura esfria/apaga quando o usuário fica tempo sem treinar e esquenta ao
   voltar. Liga visualmente com o streak. Conversamos sobre isso em 13/10;
   encaixa depois do loop registro+streak estar bem assentado.

J. Agente DESIGNER (contestador criativo, cara premium)
   Já previsto no CLAUDE.md. Com a Home esticada, é a hora dele passar o olho
   crítico (cores, tipografia, hierarquia visual, conceito). Mandato de
   discordar; não é "fazer bonito", é desafiar escolhas.

### Longo prazo

K. Backend (Supabase) — PARCIALMENTE FEITO
   Feito: login real multi-aparelho, perfil, treinos e fotos (treino e perfil).
   Falta:
   - Amizades reais (`friendships`) no lugar dos personagens fixos
   - Notificações/incentivos e reações compartilhadas de verdade
   - Entrada dos agentes code-reviewer e security-auditor (agora faz sentido:
     há senhas e RLS)

## Rota pra virar app de celular (sem reescrever)

O app já foi construído mobile-first (viewport 375px, nav flutuante, touch
targets grandes). O trabalho pesado já está feito. Rota recomendada, do
mais fácil pro mais trabalhoso:

1. **PWA** (grátis, 1-2h). Adicionar manifest + service worker. O usuário
   abre o app no navegador do celular → "Adicionar à tela inicial" → vira
   ícone com splash, abre fullscreen sem barra do navegador, funciona
   offline. Zero loja, zero custo. Limite: notificação push limitada no
   iOS (Android ok). PERFEITO pra testar com amigos agora e validar.

2. **Capacitor** (1-2 semanas, pra lançar sério). Embrulha o React atual
   num container nativo iOS/Android. Mesmo código, vira .apk/.ipa.
   Google Play: $25 uma vez. App Store: $99/ano + revisão manual + Mac
   obrigatório pra publicar iOS. Faz sentido quando o backend existir.

3. **React Native** (meses). Reescreve usando componentes nativos. Overkill
   enquanto não tiver milhares de usuários pedindo performance que PWA/
   Capacitor não dão. Hoje não vale.

O PWA básico já existe (manifest + service worker em `public/`). Como login e
treinos agora estão no Supabase, instalar no celular mantém a conta e os
treinos. O que ainda é localStorage (notificações, reações) começa do zero em
cada aparelho até migrar (K acima).

## Como continuar

Leia o CLAUDE.md para o modo de trabalho. Rode o app com `npm run dev`. Antes de
qualquer commit, `npm run build`. Commits pequenos. Não reconstrua o que já
funciona — especialmente o salvamento, que está correto.
