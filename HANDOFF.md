# HANDOFF — DojoApp (estado atual)

> Este documento substitui o handoff original (que descrevia o app como "só
> frontend, nada funciona"). Aquele retrato está DESATUALIZADO. Abaixo, o que
> realmente funciona hoje, testado no navegador pelo Felipe.

Data: 2026-12-19 (atualizado a partir do código real). Leia junto com o CLAUDE.md.

## Resumo em uma linha

O DojoApp é um hub social de atividade física (B2C, estilo Gym Rats + Strava).
Já tem backend Supabase (login real, perfil, treinos, fotos, notificações) e a
tela Registrar atividade. O que falta ser real: o lado social entre pessoas
(amigos ainda são personagens fictícios).

## O que JÁ funciona (conferido no código)

Login e conta (Supabase Auth):
- Cadastro e login por e-mail/senha (`Login.jsx`, `AuthContext.jsx`). Rotas
  protegidas por `RequireAuth`. A entrada rápida por personagens foi removida.

Perfil (tabela `profiles`):
- Nome, @usuário, bio, modalidade, peso, altura, faixa, moldura/escudo, emblema
  e próximo treino gravam via `updateUser` (update real) e persistem.
- Foto de perfil sobe pro bucket do Supabase Storage.
- Heatmap anual (6 meses, 3 tons) com DaySheet e histórico mensal navegável
  (`/history/:yyyyMM`).

Registrar atividade (`/register`, tabela `activities`):
- Modalidade, duração, distância (km), humor, comentário e foto (comprimida;
  expira em 60 dias via migration 003). Modal de confirmação antes de salvar.
- Sequência (streak) e marcos de 7 em 7 dias calculados dos treinos reais, com
  recompensa visual. Treinos antigos do localStorage migram sozinhos no login.
- Hook `useActivities` re-busca ao gravar e ao voltar pra aba.

Home (`/student`):
- Hero com escudo, "Treinei hoje" / último treino, sequência, próximo treino,
  tira da semana — tudo dos treinos reais. Botão leva a /register.
- Stories dos amigos (só quem tem foto), feed, marco e mini-ranking.
- Sininho com badge lê `notifications` do Supabase (`useNotifications`).

Perfil público (`/athlete/:id`): heatmap de 6 meses, igual ao do perfil próprio.

Navegação: lateral no desktop, inferior no mobile. PWA básico (manifest + sw.js).

Build: `npm run build`. Rode antes de commitar (não rodado nesta atualização
de docs; só código conferido por leitura).

## O que é FIXO/demo (ainda não é dado real)

- Amigos: os 4 personagens de `src/data/characters.js` (com ~180 dias de
  treinos sintéticos). Tabela `friendships` existe no SQL mas nenhum código
  usa. Feed de amigos, Ranking, Friends e `/athlete/:id` leem desses
  personagens.
- Reações Fogo/Força/Cutucar: contador e limites diários em localStorage
  (`dojoReactionDeltas`, `dojoReactSent_<id>`). Tabelas `reactions` e
  `story_views` existem no SQL, sem uso no código.
- Incentivos da aba Amigos: `sendIncentive` ainda grava em localStorage
  (`dojoNotifications_<id>`), enquanto o sininho lê do Supabase — não se
  encontram. `addNotification` (lib/notifications.js) existe, mas ninguém chama.
- Ranking: sobre personagens fictícios + você.
- Resquícios do app-academia: TeacherHome, AcademyHome (mock), TeacherChecklist
  e título "Academia de Artes Marciais" no App.jsx.
- `Profile.jsx` tem um toast "Vamos avisar" (plano competidor),
  placeholder.

## Arquitetura de dados (hoje)

Supabase: `profiles`, `activities`, `friendships`, `reactions`, `notifications`,
`story_views` (RLS em todas), buckets `training-photos` e de foto de perfil.
SDK via esm.sh (src/lib/supabase.js), não via npm. Env no `.env`
(modelo em `.env.example`). SQL: `supabase/schema.sql` + `migrations/001..003`,
rodadas à mão no SQL Editor (a 003 pede, opcional, cron diário de expiração).

localStorage (só o que sobrou): reações, limites de reação, incentivos da aba
Amigos e `dojoProfile_<id>` dos personagens fictícios.

## Próximos passos

Já entregue desde a versão anterior deste documento: Registrar atividade,
"Treinei hoje" e último treino na Home (B, E), marcos de sequência (D),
heatmap no perfil público (G), backend Supabase com login real e fotos (parte
de K).

### Curto prazo

1. Amigos reais: usar `friendships` no lugar de `characters.js` (feed, Ranking,
   Friends, `/athlete/:id`). É o que falta pro app ser social de verdade.
2. Ligar reações e incentivos ao Supabase (`reactions`, `addNotification`) —
   hoje o incentivo não chega no sininho.
3. Meta semanal real (H). O resumo "20/60 aulas" já saiu da Home; falta o
   substituto.
4. Selo "✓ hoje" nos amigos (C) e hierarquia no feed (F) — só fazem sentido
   com amigos reais.

### Médio prazo

- H. Metas semanais/mensais com barra de progresso real.
- I. Ideia guardada: moldura reage à ausência (esfria sem treinar).
- J. Agente DESIGNER (contestador criativo, cara premium).
- Agentes code-reviewer e security-auditor (já há senhas e dados no Supabase).
- Limpar telas legadas de academia (Teacher/Academy).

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

Status: o passo 1 (PWA) já existe — manifest.webmanifest, sw.js e ícones em
public/. Como login e treinos agora vivem no Supabase, o app instalado no
celular entra com a mesma conta e vê os mesmos dados.

## Como continuar

Leia o CLAUDE.md para o modo de trabalho. Rode o app com `npm run dev` (precisa do
`.env` com as chaves do Supabase). Antes de
qualquer commit, `npm run build`. Commits pequenos. Não reconstrua o que já
funciona — especialmente o salvamento de perfil e treinos, que está correto.
