# HANDOFF — DojoApp (estado atual)

> Este documento substitui o handoff original (que descrevia o app como "só
> frontend, nada funciona"). Aquele retrato está DESATUALIZADO. Abaixo, o que
> realmente funciona hoje, testado no navegador pelo Felipe.

Data: 2027-01-01 (revisão de sincronia com o código). Leia junto com o CLAUDE.md.

## Resumo em uma linha

O DojoApp pivotou para um hub social de atividade física (B2C, estilo
Gym Rats + Strava). Várias funções JÁ salvam e funcionam de verdade — não é mais
protótipo visual.

## O que JÁ funciona

Backend Supabase (auth, Postgres com RLS, Storage) — multi-aparelho de verdade:
- Login/cadastro reais por e-mail e senha (`AuthContext`, `Login.jsx`). A entrada
  rápida por personagem saiu.
- Perfil em `profiles`: nome, @usuário, bio, modalidade, faixa, moldura, foto
  (bucket `profile-photos`) e próximo treino. "Salvar" grava no banco.
- Registrar atividade (`/register`): modalidade, duração/distância, comentário,
  mood, foto (comprimida, ~200 KB; expira em 60 dias) e modal de confirmação.
  Grava em `activities` (bucket `training-photos`). Já alimenta streak, semana,
  stories, heatmap e histórico mensal (`/history/:yyyyMM`).
- `useActivities` refaz o fetch ao registrar e ao voltar pra aba.
- Migração one-shot dos treinos antigos do localStorage pro Supabase no login
  (`activityMigration.js`).
- Notificações: `lib/notifications.js` + `useNotifications` (tabela
  `notifications`, badge de não lidas, marcar como lidas).
- PWA básico: `manifest.webmanifest` + `sw.js` registrado em `main.jsx`.

Telas: Login, Home ("Seu dia": escudo, CTA, streak, semana, próximo treino,
marcos, stories de amigos, ranking, feed), Registrar, Perfil (molduras por
esporte, heatmap anual de 3 tons + DaySheet, teaser Pro), Amigos (feed,
incentivo, lista compacta de quem cutucar), Perfil público `/athlete/:id`
(heatmap de 6 meses), Ranking e Histórico do mês.

Reações: Fogo/Força/Cutucar com limite diário por amigo.

Build: `npm run build` (roda `tools/generate-llms.js || true` e depois
`vite build`; a pasta `tools/` não existe no repo, o `|| true` ignora).
Rode sempre antes de commitar.

## O que AINDA é localStorage / fixo / mock

- Os amigos são os 4 personagens fictícios de `characters.js` (Felipe, Thiago,
  Nicole, Ciclano), com ~180 dias de treinos sintéticos. A tabela `friendships`
  existe no schema, mas nenhuma tela a usa. Migração prevista ("Etapa 4").
- Friends.jsx ainda grava incentivos em `dojoNotifications_<id>`; Ranking e
  AthleteProfile leem `dojoProfile_<id>`; reações e limite diário em
  `lib/reactions.js` (localStorage, contador não é compartilhado).
- TeacherHome, AcademyHome e TeacherChecklist: resquício do app-academia, dados
  mock, fora do fluxo atual.
- Estatísticas numéricas do perfil e status dos personagens: fixos.
- Pro · competidor: só teaser ("em breve").
- Limite: a expiração de foto depende de rodar `delete_expired_photos()` (cron
  pg_cron ou manual, ver migração 003).

## Arquitetura de dados (hoje)

Supabase:
- Tabelas: `profiles`, `activities`, `friendships`, `reactions`, `notifications`,
  `story_views`. Buckets: `training-photos`, `profile-photos`.
- SQL: `supabase/schema.sql` + `supabase/migrations/001..003` (idempotentes,
  Felipe roda no SQL Editor). Env: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`.
- SDK importado via esm.sh em `src/lib/supabase.js` (não está no package.json).

localStorage (resíduos): `dojoProfile_<id>`, `dojoNotifications_<id>`,
`dojoReactionDeltas`, `dojoReactSent_<id>` — ligados aos personagens fictícios.

## Próximos passos

### Curto prazo — enriquecer a Home (o Felipe pediu, 13/10/2026)

A Home ganhou peças importantes (streak, tira de frequência, contador de
reações com limite, próximo treino, marcos, stories) — vários itens abaixo já
foram parcialmente atendidos (B, E, D); revisar antes de atacar. Sugestões, por impacto × esforço:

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
   FEITO: o perfil público já tem heatmap de 6 meses.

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
   Já feito: login real multi-aparelho, treinos, foto do treino, perfil,
   notificações (lib). Falta:
   - Amizades reais (`friendships`) no lugar dos personagens fictícios
   - Reações/incentivos gravando no banco (contador compartilhado)
   - Entrada dos agentes code-reviewer e security-auditor (agora faz sentido)

## Rota pra virar app de celular (sem reescrever)

O app já foi construído mobile-first (viewport 375px, nav flutuante, touch
targets grandes). O trabalho pesado já está feito. Rota recomendada, do
mais fácil pro mais trabalhoso:

1. **PWA** (grátis; versão básica JÁ FEITA). Manifest + service worker. O usuário
   abre o app no navegador do celular → "Adicionar à tela inicial" → vira
   ícone com splash, abre fullscreen sem barra do navegador, funciona
   offline. Zero loja, zero custo. Limite: notificação push limitada no
   iOS (Android ok). PERFEITO pra testar com amigos agora e validar.

2. **Capacitor** (1-2 semanas, pra lançar sério). Embrulha o React atual
   num container nativo iOS/Android. Mesmo código, vira .apk/.ipa.
   Google Play: $25 uma vez. App Store: $99/ano + revisão manual + Mac
   obrigatório pra publicar iOS. Faz sentido agora que o backend existe.

3. **React Native** (meses). Reescreve usando componentes nativos. Overkill
   enquanto não tiver milhares de usuários pedindo performance que PWA/
   Capacitor não dão. Hoje não vale.

O PWA básico já existe (manifest + sw.js). Vale testar no celular ("Adicionar à tela inicial"). Com login Supabase, perfil e treinos acompanham a conta em qualquer
aparelho; só os resíduos em localStorage (amigos fictícios, reações) são por
aparelho.

## Como continuar

Leia o CLAUDE.md para o modo de trabalho. Rode o app com `npm run dev`. Antes de
qualquer commit, `npm run build`. Commits pequenos. Não reconstrua o que já
funciona — especialmente o salvamento, que está correto.
