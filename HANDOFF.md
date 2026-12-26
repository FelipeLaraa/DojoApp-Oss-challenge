# HANDOFF — DojoApp (estado atual)

> Este documento substitui o handoff original (que descrevia o app como "só
> frontend, nada funciona"). Aquele retrato está DESATUALIZADO. Abaixo, o que
> realmente funciona hoje, testado no navegador pelo Felipe.

Data: 2026-12-25 (código verificado até o último commit de 30/10/2026). Leia junto com o CLAUDE.md.

## Resumo em uma linha

O DojoApp pivotou para um hub social de atividade física (B2C, estilo
Gym Rats + Strava). Várias funções JÁ salvam e funcionam de verdade — não é mais
protótipo visual.

## O que JÁ funciona (conferido no código)

Backend Supabase (desde 26/10/2026):
- Login real por e-mail/senha (cadastro + entrada), sessão persistente
  (`AuthContext`). A entrada rápida por personagens saiu do Login.
- Perfil SALVA em `profiles` via `updateUser` (nome, @usuário, bio, modalidade,
  faixa, moldura/escudo, foto no bucket de storage, próximo treino).
- Treinos (`activities`): Treinar (/register) grava esporte, duração, km,
  comentário, humor e foto (comprimida, expira em 60 dias), com modal de
  confirmação. `useActivities` refaz a leitura ao gravar e ao voltar à aba.
  Migração única localStorage -> Supabase no login.
- Notificações: `lib/notifications.js` + `useNotifications` (Supabase) prontos.
- RLS por tabela; schema em `supabase/schema.sql` + `migrations/001-003`.
  Para rodar: copiar `.env.example` para `.env` com URL e anon key.

Dados que agora são reais (vêm dos treinos registrados):
- Streak, tira de frequência/semana, stories da semana, estatísticas do
  perfil, heatmap anual (3 tons, DaySheet), histórico mensal (/history/:yyyyMM),
  ranking por período, marcos de sequência na Home.

Hub social:
- Home: resumo real, botão Treinar (câmera direto), chip de próximo treino,
  stories de amigos, "Precisa de um empurrão", feed de amigos, 3 reações
  (Fogo/Força/Cutucar) com limite diário, sininho com badge.
- Amigos: "Incentivar amigos" (lista compacta, abas empurrão/em alta), feed,
  ranking dos amigos. Perfil público (/athlete/:id) com heatmap de 6 meses.
- Molduras temáticas por esporte (Luta, Levantamento, Corrida, Natação).
- Navegação lateral (desktop) / inferior (mobile). PWA instalável
  (manifest + `sw.js`, cache dojo-v2).

Build: `npm run build` (o script chama `tools/generate-llms.js || true`; a
pasta `tools/` não existe no repo, o `|| true` ignora). Rode antes de commitar.

## O que ainda é FIXO/mock/local

- Amigos: os 4 personagens de `characters.js` (com ~180 dias de treinos
  sintéticos). As tabelas `friendships` e `reactions` existem no schema, mas
  o front não as usa ainda.
- Reações e envio de incentivo entre perfis: ficam em localStorage
  (`dojoNotifications_<id>`, `dojoNotifSeen_<id>`, contadores de reação) —
  só funcionam no aparelho. `NotificationBell`, `NotificationPanel` e
  `Friends.jsx` ainda leem/escrevem localStorage, mesmo com a lib Supabase pronta.
- Stories vistos (`FriendsStories`) em localStorage.
- Perfil: botão "plano competidor" só mostra toast ("Vamos avisar").
- Treinar: opção marcada "em breve" na tela de registro (RegisterActivity).
- Rotas legadas do app-academia (/teacher, /academy, /teacher-checklist):
  código antigo, fora do foco atual.

## Arquitetura de dados (hoje)

- Supabase: `profiles`, `activities`, `notifications` (+ `friendships`,
  `reactions`, `story_views` no schema), buckets de fotos.
- localStorage: só o que está listado em "FIXO/mock/local" acima
  (`dojoProfile_<id>` serve só aos personagens fictícios).
- Limite conhecido: notificações/reações entre perfis ainda não cruzam
  aparelhos até migrarem pro Supabase.

## Próximos passos

### Curto prazo — amigos reais + enriquecer a Home (o Felipe pediu, 13/10/2026)

0. Amigos reais: usar `friendships`/`reactions` e ligar sininho/Incentivar ao
   Supabase (hoje localStorage), substituindo characters.js.

Registrar atividade JÁ existe (Treinar). A Home ganhou streak, tira de
frequência, stories, marcos e contador de reações, mas ainda dá pra evoluir
(itens abaixo; B, C e D parcialmente atendidos — conferir antes de fazer). Sugestões, por impacto × esforço:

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
   Já aparece na Home e Ranking. O perfil público já tem o heatmap de 6 meses; a tira de frequência em si ainda não.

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

K. Backend (Supabase) — PARCIALMENTE FEITO (login, perfis, treinos, fotos,
   notificações em lib). Falta:
   - Contador de reações compartilhado de verdade (hoje é local)
   - Dados reais de amigos (hoje são fixos em characters.js)
   - Entrada dos agentes code-reviewer e security-auditor (agora relevante)

## Rota pra virar app de celular (sem reescrever)

O app já foi construído mobile-first (viewport 375px, nav flutuante, touch
targets grandes). O trabalho pesado já está feito. Rota recomendada, do
mais fácil pro mais trabalhoso:

1. **PWA** (FEITO; grátis, 1-2h). Adicionar manifest + service worker. O usuário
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

O PWA JÁ foi feito (16/10/2026, cache `dojo-v2`). Com Supabase, perfil e
treinos acompanham o login em qualquer aparelho; o que ainda é local
(amigos/reações/notificações entre perfis) começa do zero em cada aparelho.

## Como continuar

Leia o CLAUDE.md para o modo de trabalho. Crie `.env` a partir de `.env.example`
e rode o app com `npm run dev`. Antes de
qualquer commit, `npm run build`. Commits pequenos. Não reconstrua o que já
funciona — especialmente o salvamento, que está correto.
