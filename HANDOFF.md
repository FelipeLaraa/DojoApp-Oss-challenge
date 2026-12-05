# HANDOFF — DojoApp (estado atual)

> Este documento substitui o handoff original (que descrevia o app como "só
> frontend, nada funciona"). Aquele retrato está DESATUALIZADO. Abaixo, o que
> realmente funciona hoje, testado no navegador pelo Felipe.

Data: 05/12/2026 (revisado contra o código). Leia junto com o CLAUDE.md.

## Resumo em uma linha

O DojoApp pivotou para um hub social de atividade física (B2C, estilo
Gym Rats + Strava). Várias funções JÁ salvam e funcionam de verdade — não é mais
protótipo visual.

## O que JÁ funciona (testado)

Salvamento real (Supabase desde 10/2026):
- Login real por e-mail/senha (Supabase Auth). O login por personagem saiu.
- O perfil SALVA de verdade em `public.profiles`: nome, @usuário, bio,
  modalidade, peso, altura, faixa, moldura, emblema e foto (bucket
  `profile-photos`). Persiste e funciona em qualquer aparelho.
- "Registrar atividade" (`/register`, aba "Treinar") EXISTE e salva em
  `public.activities`: esporte, duração, distância, humor, comentário e foto
  (comprimida, expira em 60 dias via migration 003, bucket `training-photos`).
  Há modal de confirmação antes de salvar. Treinos antigos do localStorage são
  migrados uma vez no login (`activityMigration.js`).
- Streak, tira da semana, treinos de hoje, histórico anual (YearHeatmap) e
  mensal (`/history/:yyyyMM`) usam os treinos reais (hook `useActivities`).
- "Próximo treino" (chip na Home) grava em `profiles.next_workout`.
- Perfil público do atleta (`/athlete/:id`) tem heatmap de 6 meses.
- PWA: manifest + service worker em `public/`.

Hub social (o coração do app) — ainda HÍBRIDO:
- Home é um feed social (sem posts, sem curtidas): seu resumo + stories (só
  amigos com foto) + "Precisa de um empurrão" + feed de atividade dos amigos.
- 3 reações de 1 toque (Fogo, Força, Cutucar) com limite diário por amigo.
- Sininho de notificações com badge, responder e "Devolver fogo".
- Aba Amigos: feed + incentivo (item + mensagem) + notificações; Ranking.
- ATENÇÃO: os amigos são os 4 personagens de `characters.js` (com treinos
  sintéticos), e reações, notificações do sininho e views de story ficam em
  localStorage. O ciclo social ainda NÃO é real entre usuários de verdade.

Molduras temáticas por esporte: Luta, Levantamento, Corrida, Natação — cada uma
com cor própria e um emblema (SVG) no canto. (São pequenas de propósito; o
refino visual fica pro agente designer.)

Navegação: lateral no desktop, inferior no mobile.

Build: `npm run build` passa limpo. Rode sempre antes de commitar.

## O que é FIXO/placeholder (ainda não é dado real)

- Amigos: 4 personagens fictícios de `characters.js` (status, treinos
  sintéticos de ~180 dias, marcos). Não há amizade real entre usuários.
- Reações (`lib/reactions.js`), notificações do sininho/Amigos
  (`NotificationBell`, `NotificationPanel`, `Friends`) e views de story:
  localStorage. O contador é local, não compartilhado.
- Tabelas `friendships`, `reactions`, `notifications`, `story_views` já estão no
  `supabase/schema.sql`. `lib/notifications.js` e `hooks/useNotifications.js`
  existem, mas nenhuma tela os importa ainda.
- Telas legadas de academia (`TeacherHome`, `AcademyHome`, `TeacherChecklist`)
  seguem nas rotas, com botões que só mostram toast.
- Botão de plano competidor no Perfil: só toast ("Vamos avisar").

## Arquitetura de dados (hoje)

Supabase (SDK via esm.sh, `src/lib/supabase.js`; env `VITE_SUPABASE_URL` e
`VITE_SUPABASE_ANON_KEY`; schema e migrations em `supabase/`):
- `profiles`, `activities` (+ buckets `profile-photos`, `training-photos`): reais.
- `friendships`, `reactions`, `notifications`, `story_views`: criadas, ainda
  sem uso pela UI (exceto a lib de notificações, não ligada).

localStorage (resto, legado do modelo antigo):
- `dojoProfile_<id>` — perfis dos personagens fictícios (amigos).
- `dojoNotifications_<id>`, `dojoNotifSeen_<id>` — notificações e último visto.
- `dojoReactionDeltas`, `dojoReactSent_<id>` — contadores/limite de reações.
- chave de stories vistos (`FriendsStories`).

## Próximos passos

### Curto prazo — enriquecer a Home (o Felipe pediu, 13/10/2026)

A Home ganhou peças importantes (streak, tira de frequência, contador de
reações com limite), mas ainda está simples. Sugestões, por impacto × esforço:

A. (Feito — o "20/60 aulas" não aparece mais na Home) REMOVER / SUBSTITUIR a "20/60 aulas · 33%" do resumo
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
   - Feito: login real, perfil, treinos e foto do treino.
   - Falta: amigos reais (friendships), reações e notificações no banco
     (hoje localStorage), views de story, e sair de characters.js.
   - Agentes code-reviewer e security-auditor: já há auth e dados, entram agora.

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

O PWA (passo 1) JÁ está no repo (manifest + service worker). Login, perfil e
treinos agora vivem no Supabase e acompanham o usuário entre aparelhos; o que
ainda é localStorage (amigos, reações, notificações) começa do zero em cada
aparelho até o Backend (K acima) ser concluído.

## Como continuar

Leia o CLAUDE.md para o modo de trabalho. Rode o app com `npm run dev` (precisa do `.env` com as chaves do Supabase). Antes de
qualquer commit, `npm run build`. Commits pequenos. Não reconstrua o que já
funciona — especialmente o salvamento, que está correto.
