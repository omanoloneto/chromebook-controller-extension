# Protocolo do Controle de Aula (v4 — Firebase)

> 📌 **Documento compartilhado** — idêntico nos dois repositórios. Ao alterar,
> atualize os **dois**.

Modelo: **Firebase Realtime Database = transporte** (projeto
`controle-de-aula-f53bd`); **celular (app) e Chromebooks (extensão) = clientes**
do RTDB, cada um autenticado com **Auth anônima**. Não há mais servidor local
nem varredura de LAN — os aparelhos podem estar em **redes diferentes**; basta
internet.

A criptografia ponta-a-ponta **continua a mesma do v3**: X25519 + HKDF derivam a
chave de sessão; comandos/relatórios/acks viajam como **envelopes AES-256-GCM
opacos** — o Firebase nunca vê o conteúdo. Em claro no banco ficam apenas:
metadados de pareamento (chaves públicas, `deviceId`, `label`), presença, o
blob do papel de parede (risco aceito, como no v3) e os metadados do arquivo da
unidade (dias, horários do índice, tamanhos — §7). As fotos arquivadas ficam no
**Cloud Storage** do mesmo projeto (plano Blaze), também cifradas ponta a ponta.

```
CELULAR (app, professor)          RTDB          CHROMEBOOK (extensão, aluno)
scan do QR ──► grava bind ───────► ◄─────────── exibe QR {id, pub, tok}
cmd/{push} (envelope) ───────────► ◄─ stream ── executa, ack, deleta
state/rules|wallpaper (envelope) ► ◄─ stream ── aplica (persiste offline)
◄──────────── report (envelope) ── ◄─────────── PUT a cada mudança/60s
◄──────────── presence.lastSeen ── ◄─────────── heartbeat 25s
```

## 1. Layout do banco

```
/devices/{deviceId}/
  meta/ {uid, pub, label, v:4, ext, os?, diag?}
                                    # claro; escrito pela EXTENSÃO (uid = Auth anônima;
                                    # ext = versão da extensão, exibida no app;
                                    # no Celita OS, celita-<versão do pacote> — §6;
                                    # os = versão do Celita; diag = até quando o PC
                                    # grava o diagnóstico, ms do relógio dele, 0 =
                                    # não grava — agente ≥ 1.33, §3 `diagnostico`)
  pairing/ {token}                  # token one-time do QR; ninguém lê (só as rules);
                                    # rotacionado após cada bind e cada unbind
  bind/ {teacherUid, teacherPub, teacherName, token, ts, numero?}
                                    # claro; escrito pelo PROFESSOR ao escanear (TOFU).
                                    # numero (app >= 0.13) = unidade 1..9999 DESTE
                                    # professor — MENOR número livre no pareamento
                                    # (app >= 0.14.1; antes: máx+1); re-parear o mesmo
                                    # PC mantém o número. A extensão exibe "Unidade N"
                                    # grande no popup e assume "Unidade N" como label
                                    # (meta/label). Ausente (app antigo): popup cai
                                    # para o label.
  state/
    rules: "<envelope>"             # snapshot de regras (substitui; PC atrasado lê ao conectar)
    wallpaper: "<envelope>"         # comando set_wallpaper vigente
    classview: "<envelope>"         # snapshot da turma p/ o PC do professor (telão);
                                    # ausente/null = este PC não é o telão
    unit: "<envelope>"              # set_unit vigente (número da unidade editado
                                    # pelo professor depois do pareamento)
    aluno: "<envelope>"             # set_aluno vigente: nome e ano do aluno da
                                    # chamada, para o chat do Celita (§3.2)
    lock: "<envelope>"              # set_lock vigente ("Olhos em mim"; o PC guarda
                                    # cópia local e destrava sozinho no prazo `ate`)
    exam: "<envelope>"              # set_exam vigente (modo prova; idem)
    monitor: "<envelope>"           # set_monitor vigente (grade ao vivo; o professor
                                    # renova a cada 10 s e apaga ao fechar a grade)
  cmd/{pushId}: "<envelope>"        # fila professor→PC (open_url, close_tabs);
                                    # o PC deleta após o ack
  ack/{pushId}: "<envelope>"        # PC→professor; pushId = o do cmd correspondente;
                                    # professor deleta ao ler; PC poda além de 20
  up/{pushId}: "<envelope>"         # fila ALUNO→professor (chat, unblock_request,
                                    # raise_hand); o PC poda além de 20 e > 2 h;
                                    # o professor apaga pedido/mão ao agir, nunca
                                    # chat; qualquer professor apaga > 12 h
  report: {env: "<envelope>", ts}   # último tab_report (sobrescreve); ts = serverTimestamp
  health: {env: "<envelope>", ts}   # último health_report (Celita OS; sobrescreve
                                    # quando muda ou a cada 24 h)
  snapshot: {env: "<envelope>", ts} # última captura (camera_snapshot ou
                                    # screen_snapshot; sobrescreve); o professor
                                    # vinculado ou MEMBRO só apaga (Excluir no app)
  presence/ {lastSeen}              # heartbeat do PC a cada 25s (serverTimestamp)
  mon/                              # canal da MONITORA (§3.1; Celita ≥ 1.40.0)
    pub: "<x25519 b64url>"          # pub da chave da monitora da escola; gravada
                                    # pelo professor liberado
    cmd/{pushId}: "<envelope>"      # fila monitora→PC (só os 4 tipos do §3.1)
    ack/{pushId}: "<envelope>"      # PC→monitora; ela só apaga
    snapshot: {env, ts}             # só screen_snapshot, cifrado para a monitora
    carga: {env, ts}                # carga_report: bateria, tomada, conta aberta
    up/{pushId}: "<envelope>"       # cópia do chat do aluno para MONITORA (§3.2);
                                    # o PC grava e poda, a monitora só apaga

/device_uids/{uid}: deviceId        # índice reverso (escrito pela extensão);
                                    # usado só pelas rules (gate do wallpaper)

/handoff/{canal}: {pub, env, ts}    # login entregue ao app do professor no Celita OS
                                    # (§2.1): escrito pelo celular (conta Google),
                                    # lido e apagado pelo computador (Auth anônima)

/teachers/{teacherUid}/
  devices/{deviceId}: true          # roster que o app escuta

/fcm/{uid}/{chave}: {t, ts}         # token do FCM de cada celular do professor
                                    # (app >= 0.23); chave = sha256(t) em
                                    # base64url, 22 chars. Só o dono lê e grava;
                                    # quem lê é a Cloud Function avisarRecado
                                    # (§3, `up`), que apaga o token recusado.

/wallpapers/{teacherUid}/ {hash, jpeg, ts}   # jpeg = base64 em claro (risco aceito)

/history/{teacherUid}/{sessionId}/  # histórico de aulas (OPCIONAL, gravado
  meta: "<envelope>"                # pelo APP; a extensão não participa).
  ev/{pushId}: "<envelope>"         # sessionId = epoch-ms do início da aula.
                                    # meta = {turma, inicio, fim?, alunos[]};
                                    # ev = {aluno, eventos:[{url,title,ts}]}.
                                    # TUDO cifrado com chave derivada da
                                    # keypair do professor (HKDF,
                                    # info='history-key-v1') — só o celular
                                    # dele decifra; reinstalar o app torna o
                                    # histórico antigo indecifrável. Rules:
                                    # owner-only. Retenção: até apagar na UI.

/school/                            # workspace da escola (app >= 0.15; SÓ o app,
                                    # o GTK do Celita e — só schoolUid e wifi/ — o
                                    # agente; a extensão NUNCA lê /school). Escola
                                    # FECHADA: porteiro = MEMBRO (§4).
  meta/ {schoolUid, criadoEm}       # schoolUid = uid do FUNDADOR (bind/history/
                                    # wallpaper dele). meta: lida por qualquer conta
                                    # com e-mail (separa "não há escola" de "não
                                    # liberado"); meta/schoolUid: lida por qualquer
                                    # conta autenticada, inclusive a anônima do
                                    # agente (§7.1). Create-once, pelo próprio
                                    # fundador (e-mail verificado).
  keypair/ {keys, ts}               # keys = keypair da ESCOLA em claro, lida só
                                    # por MEMBRO. Create-once, só por quem já é o
                                    # meta/schoolUid (meta primeiro, depois keypair;
                                    # ou as duas num PATCH). Troca = console.
  members/{emailKey}: true          # e-mails liberados pelo fundador (Ajustes →
                                    # Professores da escola). emailKey = e-mail em
                                    # minúsculas com todo "." trocado por ","
                                    # (ana.silva@escola.com.br → ana,silva@escola,com,br);
                                    # exibir trocando "," por ".". Só o fundador
                                    # escreve; MEMBRO lê a lista; cada conta lê a
                                    # própria entrada. O fundador não precisa de
                                    # entrada (entra pelo uid).
  devices/{deviceId}: true          # roster único da escola
  stores/{k}: {rev, env}            # k = turmas|rules|units|names|prova; env =
                                    # arquivo local inteiro {json} cifrado com
                                    # chave HKDF da keypair da escola
                                    # (info 'school-store-v1'); LWW por rev
                                    # (relógio do servidor)
  aulas/{deviceId}: {uid, ts, env}  # trava "1 PC em 1 aula por vez"; env =
                                    # {professor, turma} cifrado; heartbeat
                                    # renova ts a cada 5 min com a aula
                                    # aberta; órfã >15min sofre takeover
                                    # (validado nas rules). Celular (app >=
                                    # 0.30.0): renova também com o app
                                    # fechado (serviço em primeiro plano),
                                    # por transação que não recria nó
                                    # apagado; com o app aberto ou fechado,
                                    # deixa de renovar 6 h depois do início
                                    # da aula
  wifi/                             # Wi-Fi da escola (Celita OS >= 1.30.0, §9).
    meta: {de, ts, kcv}             # SÓ PC DA ESCOLA lê tudo e grava meta, pubs,
    pubs/{deviceId}: "<pub>"        # chaves e redes; MEMBRO lê só meta, pubs,
    chaves/{deviceId}: {de, env}    # entregas e o próprio guardioes/{uid} (§4).
    guardioes/{uid}: {pub, ts}      # meta = create-once, o PC que criou a chave
      chave: {de, env}              # da frota; kcv = HMAC dela (Celita >= 1.31.0);
    entregas/{deviceId}/{uid}:      # pubs = a meta/pub do próprio PC; chaves = a
      {pub, env, kcv}               # chave da frota selada para o PC por um PC que
    redes/{id}: {env, ts}           # já a tem; guardioes = a pública do celular de
                                    # um professor (app >= 0.29.0) e a chave selada
                                    # para ele por um PC; entregas = a chave selada
                                    # por esse celular para um PC; redes = uma rede
                                    # cifrada com a chave da frota (ts = servidor)

/backup/{teacherUid}/               # backup p/ troca de celular (SÓ o app).
  keypair: "<blob PBKDF2+AES>"      # teacher_key.txt cifrado pelo PIN do prof
                                    # (PBKDF2-HMAC-SHA256, salt no blob) — nem
                                    # o banco abre; PIN errado/esquecido = inútil.
  stores: "<envelope>"             # JSONs locais (turmas/nomes/regras/favoritos/
                                    # prefs/aula) cifrados com a chave do
                                    # histórico. Rules owner-only.

/home/escola/                       # página inicial dos alunos (SÓ o app).
  rev: 1757300000000                # ÚNICO nó de leitura pública do banco: quem
  cfg: "{\"titulo\":...}"             # lê é escolacelita.com/home, uma página web
                                    # comum, que não tem como se autenticar. O
                                    # conteúdo é uma lista de links — sem aluno,
                                    # sem device, sem nada sigiloso — e por isso
                                    # vai em claro, não cifrado. Escrita só por
                                    # MEMBRO da escola (§4). No Celita OS o
                                    # agente também lê: `cfg.url` vira a política
                                    # do Chromium da página inicial (§6).

/home/menu/ {rev, ids[≤24]}         # apps fixados no menu dos alunos (público,
                                    # escrita MEMBRO); o agente do Celita grava
                                    # /etc/celita/menu-fixados quando a lista muda

/thumbs/{deviceId}/ {env, ts}       # última miniatura da tela (thumb_snapshot), só
                                    # enquanto há state/monitor vigente; o device
                                    # grava, professor/MEMBRO lê e só apaga. Fora de
                                    # /devices/{id} de propósito (streams do nó inteiro)

/diag/{deviceId}/{sessão}/{pushId}  # diagnóstico de Wi-Fi e da tampa (SÓ Celita OS,
                                    # comando `diagnostico`): texto JSON em claro,
                                    # gravado só pelo device; nenhum cliente lê
                                    # (console / `firebase database:get`)

/archive/{deviceId}/                # arquivo de 15 dias da unidade (SÓ Celita OS,
  nav/{dia}/{pushId}: {env, ts}     # SÓ PC vinculado à escola — §7). Gravado pelo
                                    # agente; lido pelo app. nav = lotes nav-v1
                                    # (env = envelope, ts = serverTimestamp).
  navmon/{dia}/{pushId}: {env, ts}  # cópia dos lotes para a MONITORA (§3.1;
                                    # Celita >= 1.41.0), sem `foto`
  fotos/{dia}/{ts13}: {u, r, l?}    # índice das fotos: ts13 = ms com 13 dígitos;
                                    # u = uid anônimo do agente que enviou; r =
                                    # 16 bytes aleatórios em base64url (22 chars);
                                    # l = true só na foto de entrada na conta
                                    # (Celita >= 1.30; a galeria do app a usa).
                                    # dia = AAAA-MM-DD em UTC−3 (§7.2). Fora de
                                    # /devices/{id} de propósito: agente e
                                    # extensão fazem stream do nó inteiro.
```

**Cloud Storage** (bucket `controle-de-aula-f53bd.firebasestorage.app`):

```
fotos/{uid}/{dia}/{ts13}_{r}.bin    # objeto foto-v1 (§7.3), < 400 KiB; uid, dia,
                                    # ts13 e r iguais aos do índice. Apagado pela
                                    # regra de ciclo de vida do bucket (idade > 15
                                    # dias, prefixo fotos/): firebase/storage-
                                    # lifecycle.json, aplicada no console (§8).
midia/{uid}/{mid}/{r}_{n}.bin       # parte de um envio sob pedido (§7.7).
nuvem/{uid}/{mid}/{r}_{n}.bin       # parte da cópia na nuvem (§7.7); apagada
                                    # pela regra de ciclo de vida (idade > 30
                                    # dias, prefixo nuvem/).
```

**Presença:** o cliente REST/SSE não tem `onDisconnect`, então presença é
heartbeat — `PUT presence/lastSeen = serverTimestamp` a cada **25s**. O app
considera **online** se `agora - lastSeen < 60s` (comparação com timestamps do
servidor, corrigida por `.info/serverTimeOffset`).

## 2. Pareamento (QR + TOFU)

A extensão gera (1x) seu par X25519 (`devicePub`/`devicePriv`), um `deviceId` e
um **token de pareamento** (16 bytes aleatórios, base64url). O QR exibido no
Chromebook (popup e página em tela cheia) codifica JSON:

```json
{ "v": 4, "id": "<deviceId>", "pub": "<devicePub b64url>", "tok": "<token b64url>", "label": "Chromebook-ab12" }
```

Fluxo:

1. **Extensão** autentica (Auth anônima), registra `meta/`, `pairing/token` e
   `/device_uids/{uid}`, e fica em estado "aguardando pareamento" escutando o
   próprio nó.
2. **Professor escaneia** o QR com o app. O app deriva a chave de sessão
   (X25519+HKDF, idêntico ao v3) e grava
   `bind = {teacherUid, teacherPub, teacherName, token, ts, numero}` (`numero`
   = unidade sequencial deste professor, ver §1). As **rules**
   validam: `token` igual ao `pairing/token` atual **e** (nó `bind` vazio **ou**
   mesmo `teacherUid`) — **TOFU imposto no servidor**. Em seguida o app grava o
   roster e o estado vigente (`state/rules` sempre, `state/wallpaper` se
   houver; `state/classview` é gravado se este device for o telão, ou
   **deletado** se não for — mata um snapshot órfão de pareamento anterior).
3. **Extensão** vê o `bind` aparecer no stream: confere o token (defesa em
   profundidade), **fixa** `teacherPub` (TOFU), guarda o `numero`, assume
   `Unidade {numero}` como label (atualiza `meta/label`), deriva a chave de
   sessão e **rotaciona** `pairing/token` — o QR escaneado morre. Começa o
   loop normal.

**Derivação (igual ao v3, paridade testada `keypair.js` ↔ `keypair.dart`):**
`sessão = HKDF-SHA256( X25519(priv, peerPub), salt="controle-de-aula", info="session-key-v3", 32 bytes )`.
(O rótulo `session-key-v3` é um label de KDF, não versão do protocolo — mantido
para não invalidar os testes de paridade.)

Casos de borda:

- **QR velho/reusado** → rules rejeitam (token já rotacionado). App mostra "QR
  expirado — abra o popup da extensão".
- **Re-scan pelo mesmo professor** → permitido (mesmo `teacherUid`), mas exige o
  token atual.
- **Desvincular (aluno)** → extensão deleta `bind`, `report`, `ack`, `presence`
  (limpeza de privacidade), rotaciona o token e volta ao estado de pareamento.
- **Esquecer PC (professor)** → app deleta `bind` + entrada no roster; a
  extensão detecta e volta ao pareamento.
- **Reinstalação do app** (chave/uid do professor perdidos) → o `bind` antigo
  fica preso ao `teacherUid` morto; recuperação = aluno desvincula e re-escaneia.
- **Uid anônimo da extensão perdido** → identidade nova (deviceId novo) +
  re-pareamento. Obs.: no Auth padrão contas anônimas **nunca** expiram; o
  "auto-delete" só existe se o projeto for upgradeado para **Identity
  Platform** — nesse caso, manter a limpeza automática **OFF**.

### 2.1 Login do app do professor no Celita OS pelo celular

O app do professor no Celita OS (`controle-de-aula-professor`) não tem SDK do
Google. Para ter e-mail nas rules (página inicial, escola) ele **entra na conta
do celular**: mostra um QR com uma chave X25519 efêmera e um canal aleatório;
o celular, já logado no Google, entrega o login cifrado para essa chave.

QR do computador:

```json
{ "v": 1, "t": "login", "c": "<canal 16 bytes b64url>", "pub": "<pub efêmera b64url>" }
```

Fluxo:

1. **Computador** gera o par efêmero e o canal, mostra o QR e escuta
   `/handoff/{canal}`.
2. **Celular** lê o QR (o mesmo leitor do pareamento; `t: "login"` distingue),
   obtém um `id_token` fresco do Google, gera um par efêmero próprio, deriva
   `HKDF(X25519(efêmeraCelular, pubComputador))` (mesma derivação do §2) e grava
   `/handoff/{canal} = {pub: <efêmeraCelular>, env, ts}`, com
   `env = seal({v:1, idToken, keys: "<priv:pub do professor>", teacherName, schoolUid?})`.
3. **Computador** abre o envelope, faz `accounts:signInWithIdp` com o `id_token`
   (**sem** vincular a conta anônima: assume o uid do celular), adota a chave do
   professor, guarda nome e escola, apaga o canal e reinicia o cliente. A partir
   daí é o mesmo professor: mesmo uid, mesma chave, mesmos PCs pareados.

Segurança: só quem viu o QR tem o `pub` do canal; o envelope só abre com a
chave efêmera que nunca sai do computador; o `id_token` expira em 1 h e o canal
é apagado ao ser consumido. As rules aceitam escrita só de conta com e-mail e
apagamento de qualquer conta autenticada.

## 3. Transporte cifrado (por sessão)

**Envelope (base64):** `nonce(12) || ciphertext || tag(16)` (AES-256-GCM),
idêntico ao v3. Texto em claro = JSON com cabeçalho **v4**:

```json
{ "sid": 1767369500000, "seq": 7, "ts": 1767369540123, "type": "open_url", ... }
```

- **`sid`** (novo no v4) = época de sessão: epoch-ms amostrado **uma vez** no
  início do processo remetente (app ou documento offscreen). **`seq`** =
  contador monotônico dentro do `sid`.
- **Aceitação (anti-replay, os dois lados):** aceita se `sid > lastSid`
  (época nova → zera contador) **ou** (`sid == lastSid` **e** `seq > lastSeq`);
  então atualiza. O remetente **não** persiste contadores (reinício = `sid`
  novo). O remetente **pode** amostrar um `sid` novo POR MENSAGEM (app ≥ 0.15
  faz isso, no relógio do servidor — necessário no workspace multi-professor:
  com sid fixo por processo, dois celulares alternando comandos no mesmo PC
  derrubariam um ao outro); a regra de aceitação não muda. Racional: o
  Firebase é tratado como transporte não confiável — AEAD barra forja,
  `sid/seq/rev` barra replay.
- **Janela de `ts` por canal** (envelopes agora repousam no banco, não são
  selados na entrega):

| Canal | Guard | Janela de `ts` |
|-------|-------|----------------|
| `cmd/*` (professor→PC) | `(sid,seq)` **persistido** no PC | ≤ 12 h |
| `state/rules` | `payload.rev` monotônico (`>=`), persistido | — (snapshot idempotente) |
| `state/wallpaper` | `payload.hash` ≠ último aplicado | — (cosmético) |
| `state/classview` | `payload.rev` monotônico (`>`), persistido; **delete/envelope ilegível limpa** o snapshot (PC deixa de se considerar telão) | — (snapshot idempotente) |
| `state/unit` | `payload.rev` monotônico (`>`), persistido; ilegível/null **ignora** (número vigente continua — re-pareamento reescreve) | — (snapshot idempotente) |
| `state/aluno` | `payload.rev` monotônico (`>`), persistido (`alunoRev`); nome vazio ou ano fora de 1..9 **apaga**; fim de aula apaga | — |
| `report` (PC→professor) | `(sid,seq)` em memória | ±120 s no recebimento ao vivo; a 1ª leitura ao abrir o app pode ser antiga → aceita, com `lastReportAt` vindo do `ts` (servidor) do nó |
| `health` (PC→professor) | `(sid,seq)` em memória | — (repousa no banco; a idade vem do `ts` do nó) |
| `ack` | `(sid,seq)` em memória | ±120 s |
| `state/lock`, `state/exam` | `payload.rev` monotônico (`>=`, igual reaplica), persistido; nulo/ilegível **não muda**; o PC guarda cópia local e destrava no prazo (`ate − env.ts`, teto 2 h / 4 h) | — |
| `state/monitor` | `payload.rev` monotônico (`>`), persistido; nó apagado = para na hora | `env.ts` ±120 s; prazo `ate − env.ts`, teto 45 s |
| `up/*` (PC→professor) | `(sid,seq)` em memória no professor; dedup por `(deviceId, mid)` | ≤ 12 h no passado, ≤ 120 s no futuro |

O guard de `cmd` é **persistido** no PC porque toda reconexão do stream SSE
re-entrega o nó inteiro (`put` completo) — sem persistência, um comando cujo
delete falhou seria re-executado.

**Ids** (app ≥ 0.20.0, GTK do Celita ≥ 0.13.0): `id` de comando e `mid` são
12 bytes aleatórios em base64url (16 caracteres). Cliente novo apaga só ack de
id que ele emitiu; o PC poda o resto (≤ 20) e repete os 20 últimos acks no
`tab_report` (`aplicado.acks`).

**Escritas do PC fora do canal de comandos** (`up`, `/thumbs`): vão pelo
caminho lateral (401/403 renova o token no máximo 1×/10 min e **não**
reconecta streams). Rules atrasadas nunca derrubam o stream de `cmd`.

### Comandos one-shot (fila `cmd/`)

Mesmos payloads do v3. O professor **`push()`** um envelope por comando; o PC
executa, grava o ack em `ack/{mesmo pushId}` e **deleta** o cmd.

**`open_url`**
```json
{ "type":"open_url", "id":"a42", "payload":{ "url":"https://...", "newTab":true, "focus":true } }
```
`broadcast` (turma toda) = selar e enfileirar o mesmo comando em **cada** device
(envelopes diferem — cada sessão tem sua chave).

Se o navegador estiver **fechado** (pós "encerrar aula"), o cliente **reabre o
Chrome** com uma janela nova já na URL (`chrome.windows.create`) — a extensão
continua viva sem janelas no ChromeOS.

**`close_tabs`** — exatamente UM de `domain` | `url`. Fechar 0 abas ainda é
`ack {ok:true}` (idempotente). Se fechar todas as abas da janela, o cliente abre
uma aba vazia antes:

```json
{ "v":1, "type":"close_tabs", "id":"a43", "payload":{ "domain":"youtube.com" } }
{ "v":1, "type":"close_tabs", "id":"a44", "payload":{ "url":"https://www.youtube.com/watch?v=abc" } }
```

**`close_all_tabs`** (v0.4.1+) — fecha tudo, sem filtro. `closeWindows`
(default `false`):

- `false` → fecha todas as abas, abrindo **1 aba vazia antes** (não derruba a
  janela) — o "limpar abas" avulso.
- `true` → fecha **todas as janelas** do Chrome (`chrome.windows`) — usado
  pelo "Encerrar aula" do app; no ChromeOS o aluno cai na área de trabalho e a
  extensão continua rodando (offscreen não é janela). Em Chrome desktop (dev),
  fechar a última janela pode encerrar o navegador.
- `fimDeAula: true` (app ≥ 0.20.0; ext ≥ 0.7.0; Celita ≥ 0.13.0) — mandado
  pelo "Encerrar aula": além de fechar, o cliente limpa o histórico do chat,
  fecha a janela de chat, apaga pedidos pendentes e contadores de limite.
  Cliente antigo ignora a chave.

Fechar 0 abas/janelas ainda é `ack {ok:true}` (idempotente). Cliente < 0.4.1
responde `ack {ok:false, error:"tipo_desconhecido"}` — inofensivo.

```json
{ "v":1, "type":"close_all_tabs", "id":"a47", "payload":{ "closeWindows": true } }
```

**`show_message`** (v0.4.2+) — sem `popup`: notificação do sistema no
Chromebook (`chrome.notifications`, priority 2; som = padrão). Usado pelo app
para "apitar" no **PC do professor** quando um aluno acessa site proibido.
Com **`popup: true`** (app ≥ 0.15.2, ext ≥ 0.4.8): abre a página "Mensagem do
professor" em aba nova (mensagem individual professor→aluno); `de` = nome do
professor exibido no título. Extensão antiga ignora os campos extras e degrada
para notificação. Caps no executor: `title` ≤ 100, `body` ≤ 500 (era 200),
`de` ≤ 60. Cliente < 0.4.2: `ack {ok:false, error:"tipo_desconhecido"}`.

```json
{ "v":1, "type":"show_message", "id":"a48", "payload":{ "title":"⚠ William", "body":"youtube.com" } }
{ "v":1, "type":"show_message", "id":"a49", "payload":{ "title":"Mensagem do professor", "body":"Volte para a atividade.", "popup":true, "de":"Prof. Manoel" } }
```

**`capture_camera`** (v0.5.0+) — pede **1 foto da webcam** do aluno. A extensão
captura via `getUserMedia` no offscreen document e grava a imagem **cifrada**
(JPEG base64) em `snapshot/` (não no ack — grande demais). O ack traz só
`ok/erro`. **Exige** a policy do admin `VideoCaptureAllowedUrls` com a origem
`chrome-extension://<id>/` na OU dos alunos — senão `getUserMedia` rejeita com
`NotAllowedError` (o offscreen não tem UI para o prompt). O **LED da câmera
acende** durante a captura (hardware, não desligável).
```json
{ "v":1, "type":"capture_camera", "id":"a51", "payload":{} }
```

**`capture_screen`** (agente Celita ≥ 0.5.0; app ≥ 0.16.0) — pede **1 captura
da tela** do aluno. Só o agente do Celita OS atende (a extensão sozinha responde
`tipo_desconhecido`): a imagem vai cifrada em `snapshot/` com
`type: "screen_snapshot"`, mesmo nó e mesmo formato da foto da câmera. Sem
sessão gráfica de aluno aberta: `ack {ok:false, error:"sem_sessao"}`.
```json
{ "v":1, "type":"capture_screen", "id":"a52", "payload":{} }
```

**`liberar_ias`** (agente Celita ≥ 0.11.0; app ≥ 0.18.0) — libera
(`liberar:true`) ou volta a bloquear as IAs **só na sessão aberta agora** no PC.
O agente guarda o id da sessão (boot + logind) e, enquanto ela for a ativa,
manda à extensão os filtros com `ias:false`; quando a pessoa sai da conta a
liberação morre sozinha. Sem ninguém numa conta controlada:
`ack {ok:false, error:"sem_sessao"}`. O relatório passa a trazer
`iasLiberadas:true` enquanto valer.
```json
{ "v":1, "type":"liberar_ias", "id":"a53", "payload":{ "liberar":true } }
```

**`atualizar`** (agente Celita ≥ 0.12.0; app ≥ 0.19.0) — o PC roda na hora a
mesma verificação do "Atualizar agora" da Central do Celita
(`systemctl start --no-block celita-update-manual.service`). O ack sai antes do
apt, que reinicia o agente no meio. Sem o atualizador:
`ack {ok:false, error:"atualizador_ausente"}`. O app decide quem está
desatualizado comparando `meta/os` com a maior versão do `celita-os-completo`
no índice público do canal (`…/celita-apt/dists/estavel/main/binary-amd64/Packages`);
PC com Celita sem `meta/os` é de antes da 1.24.0 e conta como desatualizado.
```json
{ "v":1, "type":"atualizar", "id":"a54", "payload":{} }
```

**`energia`** (agente Celita do pacote 1.30.0; app ≥ 0.25.0) — desligar,
reiniciar ou encerrar a sessão, **na hora e sem aviso ao aluno** (decisão do
dono, 2026-10-17). `acao` = `desligar` | `reiniciar` | `encerrar`. O ack sai
antes (o PC espera 3 s); depois o agente encerra as sessões de conta pelo
logind (o PAM devolve a pasta do aluno), e em `desligar`/`reiniciar` espera a
atualização em andamento terminar (trava `/run/lock/celita-update.lock`, até
30 min) antes do `systemctl poweroff`/`reboot`. Pedido com `ts` mais velho
que 2 min: `ack {ok:false, error:"expirado"}` — a fila guarda até 12 h, e um
"desligar" atrasado não pode cair no meio de outra aula. `encerrar` sem
ninguém logado: `sem_sessao`; ação desconhecida: `payload_invalido`. Só o
agente do Celita atende (Chromebook responde `tipo_desconhecido`).
```json
{ "v":1, "type":"energia", "id":"a55", "payload":{ "acao":"desligar" } }
```

**`diagnostico`** (agente Celita do pacote 1.31.1; app ≥ 0.31.0) — o PC grava
um diagnóstico de Wi-Fi e da tampa por `horas` (número de 0 a 12; `0` para),
contado no relógio do PC e valendo entre reinícios. Pedido com a gravação
ligada só muda o prazo. A cada minuto, um registro `minuto` com o Wi-Fi em uso
(`nmcli`: estado, conectividade, conexão, IP), até 15 redes à volta (SSID,
BSSID, canal, sinal, segurança), a tampa, a bateria e o diário desde o
registro anterior (o primeiro traz os 30 min de antes do pedido):
NetworkManager, wpa_supplicant, celita-rede-forte, celita-tampa, logind, a
suspensão, o kernel e o PID 1 só no que é tampa, sono, desligamento e Wi-Fi, e
do agente só o Wi-Fi da escola. A cada boot (e no início), um registro `boot`
com a versão, o firmware, a tampa, os últimos boots e o fim do anterior
(`limpo` ou `abrupto`, com as últimas linhas). No fim, `fim` (`motivo` =
`prazo` ou `app`). No pacote seguinte ao 1.31.1, o `minuto` traz também a
internet: `wifi.dns`; `sondas`, uma por alvo (`portal`, `google`, `youtube`,
`docs` e `firebase`, o banco do agente), por `curl -I` sem seguir
redirecionamento: `dns`, `tcp`, `tls`, `ttfb` e `total` em ms acumulados desde
o início, `http`, `ip` e `erro`; `ping` (`roteador` = gateway, `internet` =
1.1.1.1): `perda` em % e `min`/`media`/`max` em ms, ou `erro`; `enlace`, do
`iw station dump`, em texto: `bssid`, `sinal`, `sinal_medio`, `sinal_beacon`,
`tx`, `rx`, `tx_repetidos`, `tx_falhos`, `beacons_perdidos`, `vazao_esperada`
e `conectado` (os contadores somam desde a associação); `trafego`: `rx_kb` e
`tx_kb` do Wi-Fi desde o minuto anterior, em `s` segundos (`null` no primeiro);
`sistema`: `carga`, `cpu` em %, `livre_mb`, `swap_mb`, `pressao` (PSI avg60 de
`cpu`, `memory` e `io`), `temp` em °C e `processos` (os 5 nomes que mais
ocupam memória, em MB); `nav`, as páginas medidas pela extensão (§6): `host`,
`ms` até carregar, `resp` até a resposta, `erro` (`net::ERR_*`) e `t`, a
chegada no agente. A cada 15 min (e no primeiro), `velocidade`: `baixa` (5 MB)
e `sobe` (1 MB) no speed.cloudflare.com, 8 s no máximo cada, com `kbps`, `kb`,
`s` e `erro`; o `trafego` desse minuto conta o teste. Campo que o PC não
consegue ler sai vazio ou com `erro`. Cada registro é um texto JSON (< 65536) em
`/diag/{deviceId}/{sessão}`, sessão = início em ms; linha que fala de senha ou
chave nunca sai. Sem internet, até 240 registros esperam no PC e sobem em
ordem quando a rede volta. `horas` fora da faixa: `payload_invalido`. Só o
agente do Celita atende. O agente (Celita ≥ 1.33) publica em **`meta/diag`**
até quando grava (ms do relógio do PC; `0` quando para ou vence; sobe no
primeiro laço com rede depois de cada boot e, se as rules recusarem, tenta de
novo em 10 min): o app mostra "Gravando até as HH:MM", desabilita o botão e
oferece "Parar". Agente anterior não publica, e o app trata como "não grava".
```json
{ "v":1, "type":"diagnostico", "id":"a56", "payload":{ "horas":6 } }
```

**`enviar_midia`** / **`apagar_midia`** (agente Celita ≥ 0.14.0; app ≥ 0.22.0) —
fotos e vídeos da Câmera (§7.7). `enviar_midia` pede que o PC suba um item em
partes cifradas; o ack sai quando o envio entra na fila, e o progresso vem em
`/envios`. `apagar_midia` apaga do PC (até 1000 por comando). Item que não
está mais no PC: `ack {ok:false, error:"nao_encontrada"}`.
```json
{ "v":1, "type":"enviar_midia", "id":"a55", "payload":{ "mid":"AbCdEfGhIjKlMnOp" } }
{ "v":1, "type":"apagar_midia", "id":"a56", "payload":{ "mids":["AbCdEfGhIjKlMnOp"] } }
```

**`chat_message`** (app ≥ 0.20.0, ext ≥ 0.7.0, Celita ≥ 0.13.0) — mensagem do
professor para a janela de chat flutuante do aluno. `texto` 1..500, `de` ≤ 60,
`mid` = id aleatório. O PC anexa ao histórico da sessão e abre a janela (se a
tela estiver travada, guarda e abre ao destravar). Celita sem ninguém logado:
`ack {ok:false, error:"sem_sessao"}` — não fica para a próxima sessão. Cliente
antigo: `tipo_desconhecido`; o app então manda `show_message` com `popup:true`.
```json
{ "v":1, "type":"chat_message", "id":"pJ3x0Qm2aZr9Lw1K", "payload":{ "texto":"Abram a página 12.", "de":"Prof. Manoel", "mid":"Zr9Lw1KpJ3x0Qm2a" } }
```

**`unblock_result`** (mesmos mínimos) — resposta a um `unblock_request`.
Aprovado: o cliente espera ter aplicado `state/rules` com `rev ≥ rulesRev` (ou
`state/exam` com `rev ≥ examRev`), até 10 s, e navega toda aba bloqueada
daquele `site` para a URL que ela tentava abrir. Recusado: a página de
bloqueio mostra o motivo e o chat ganha o aviso.
```json
{ "v":1, "type":"unblock_result", "id":"…", "payload":{ "mid":"u…", "site":"pt.khanacademy.org", "approved":true, "rulesRev":1767369600000 } }
{ "v":1, "type":"unblock_result", "id":"…", "payload":{ "mid":"u…", "site":"youtube.com", "approved":false, "motivo":"Depois da prova." } }
```

**Ack**
```json
{ "type":"ack", "id":"a43", "ok":true }
{ "type":"ack", "id":"a46", "ok":false, "error":"so_chromeos" }
{ "type":"ack", "id":"a51", "ok":false, "error":"camera_NotAllowedError" }
```

### Comandos de estado (`state/`)

`set_rules`, `set_wallpaper`, `set_class_view` e `set_unit` **não** entram na
fila: o app **sobrescreve** `state/*` com o envelope novo. Isso substitui tanto o
antigo "enfileirar substituindo" quanto o reenvio a cada `/bind` — um PC que
conecta atrasado simplesmente **lê `state/*` ao conectar** (o RTDB persiste).
Sem ack para comandos de estado (aplicação é idempotente e guardada por
`rev`/`hash`).

**`set_rules`** — snapshot **completo** das regras (lista vazia limpa tudo).
`rules` = regras de **bloqueio** ("Bloquear (e me avisar)"); `alerts` = regras
de **aviso** ("Só me avisar"). O snapshot **pode variar por PC**: liberações
concedidas pelo professor (um site liberado só para um PC, com ou sem aula)
são simplesmente omitidas de `rules` daquele device — o cliente não sabe nem
precisa saber que existe uma exceção. `alerts` sai de **todas** as regras de
aviso, sem passar pelo filtro de liberações (liberação só afeta bloqueio). No
telão (PC do professor) as duas listas vão vazias. `rev` = epoch-ms
**monotônico por distribuição** (muda também quando uma liberação entra/sai,
não só na edição das regras). Limitação conhecida: as liberações ficam só no
celular de quem liberou; se outro professor editar as regras de sites, o
snapshot dele vai sem aquela liberação e o PC volta a bloquear (erro para o
lado seguro). Caps (nos dois lados, `rules` e `alerts`):
≤ 1000 regras, `pattern` ≤ 200 chars, mesma normalização:

```json
{ "v":1, "type":"set_rules", "id":"a45",
  "payload":{ "rev":1767369600000,
    "rules":[ { "pattern":"youtube.com" }, { "pattern":"reddit.com/r/games" } ],
    "alerts":[ { "pattern":"jogos.example.com" } ] } }
```

- **`alerts`** (app e GTK do Celita desta entrega): enviado **sempre** (lista,
  possivelmente vazia). O agente do Celita guarda `{rev, rules, alerts}` e usa
  `alerts` só no arquivo da unidade (foto e selo "Aviso", §7); chave `alerts`
  **ausente** (celular com app antigo) = mantém a lista anterior. O agente
  **nunca** repassa `alerts` à extensão; a extensão ignora a chave (chaves
  desconhecidas são ignoradas). A notificação ao professor continua avaliada
  no celular, para bloqueio e aviso.
- **`filtros`** (app ≥ 0.18.0; agente Celita ≥ 0.11.0; extensão ≥ 0.6.0) —
  filtros prontos da escola, enviados **sempre** (no telão, tudo `false`):
  `{shorts, reels, tiktok, ias: bool, canais: ["@handle" | "UC…"]}` (≤ 200
  canais). Vivem no mesmo arquivo das regras (`domain_rules.json`, sincronizado
  pela escola como `school/stores/rules`). Chave **ausente** = o agente mantém os
  anteriores; sem nada recebido ainda vale o padrão **tudo ligado** (pedido do
  usuário). O agente repassa à extensão `{rev, rules, filtros}` já com a
  liberação de IA da sessão aplicada. Na extensão (`src/lib/filtros.js`):
  - **URL** (service worker, `motivoFiltro`): `tiktok.com`; `youtube.com/shorts…`;
    `instagram.com/reels`, `/reel/…` e a aba Reels do perfil; a lista de IAs
    (`DOMINIOS_IA`: Gemini, AI Studio, NotebookLM, ChatGPT, Claude, Copilot,
    Perplexity, DeepSeek, Meta AI, Grok, Character.ai, Poe, Mistral, Pi, You,
    Phind, Blackbox, Qwen, Kimi, Duck.ai, labs.google) mais o Modo IA do Google
    (`/search?udm=50`), `bing.com/chat|copilotsearch` e `huggingface.co/chat`;
    `youtube.com/@canal` e `/channel/UC…` dos canais bloqueados.
  - **Página** (content scripts em `src/filtros/`, document_start, reagem a
    `chrome.storage.onChanged`): YouTube esconde prateleiras, cartões, abas,
    chip e atalhos de Shorts e os cartões dos canais bloqueados; no `/watch` o
    dono do vídeo é mandado ao service worker (`{t:'cda-canal', handle, id}`),
    que bloqueia a aba se o canal estiver na lista. Instagram esconde o botão e
    os links de Reels e os posts que são reel. Google esconde o botão do Modo IA
    e o bloco do resumo de IA, achado pelo título ("Visão geral criada por IA"
    / "AI Overview") — sem forçar `udm=14` (decisão do usuário).
  - A página de bloqueio recebe `?m=<motivo>` e mostra o texto do filtro.

O cliente persiste as regras (`chrome.storage`) — o bloqueio continua valendo
**offline**. A navegação bloqueada é registrada no navlog **antes** do
redirecionamento e cai na página "Site bloqueado pelo professor".

**Matching normativo** (`regraCasa(pattern, url)` — idêntico em `rules.js` e
`domain_rules.dart`, **inalterado do v3**):

1. URL não-`http(s)` ⇒ nunca casa.
2. `host` = hostname minúsculo.
3. Padrão é **normalizado ao salvar**: trim, minúsculas, sem `http(s)://`, sem
   porta, sem `/` final. `www.` NÃO é removido.
4. Padrão **sem** `/` (domínio): casa se `host == pattern` OU `host` termina em
   `'.' + pattern`. Ex.: `youtube.com` casa `m.youtube.com`, NÃO `notyoutube.com`.
5. Padrão **com** `/` (prefixo): divide no 1º `/`; casa se o host casa (regra 4)
   E o `pathname` minúsculo começa com o restante.

| padrão | URL | casa? |
|---|---|---|
| `youtube.com` | `https://www.youtube.com/watch?v=1` | ✔ |
| `youtube.com` | `https://m.youtube.com/` | ✔ |
| `youtube.com` | `https://notyoutube.com/` | ✖ |
| `youtube.com` | `chrome://extensions` | ✖ |
| `reddit.com/r/games` | `https://www.reddit.com/r/games/top` | ✔ |
| `reddit.com/r/games` | `https://reddit.com/r/other` | ✖ |
| `reddit.com/r/games` | `https://reddit.com/R/GAMES` | ✔ |

**`set_wallpaper`** — o envelope viaja só com o `hash`; o app grava o blob (1x,
compartilhado pela turma) em `/wallpapers/{teacherUid} = {hash, jpeg: base64, ts}`.
O PC busca esse nó via REST (as rules limitam a leitura a devices vinculados),
confere o `hash` e aplica: no ChromeOS, `chrome.wallpaper.setWallpaper`
(`CENTER_CROPPED`); no Celita OS, o agente grava o JPEG em
`/var/lib/controle-de-aula/wallpaper.jpg` e aponta o `last-image` do xfdesktop
para ele, na sessão do aluno. O app persiste o hash vigente e o reenvia a cada
PC que (re)pareia. Caps: 10 MB decodificado (`imagem_grande`); o app limita o
upload a ~4 MB de imagem:

```json
{ "v":1, "type":"set_wallpaper", "id":"a46", "payload":{ "hash":"9f2ab41c" } }
```

> **Risco aceito (igual ao v3):** o jpeg fica **em claro** no banco, legível
> por qualquer device vinculado àquele professor. É só um papel de parede.

**`set_class_view`** (v0.4.3+) — snapshot da turma para o **PC do professor**
(telão). Os `tab_report` são E2E por par professor↔device, então um PC nunca
lê o que os outros reportam; o **app agrega** (só ele decifra tudo) e
**re-cifra** este snapshot com a chave de sessão do telão, gravando em
`state/classview` **apenas do device marcado como PC do professor**. A
extensão que tem um snapshot válido persistido se considera o telão (papel
implícito — não existe flag separada) e oferece a página "Ver a turma".

- Conteúdo espelha a aba Aula do app: **fora de aula** = todos os PCs
  pareados (sem `aluno`); **aula ativa** = só os PCs vinculados a aluno.
  O telão nunca aparece na própria lista.
- Por PC: `nome`, `aluno?`, `online`, `aba? {titulo, dominio}` (**só o
  domínio da aba ativa — a URL completa não viaja**), `alerta?` (domínio).
  Sem `deviceId` — o telão não precisa de identificadores.
- O app reenvia com `rev` novo quando algo muda (debounce ~1,5 s) **e** a
  cada **60 s** (heartbeat — alimenta o "atualizado há Xs" da página e
  propaga transições online→offline). `rev` = epoch-ms monotônico.
- **Desmarcar o telão / desvincular / re-parear com outro papel** → o app
  **deleta** `state/classview`. Delete, nó ausente no reconnect ou envelope
  ilegível (app reinstalado = chave nova) ⇒ a extensão **limpa** o snapshot
  e deixa de se considerar telão.
- Caps (nos dois lados): ≤ **60** PCs, `nome` ≤ 40, `aluno` ≤ 60,
  `turma` ≤ 60, `titulo` ≤ 120, `dominio`/`alerta` ≤ 100 chars.
- Cliente < 0.4.3 ignora o nó (rota desconhecida em `state/`) — inofensivo.
  O app trata `permission-denied` (rules antigas) como best-effort.

```json
{ "v":1, "type":"set_class_view", "id":"a49",
  "payload":{ "rev":1767369600000,
    "aula":{ "ativa":true, "turma":"8º B" },
    "pcs":[ { "nome":"PC 07", "aluno":"William", "online":true,
              "aba":{ "titulo":"Khan Academy", "dominio":"pt.khanacademy.org" },
              "alerta":"youtube.com" } ] } }
```

> **Risco aceito (por design):** o snapshot (nomes de alunos + título/domínio
> da aba ativa) chega **cifrado** só ao telão, mas a página existe para ser
> **exibida publicamente** (projetor). Quem controla a exposição é o
> professor, abrindo ou não a página.

**`set_unit`** (v0.4.6+) — número da unidade **editado pelo professor** depois
do pareamento (o `bind` é inatualizável: as rules exigem o `pairing/token`
atual, já rotacionado). Vai por estado — não por fila — para sobreviver a PC
offline por dias. A extensão aplica: `binding.numero`, label do PC vira
`Unidade {numero}` (atualiza `meta/label` — o app ouve e sincroniza o nome).
`numero` inteiro 1..9999. O app garante unicidade por professor (número
ocupado = os dois PCs **trocam**). Re-pareamento reescreve `state/unit` com a
chave de sessão nova. Cliente < 0.4.6 ignora a rota — inofensivo.

```json
{ "v":1, "type":"set_unit", "id":"a50", "payload":{ "rev":1767369700000, "numero":2 } }
```

**`set_lock`** — "Olhos em mim" (app ≥ 0.20.0, ext ≥ 0.7.0, Celita ≥ 0.13.0).
`{rev, on, texto ≤200, mute, ate}` em `state/lock`. O app renova `ate = agora
+ 20 min` a cada 5 min enquanto `on`; o PC destrava sozinho em `agora +
clamp(ate − env.ts, 0, 2 h)` e guarda cópia local (volta travado depois de
reboot sem rede). Destravar = `on:false` (nunca apagar o nó). Celita: overlay
GTK em tela cheia em cada monitor, serviço transitório do systemd como o
aluno (respawn em 1 s, fora do cgroup do agente), grab de teclado/ponteiro,
`srvrkeys:none` enquanto travado, mute com `pactl` restaurado depois; conta de
aluno não entra no tty. ChromeOS: janela em tela cheia que se re-foca, abas
novas fechadas, abas mutadas; **não** trava atalhos do sistema nem apps fora
do Chrome. Cliente antigo ignora o nó; o app conta o PC como "versão antiga".
```json
{ "v":1, "type":"set_lock", "id":"…", "payload":{ "rev":1767369600000, "on":true, "texto":"Olhos no professor", "mute":true, "ate":1767370800000 } }
```

**`set_exam`** — modo prova (mesmos mínimos). `{rev, on, allow:[{pattern}]
≤1000, inicio?, ate}` em `state/exam`, **separado de `state/rules`** (quem
redistribui regras não desliga a prova). `allow` = lista da escola + liberações
deste PC; `inicio` = página inicial da escola. Com `on`, a URL de topo: (1)
página da extensão, nova aba, `about:blank` → libera; (2) esquema não http(s)
→ bloqueia; (3) host de `inicio` + prefixo do caminho → libera; (4) casa
`allow` (`regraCasa`) → só os filtros valem; (5) senão bloqueia com
`?m=prova`. `ate = agora + 2 h`, renovado a cada 5 min; teto 4 h. Iframes e
apps Android não são cobertos. Celita: o agente repassa `prova` à extensão no
`rules` da ponte e só confirma com a ponte ≥ 0.7.0 (senão fecha o navegador
uma vez para reabrir com a extensão nova).
```json
{ "v":1, "type":"set_exam", "id":"…", "payload":{ "rev":1767369600000, "on":true, "allow":[{"pattern":"khanacademy.org"}], "inicio":"https://escola.edu.br/portal", "ate":1767376800000 } }
```

**`set_monitor`** — grade ao vivo (mesmos mínimos). `{rev, ate}` em
`state/monitor`, renovado a cada 10 s com `ate = agora + 30 s` enquanto a
grade está aberta; apagado ao fechar. O PC aceita só `env.ts` a ±120 s do seu
relógio, captura a cada 10 s até `agora + clamp(ate − env.ts, 0, 45 s)` e
grava `/thumbs/{id}`; ao vencer, apaga a miniatura. Celita: a tela inteira
(`scrot -t 480x0`). ChromeOS: a aba ativa da janela em foco
(`captureVisibleTab`), só com a permissão opcional `<all_urls>` concedida no
popup; sem ela, marcador `sem_permissao`.
```json
{ "v":1, "type":"set_monitor", "id":"…", "payload":{ "rev":1767369600000, "ate":1767369630000 } }
```

### `tab_report` (PC → professor)

Monitoramento **somente de URLs/títulos** (as imagens vão por outros caminhos:
`snapshot/` sob demanda e o arquivo da unidade, §7). O envelope é
E2E: o Google só vê ciphertext. O PC **sobrescreve** `report = {env, ts}` quando
o estado muda (fingerprint das abas) **ou** a cada **60s** (heartbeat de report;
a presença já cobre o "estou vivo" a cada 25s). Payload interno idêntico ao v3:

```json
{
  "sid": 1767369500000, "seq": 12, "ts": 1767369588456,
  "type": "tab_report", "v": 1,
  "tabs":   [ { "url":"https://...", "title":"...", "active":true } ],
  "events": [ { "url":"https://...", "title":"...", "ts":1767369540123 } ]
}
```

- **`bloqueio`** (extensão ≥ 0.6.0, opcional em cada evento, ≤ 20): motivo com
  que a extensão bloqueou a tentativa — `regra`, `shorts`, `reels`, `tiktok`,
  `ia`, `canal`. O agente trata qualquer evento marcado como tentativa
  bloqueada (foto e selo no arquivo, §7); o app notifica "Tentativa de site
  bloqueado" pelos motivos de filtro, que ele não reavalia.
- **`iasLiberadas`** (agente Celita ≥ 0.11.0): `true` enquanto `liberar_ias`
  valer na sessão aberta.
- **`aplicado`** (ext ≥ 0.7.0, Celita ≥ 0.13.0): confirmação positiva —
  `{trava:{rev, on, erro?}, prova:{rev, on, erro?}, acks:[{id, ok, error?}] ≤20}`.
  `erro` ∈ `sem_sessao` (Celita sem ninguém logado: armado),
  `navegador_antigo` (Celita com ponte < 0.7.0). O PC manda relatório logo
  depois de aplicar estado ou responder comando. O professor só afirma
  "travado ✓", "em prova ✓" ou "recebeu ✓" por ack ou por `aplicado`.

- Só URLs `http`/`https`. Exatamente **uma** aba com `active: true`.
- **Celita OS (agente ≥ 0.5.0):** dois campos a mais, exibidos pelo app
  ≥ 0.16.0 na tela do PC (ausentes no relatório da extensão, que segue só com
  abas): `apps` = janelas abertas fora do navegador
  (`[{name, title}]`, ≤ 30, `name` ≤ 40, `title` ≤ 120) e `user` = conta
  logada (≤ 32). Navegador fechado ⇒ `tabs`/`events` vazios, `apps` continua.
  `apps` segue o **critério da barra de tarefas**, lido direto do X
  (`python3-xlib`, sem XFCE e sem lista de nomes): janelas de
  `_NET_CLIENT_LIST` do tipo NORMAL (ou sem tipo e sem `WM_TRANSIENT_FOR`) e
  sem `_NET_WM_STATE_SKIP_TASKBAR`. O navegador (WM_CLASS `voges`/`chromium`)
  só some da lista quando há relatório fresco da extensão; sem ele, aparece
  como "Google Chrome". `name` = `Name=` do `.desktop` cujo `StartupWMClass`
  (ou nome do arquivo) casa com o WM_CLASS; reserva `/proc/<pid>/comm`.
- **Caps** (extensão aplica, app revalida): `tabs` ≤ 30, `events` ≤ 20 (log
  rolante completo), `url` ≤ 300 chars, `title` ≤ 120 chars.
- O app deduplica `events` por `(ts, url)` — robusto a relatórios perdidos.
- Ao desvincular, o PC **deleta** `report`/`ack`/`presence` (limpeza).

### `health_report` (PC → professor)

Saúde da frota (agente Celita ≥ 0.23.0, app ≥ 0.32.0): o que o PC sabe de si
e que pede manutenção. O agente **sobrescreve** `health = {env, ts}` quando o
conteúdo muda (confere a cada 15 min), quando a sessão cifrada muda ou a cada
**24 h**. O envelope repousa no banco: o app lê a saúde de um PC desligado, e
a idade vem do `ts` (servidor) do nó. Todo campo é opcional — o PC manda o que
conseguiu ler.

```json
{
  "sid": 1767369500000, "seq": 3, "ts": 1767369588456,
  "type": "health_report", "v": 1,
  "firmware": "MrChromebox-2609.3", "model": "Kefka",
  "update": { "state": "atualizado", "reboot": true },
  "lastShutdown": "abrupt",
  "battery": { "health": 80, "cycles": 412 },
  "disk": { "root": { "freeGb": 3.2, "totalGb": 28.4 }, "home": { "freeGb": 1.1, "totalGb": 20.0 } },
  "storageWear": "aviso",
  "wifi": [ { "ssid": "Academico", "reason": "wrong_key" } ]
}
```

- `firmware` (≤ 60) e `model` (≤ 40): `bios_version` e `product_name` do DMI.
  O app compara o firmware só entre PCs do **mesmo** `model`.
- `update.state`: `ESTADO` do atualizador (`erro`, `verificando`, `baixando`,
  `baixado`, `atualizado`, `instalando`); `update.reboot`: `true` quando a
  atualização instalada espera o reinício.
- `lastShutdown`: `clean` ou `abrupt` — como terminou o boot anterior.
- `battery.health`: capacidade cheia sobre a de fábrica, 0–100;
  `battery.cycles`: ciclos de carga.
- `disk.root` e `disk.home` (este só quando é outro disco): GB livres e totais.
- `storageWear`: fim de vida do eMMC — `normal`, `aviso` ou `urgente`.
- `wifi` (≤ 5): redes salvas que o PC não conseguiu autenticar nas últimas
  24 h; `ssid` ≤ 32, `reason` = `wrong_key` (único motivo por ora).
- **Privacidade**: nunca URL, título, conta ou conteúdo do aluno — só o estado
  da máquina. Os SSIDs são os das redes salvas, que a escola já conhece (§9).
- O app revalida tipos e tetos e ignora campo desconhecido.
- Rules antigas (sem `health`) recusam a gravação: o agente desiste por 1 h e
  tenta de novo, sem derrubar o stream de comandos.
- Ao desvincular, o PC **deleta** `health` junto com `report`.

### `up` (PC → professor)

Fila do aluno em `up/{pushId}` (POST; id do servidor). Texto em claro:
`{sid, seq, ts, v:1, type, mid, payload}`, selado com a session key.

| type | payload |
|---|---|
| `chat` | `{texto 1..500, para?, nome?, ano?}` (§3.2) |
| `unblock_request` | `{site, url ≤500, motivo ≤200, bloqueio:"regra"\|"prova"}` |
| `raise_hand` | `{}` |

- `site` = host minúsculo `^[a-z0-9.-]{1,100}$`, ≥ 2 rótulos, nunca sufixo
  público (`com`, `com.br`, `gov.br`…); quem recebe descarta o inválido.
- Rate-limit no PC (persistido): chat 1/2 s e 30/h por login; pedido 1 por
  site/60 s e ≤ 5 pendentes; mão 1/10 s. O professor mostra ≤ 20 pendentes por
  PC e silencia 10 min o PC que passar de 20 itens em 10 min.
- Destinatário: sem escola, o professor vinculado; na escola, quem tem a
  reserva viva do PC em `/school/aulas` (com notificação); PC sem reserva
  viva (livre ou com a reserva vencida) aparece a todo MEMBRO e notifica só o
  fundador, o dono do vínculo (`bind/teacherUid` = `schoolUid`; push: com a
  função nova, em qualquer versão do app; ao vivo: app ≥ 0.30.0 — antes,
  ninguém); PC reservado por outro é ignorado (nem lido, nem apagado), também
  pelo fundador.
- Apaga: pedido/mão — quem agir; chat — ninguém (o PC poda > 2 h e > 20);
  qualquer professor apaga > 12 h.
- Push (app ≥ 0.23): a Cloud Function `avisarRecado` (`firebase/functions` do
  app) dispara a cada filho novo de `up/` e manda ao FCM, em alta prioridade e
  com validade de 2 h, `{t:"up", d: deviceId, k: pushId, e: envelope, p:
  meta/pub, l: meta/label}` para os tokens de `/fcm/{uid}` do mesmo
  destinatário acima — quem recebe notificação ao vivo; com o app < 0.30.0, o
  fundador recebe o push do PC livre, mas o app aberto não toca. O envelope vai
  como chegou (≤ 3200 chars; maior não vai) e só o celular o decifra; com o app
  fechado ele mostra a mesma notificação do caminho ao vivo. Cada execução
  registra no log só o motivo e a contagem de celulares (sem uid, token nem
  texto). Vetor: `test/fixtures/push-v1.json` do app.
- Toque (app ≥ 0.30.0): um card por PC e tipo de recado, que mostra o mais
  novo. Toca no máximo uma vez a cada 2 min por PC e tipo, contados do último
  toque, também entre o push e o caminho ao vivo; o mesmo recado pelos dois
  caminhos toca uma vez só; card tirado da barra toca de novo no recado
  seguinte.

### `thumb_snapshot` (PC → professor)

`/thumbs/{deviceId} = {env, ts}`; `env` = `{v:1, type:"thumb_snapshot",
jpegB64|null, w, h, motivo?}`, JPEG ≤ 480 px de largura, q 60, alvo < 40 KB.
`motivo` ∈ `sem_sessao`, `sem_permissao`, `aba_protegida`, `falhou` (com
`jpegB64:null`). Nunca arquivada.

### `camera_snapshot` / `screen_snapshot` (PC → professor)

Resposta ao `capture_camera` (ou `capture_screen`): 1 imagem, cifrada,
gravada em `snapshot: {env, ts}` (sobrescreve). O app decifra e mostra a
imagem; o `type` diz se é a webcam ou a tela.

```json
{ "type":"camera_snapshot", "v":1, "id":"a51", "jpegB64":"<jpeg base64>" }
{ "type":"screen_snapshot", "v":1, "id":"a52", "jpegB64":"<jpeg base64>" }
```

- Privacidade: imagem de **menor** — só liga com a policy do admin e o LED
  aceso; base legal/consentimento é responsabilidade da escola (LGPD).

### 3.1 Canal da monitora (`mon/`, Celita OS ≥ 1.40.0, app 0.33.0)

A monitora ajuda na sala e cuida do carrinho; vê o histórico de navegação
(Celita OS ≥ 1.41.0), mas **não** vê câmera nem fotos de entrada e não mexe em
bloqueios, escola ou atualização. Por isso ela
nunca recebe a chave da escola: o fundador gera uma **chave da monitora** (par
X25519 em `/school/monitorKey/keys`, JSON `{priv, pub}` em base64url, lida só
por fundador, professores liberados e monitoras), e o app do professor grava a
`pub` em `devices/{id}/mon/pub` de cada PC da escola.

- Chave do canal = `derive_session_key(chave do PC, mon/pub)`, a mesma
  derivação do §3 com a pub da monitora no lugar da do professor. Envelope,
  cabeçalho `sid/seq/ts` e janela de 12 h iguais aos do `cmd/`; o PC guarda um
  anti-replay separado (`monCmd`).
- `mon/pub` ausente ou inválida: o PC desliga o canal e consome o que chegar.
- O PC aceita pela `mon/cmd` **só** `capture_screen`, `show_message` (só
  `title`/`body`), `close_all_tabs` (payload vazio: sem `fimDeAula`) e
  `energia` (só `acao`; mesma validade de 2 min). Qualquer outro tipo recebe
  `ack {ok:false, error:"nao_permitido"}` e não executa. A recusa é do PC: o
  app esconder os botões é só conveniência.
- `screen_snapshot` da monitora vai em `mon/snapshot`, nunca em `snapshot`.
- `carga_report` em `mon/carga` (o PC confere a cada 2 min e regrava ao mudar
  ou a cada 10 min): `{v:1, type:"carga_report", level?: 0..100, plugged?:
  bool, session: bool, aluno?: {nome, ano}}`. `aluno` (Celita ≥ 1.42.0) é o
  da chamada (`state/aluno`, §3.2); ao mudar, o PC regrava no próximo tique
  da presença (≤ 25 s). A galeria de telas da monitora mostra o nome no
  lugar da unidade.
- Liberar uma monitora (app ≥ 0.36.0) já grava a `mon/pub` nos PCs da escola:
  antes, ela só chegava quando algum professor reabria o app.
- Histórico: a cada lote de `archive/{id}/nav/{dia}` (§7.4) o PC grava o mesmo
  OBJ, sem o campo `foto` dos eventos, selado com a chave do canal em
  `archive/{id}/navmon/{dia}`. Sem `mon/pub` válida não grava; falha aqui não
  segura o lote da escola. Só vale dali para a frente (o PC não recifra o que
  já subiu). Retenção igual à do `nav` (§7.6).
- Tirar o e-mail de `/school/monitores` corta a monitora na hora pelas rules;
  trocar a chave (fundador regrava `monitorKey`, professores regravam `mon/pub`)
  invalida a cópia que ela guardou.

### 3.2 Chat do aluno com escolha de quem recebe (Celita OS ≥ 1.41.0, app 0.35.0)

O aluno só escreve depois de dizer quem é (nome e ano, 1º a 9º) e escolhe
para quem vai a mensagem, entre os professores e as monitoras que já abriram o
app.

- **Equipe** em `/school/equipe/{uid}` = `{nome 1..60, papel:
  "professor"|"monitora", ek, visto}`: cada um grava só a própria entrada, ao
  abrir o app e a cada 5 min com ele aberto (`visto` = serverTimestamp). `ek`
  é a chave do e-mail (a mesma de `/school/members`) e precisa ser a do token;
  `papel` precisa casar com a liberação (MEMBRO ou fundador = professor;
  monitora em `/school/monitores`). O fundador apaga qualquer entrada: tirar
  alguém de `members` ou `monitores` apaga as entradas com aquele `ek`.
- O PC lê a equipe (rules: PC listado em `/school/devices` cujo
  `/device_uids/{auth.uid}` aponta para ele e cuja `meta/uid` é o `auth.uid`)
  a cada 60 s com a janela aberta. A janela recebe só `{id, nome, papel,
  online}` (online = `visto` há menos de 10 min), com quem está online
  primeiro; nunca o e-mail. Monitoras só entram na lista com `mon/pub` válida.
- **Quem escreve:** `set_aluno` em `state/aluno` (`{rev, nome ≤60, ano
  1..9}`), gravado pelo app ao ligar o aluno a um PC na chamada (o ano é o da
  turma), apagado (nome vazio) ao tirar o aluno do PC e no fim da aula. Com ele,
  a janela não pergunta e o aluno não troca. Sem ele, a janela pede nome (≥ 2
  caracteres) e ano, guardados no agente só para aquela sessão.
- **Mensagem:** `chat` no `up/` com `{texto, para: uid da equipe, nome,
  ano}`. Todo professor continua vendo a conversa; só quem está em `para`
  recebe notificação (ao vivo e push). Quem não recebe a do push decide pelo
  uid que o celular guardou ao registrar o push.
- **Para monitora:** o PC grava também o mesmo envelope, selado com a chave do
  canal da monitora (§3.1), em `mon/up` (≤ 20 itens e 2 h, poda do PC). Todas
  as monitoras veem; só a escolhida conta como não lida. Ela responde com
  `chat_message` pela `mon/cmd` (só `texto` e `de`).
- **Foto:** cada mensagem enviada tira uma foto da câmera, guardada no arquivo
  (§7.3) com `motivo: "chat"` e o `mid` da mensagem no cabeçalho, para
  auditoria de quem escreveu. Nenhum app a mostra no chat, e ela não entra na
  galeria de entradas. Sem câmera ou PC fora da escola, a mensagem vai sem
  foto.

### 3.3 Aluno que entrou no portal (só Celita OS)

Quando o aluno entra na conta dele no portal (`omanoloneto.pro/class`) num PC
da escola, o PC passa a dizer ao professor quem é, sem depender de o app estar
aberto: quem grava é o PC, no `report` e no arquivo da unidade.

- **De onde vem:** a página do portal (content script que só a cópia do Celita
  tem; o manifest da extensão não muda) lê `conta.php?acao=vinculo` com o
  cookie da própria conta a cada 30 s com a aba à vista e entrega pela ponte
  `{t:"portal", aluno: {conta, nome, turma} | null}`. `null` = saiu do portal
  ou conta sem vínculo (ou sem nome real). Erro de rede não manda nada.
- **O agente** só aceita da ponte da sessão ativa, limpa (`conta`
  `^[A-Z0-9]{2,25}$`, `nome` 2..60, `turma` 1..60, uma linha cada) e guarda em
  memória, preso à sessão gráfica: outra sessão, reinício ou `null` esquecem.
  `ano` (1..9) é o primeiro algarismo isolado do nome da turma ("3° ano B" →
  3); sem ele o campo não vai.
- **`tab_report`** ganha `aluno: {conta, nome, turma, ano?}` enquanto houver
  aluno; ausente = ninguém. Mudou, o PC regrava o `report` na hora.
- **Arquivo (§7.4):** o lote `archived_nav` ganha o mesmo `aluno` no nível do
  OBJ; um lote nunca mistura alunos. Ao entrar no portal o PC enfileira um
  lote só com o `aluno` e `events: []`, que sobe no envio seguinte (≤ 60 s).
  **A entrada na conta inteira é do aluno** (`login` + `user`): o app dá a
  todos os lotes daquela entrada o aluno do lote que disse quem é, mesmo que
  ele tenha entrado no portal no último minuto. A cópia da monitora
  (`navmon`) leva junto.
- **Outra entrada na conta do PC começa sem aluno** (tampa fechada, sair da
  conta, reinício): o aluno só volta quando a página do portal disser de novo
  quem é. Com a pasta do aluno restaurada ao sair, o cookie do portal some e
  isso exige entrar de novo no portal.
- **Chat e `carga_report` (§3.1, §3.2):** sem `state/aluno`, valem `nome` e
  `ano` do portal (a janela não pergunta). A chamada continua valendo mais.
  Turma sem ano não identifica o chat.
- **App (≥ 0.37.0):** mostra o aluno na linha do PC ligado; põe o aluno na
  turma de mesmo nome (cria a turma, com o ano, se faltar; "3° ano" e
  "3º ano" são a mesma) quando a lista da escola já chegou; com a aula
  daquela turma aberta, liga o aluno ao PC na chamada uma vez por aula; a
  ficha do aluno lista as entradas arquivadas com o nome dele nos 15 dias.
- **Confiança:** o vínculo passa pelo navegador do aluno, como o nome digitado
  no chat. Serve para identificar, não para autorizar nada.

## 4. Security Rules (resumo normativo)

Arquivo canônico: `firebase/database.rules.json` (espelhado nos dois repos).

- `meta` — gravável pelo device; `meta/uid` é **first-write-wins** (fixa o uid).
  A primeira gravação é recusada para id que já está em `/school/devices`: o
  pareamento cria a `meta` antes do roster, e entrada velha no roster não vira
  PC da escola de outra conta. No console, apagar `/devices/{id}` junto com a
  entrada dele em `/school/devices`.
- `pairing` — gravável só pelo device; **ninguém lê** (as rules leem por dentro).
- `bind` — criação/atualização só com `token == pairing/token` atual **e** (vazio
  OU mesmo `teacherUid`) → TOFU no servidor. Delete: device, professor vinculado
  ou MEMBRO da escola.
- `state`, `cmd` — graváveis por `bind/teacherUid` ou MEMBRO; em `cmd` o device pode
  apenas **deletar** (consumir).
- `report`, `ack`, `presence` — graváveis só pelo device (`meta/uid`); em `ack`
  o professor pode apenas deletar.
- `health` — gravável só pelo device; `{env < 8192, ts}` e nada mais.
- `snapshot` — gravável só pelo device; o professor vinculado ou MEMBRO pode
  apenas apagar (o "Excluir" da captura no app; o PC não guarda cópia).
- `up` — o device cria filhos (string < 4096; o nó precisa ter filhos); o
  professor vinculado ou MEMBRO pode apenas apagar filhos.
- `state` aceita também `lock`, `exam`, `monitor`.
- `/school/equipe/{uid}` (§3.2) — `.read` = MEMBRO, monitora ou PC da escola
  (`device_uids` + roster + `meta/uid`); cada um grava a própria entrada (`uid
  === auth.uid`, `ek` do token, papel que tem, `visto <= now + 2 min`, nada
  além dos 4 campos); o fundador só apaga.
- `state/aluno` — mesma regra do resto do `state` (professor vinculado ou
  MEMBRO); a monitora não grava.
- `mon/up/{pushId}` — o PC grava (string < 4096); a monitora lê (pelo `mon`) e
  só apaga.
- `/school/monitores/{email}` — só o fundador grava; professores liberados
  leem a lista; cada monitora lê a própria entrada. `/school/monitorKey` — só
  o fundador grava; leem fundador, professores liberados e monitoras.
- Monitora (e-mail verificado em `/school/monitores`), só para PC listado em
  `/school/devices`: lê `meta`, `presence`, `bind/numero`, `mon` e
  `archive/{id}/navmon`; enfileira em `mon/cmd`; apaga `mon/ack/*` e
  `mon/snapshot`. Nada além disso: nem `report`, `snapshot`, `state`, `cmd`,
  `midia`, `nuvem`, `archive/{id}/nav` ou `fotos`, `thumbs`,
  `history` ou a chave da escola. `mon/pub` é gravada por professor liberado;
  `mon/ack`, `mon/snapshot` e `mon/carga`, só pelo PC.
- `/fcm/{uid}` — só o dono lê e grava; cada `{chave}` (`^[A-Za-z0-9_-]{22}$`)
  é `{t: string 1..4095, ts: number}`, nada mais.
- `/thumbs/{id}` — `.read` = device, professor vinculado ou MEMBRO; o device
  grava `{env < 262144, ts}` e nada mais; professor/MEMBRO só apaga.
- `/diag/{id}` — só o device grava (`meta/uid`), e ninguém lê pelo cliente;
  `{sessão}` = `^[0-9]{13}$`, cada registro texto < 65536.
- `/home/menu` — leitura pública; escrita MEMBRO; `rev` obrigatório; `ids/$i`
  com `$i` 0..23 e valor `^[A-Za-z0-9._-]+[.]desktop$` (≤ 64).
- `school/stores/{k}` aceita também `prova`.
- Leitura de `/devices/{id}` — o device, o professor vinculado e MEMBRO da escola.
- `/wallpapers/{tUid}` — escrita só do dono; leitura do dono ou de device cujo
  `bind/teacherUid == tUid` (resolvido via `/device_uids/{auth.uid}`).

**Wi-Fi da escola `/school/wifi` — expressão PC DA ESCOLA** (a conta anônima
aponta, em `/device_uids`, para um PC do roster da escola e é a dona do
`meta/uid` dele; sem a segunda condição qualquer conta anônima se diria
qualquer PC):

```
(auth != null && root.child('device_uids').child(auth.uid).isString() && root.child('school/devices').child(root.child('device_uids').child(auth.uid).val()).val() === true && root.child('devices').child(root.child('device_uids').child(auth.uid).val()).child('meta/uid').val() === auth.uid)
```

- `.read` (o nó inteiro, inclusive shallow) = PC DA ESCOLA. MEMBRO (expressão
  abaixo, inclusive o fundador) lê só `meta`, `pubs`, `entregas` e o próprio
  `guardioes/{uid}`: nunca `redes`, `chaves`, o nó inteiro nem o de outro
  guardião. Qualquer outra conta não lê.
- `meta` — só criação (`!data.exists()`), por PC DA ESCOLA, com
  `de` = o próprio deviceId; `{de, ts, kcv?}` e nada mais; não se apaga.
- `meta/kcv` — casa `^[A-Za-z0-9_-]{43}$`; nasce junto com a `meta` ou, na
  `meta` antiga sem ele, é gravado uma vez só pelo PC de `meta.de`; depois não
  se troca nem se apaga.
- `pubs/{deviceId}` — só o próprio PC, e só com o valor igual ao
  `devices/{deviceId}/meta/pub`.
- `chaves/{deviceId}` — PC DA ESCOLA grava para um PC do roster da escola,
  com `de` = o próprio deviceId; `{de, env < 1024}` e nada mais.
- `guardioes/{uid}` — só o próprio MEMBRO (`auth.uid === uid`) grava, e só
  `{pub, ts}`: `pub` casa `^[A-Za-z0-9_-]{43}$`, `ts <= now`. O resultado da
  gravação nunca tem `chave`: o set do nó inteiro apaga a selada antiga, e o
  dono pode apagar só ela.
- `guardioes/{uid}/chave` — só PC DA ESCOLA, com `de` = o próprio deviceId;
  `{de, env < 1024}` e nada mais; só para guardião já cadastrado (`pub` e
  `ts`).
- `entregas/{deviceId}/{uid}` — só o próprio MEMBRO, na própria vaga
  (`auth.uid === uid`), e só para PC do roster da escola que publicou
  `pubs/{deviceId}`; `{pub, env < 1024, kcv}` e nada mais, `pub` e `kcv`
  casando `^[A-Za-z0-9_-]{43}$`.
- `redes/{id}` — PC DA ESCOLA; `id` casa `^[A-Za-z0-9_-]{22}$`;
  `{env < 16384, ts <= now}` e nada mais.
- Qualquer outro filho de `school/wifi` é recusado.

**Escola fechada — expressão MEMBRO** (inline em cada regra que antes usava
`auth.token.email != null` como porteiro da escola):

```
(auth != null && (root.child('school/meta/schoolUid').val() === auth.uid || (auth.token.email != null && auth.token.email_verified === true && root.child('school/members').child(auth.token.email.toLowerCase().replace('.', ',')).val() === true)))
```

O `replace` do RTDB é literal e troca **todas** as ocorrências (provado no
emulador). O fundador passa pelo uid, sem entrada em `members`; os demais
precisam de e-mail **verificado** e da entrada `true`.

- MEMBRO vale em: `devices/{id}/.read`; as cláusulas de e-mail de `bind`;
  `state`; `cmd`; `ack/{pushId}`; `school/keypair/.read`; `school/devices`,
  `stores` e `aulas`; `history/{tUid}`; `home/escola/.write`; `wallpapers/{tUid}`.
- Continuam como antes: `handoff`, `teachers`, `backup`, `device_uids`, os
  caminhos do dono do PC (`meta/uid`) e os do professor isolado
  (`bind/teacherUid === auth.uid`).
- `school/meta` — `.read` = conta com e-mail; `schoolUid/.read` = qualquer
  conta autenticada; `.write` = só criação (`!data.exists()`), por conta com
  e-mail verificado, com `schoolUid === auth.uid`.
- `school/keypair/.write` = só criação, e só se `meta/schoolUid` (já gravado
  ou no mesmo PATCH) for o próprio `auth.uid`.
- `school/members` — `.read` = MEMBRO; `.write` = só o fundador;
  `members/{emailKey}/.read` = a própria conta (e-mail verificado, chave
  igual); `.validate` = valor `true` e chave `^[a-z0-9,_+'-]+@[a-z0-9,-]+$`
  (o app recusa e-mails com `$ # [ ] /` ou espaço).

**Arquivo `/archive/{deviceId}`** — DONO = `devices/{id}/meta/uid === auth.uid`;
ESCOLA = `school/meta/schoolUid` existe **e** `devices/{id}/bind/teacherUid`
é igual a ele (a guarda `exists()` impede `null === null` num PC sem vínculo).

- `.read` = DONO ou MEMBRO; `.write` no nó inteiro = só apagar, por DONO ou
  MEMBRO.
- `nav/{dia}`, `navmon/{dia}` e `fotos/{dia}` — gravar = DONO **e** ESCOLA; apagar = DONO ou
  MEMBRO. `dia` casa `^[0-9]{4}-[0-9]{2}-[0-9]{2}$` e o valor precisa ter
  filhos (nada de valor cru no dia).
- `nav/{dia}/{k}` e `navmon/{dia}/{k}` = `{env: string < 65536, ts: number}`,
  nada mais. `navmon` lê também a monitora (§3.1) de PC listado em
  `/school/devices`.
- `fotos/{dia}/{ts13}` — `ts13` casa `^[0-9]{13}$`; `{u, r}` com
  `u === auth.uid` e `r` casando `^[A-Za-z0-9_-]{22}$`, e `l` opcional, só
  `true`; nada mais. Apagar uma foto só = DONO ou MEMBRO (o "Excluir" do app
  apaga o objeto no Storage e depois esta entrada).
- Qualquer outro filho de `archive/{id}` é recusado.

**Storage** — arquivo canônico `firebase/storage.rules` (espelhado nos dois
repos, como o `database.rules.json`; o `firebase.json` dos dois aponta as duas
rules e sobe os emuladores `database` e `storage`):

- `fotos/{deviceUid}/{day}/{file}` — `create`/`update` só pelo próprio
  `deviceUid`, com `day` no formato acima, `file` casando
  `^[0-9]{13}_[A-Za-z0-9_-]{22}[.]bin$` e tamanho < 400 KiB (`update`
  existe para o reenvio após timeout ser inofensivo); `get` = qualquer conta
  com `email_verified`; `delete` = o próprio `deviceUid` ou conta com
  `email_verified` (o "Excluir" do app; mesmo critério do `get`).
- `midia/{deviceUid}/{mid}/{file}` e `nuvem/{deviceUid}/{mid}/{file}` —
  `create`/`update` só pelo próprio `deviceUid`, `mid` de 16 caracteres,
  `file` casando `^[A-Za-z0-9_-]{22}_[0-9]{1,7}[.]bin$` e até 4 MiB + 64;
  `get` e `delete` como em `fotos/`.
- **Sem `list`** e todo o resto negado: o índice vive no RTDB atrás de
  MEMBRO e o nome leva 128 bits aleatórios (`r`), então só quem lê o índice
  monta o caminho.

## 5. Segurança (resumo)

- **AES-256-GCM** ponta-a-ponta; **X25519** deriva a chave (segredo nunca
  trafega nem repousa no banco).
- **Anti-replay** por `sid/seq` (+ `rev`/`hash` nos comandos de estado) e janela
  de `ts` por canal (§3).
- **TOFU duplo:** imposto pelas rules (`bind` não pode ser sobrescrito por outro
  professor) e pela extensão (pina `teacherPub`).
- **Token one-time no QR:** quem não vê a tela do Chromebook não consegue
  vincular; rotacionado após cada uso.
- **Riscos aceitos:** blob do wallpaper em claro no banco; metadados de
  pareamento (pubkeys, labels) em claro; ciphertext do último `report` repousa
  no banco (E2E — só a chave do professor abre; deletado ao desvincular);
  snapshot `classview` repousa cifrado no nó do telão e é exibido publicamente
  por design (§3, `set_class_view`).
  Chat, pedidos de liberação e miniaturas são cifrados com a chave do par
  PC↔escola, então **todo MEMBRO da escola** consegue decifrá-los; a separação
  "só o professor da aula vê" é de interface, não criptográfica. Miniaturas
  repousam em `/thumbs` só enquanto alguém olha a grade (PC e professor
  apagam), nunca são arquivadas, e não há aviso ao aluno (escolha do dono; a
  escola informa os responsáveis — LGPD). "Olhos em mim" não é lockdown: no
  Celita, um programa do aluno iniciado antes da trava pode brigar com o
  overlay (X11 não isola clientes); no ChromeOS, atalhos e apps fora do Chrome
  continuam acessíveis.
- **Histórico de aulas (retenção):** o app grava em `/history` os acessos de
  alunos VINCULADOS durante aulas ativas — cifrado (só o professor decifra),
  apagável na UI (por aula, por aluno ou tudo). Recomenda-se transparência
  com escola/responsáveis.
- **Escola fechada (lista de e-mails):** só o fundador e os e-mails que ele
  liberou em `/school/members` (Ajustes → Professores da escola) leem a chave
  da escola e os nós da escola. Quem não foi liberado vê "Seu e-mail (x) ainda
  não foi liberado. Peça ao professor que criou a escola para liberar em
  Ajustes → Professores da escola." (mesmo texto no app e no GTK do Celita),
  sem sair da escola nem mexer na chave. Ao abrir, o app confere a própria
  entrada, mas erro de rede ou demora (> 10 s) deixa seguir — as rules barram
  no servidor e o `permission-denied` do roster leva ao mesmo aviso; "Entrar
  na escola" só adota a chave depois de conferir. Limites registrados: o
  fechamento **não é retroativo** (até o deploy, qualquer conta Google lia a
  chave) e tirar alguém de `members` **não revoga** a chave que já está no
  celular/backup dele — revogar de verdade = trocar a keypair da escola e
  parear de novo. O porteiro nas rules usa `auth.token.email` — NUNCA
  `auth.provider` (conta linkada emite sign_in_provider 'anonymous' + email).
- **Arquivo da unidade (§7):** fotos e histórico cifrados ponta a ponta com
  a chave de sessão do par PC↔escola; 15 dias; só Celita OS; só PC vinculado
  à escola. Metadados em claro aceitos: dias, `ts13` do índice, tamanhos dos
  objetos. O `get` e o `delete` do Storage exigem só e-mail verificado (as
  rules do Storage não leem o RTDB): quem guardou caminhos do índice (ex.:
  ex-membro) ainda baixa ou apaga o objeto cifrado até ele expirar. Sem aviso visível no PC; a escola,
  como controladora, informa os responsáveis pelos próprios canais (LGPD
  art. 14).
- **Wi-Fi da escola (§9):** senha de rede só circula cifrada com a chave da
  frota, que só PC da escola e celular guardião têm (passa selada com X25519
  entre as duas pontas). O Firebase guarda só envelopes, e o console mostra só
  eles e o número de redes; MEMBRO, inclusive o fundador, não lê `redes` nem
  `chaves`. O celular guardião vê a chave da frota, mas não lê `redes` e só a
  guarda na memória do app. O `kcv` público em `meta` barra chave falsa: PC e
  celular só aceitam a chave cujo HMAC bate com ele, e ele nasce uma vez só,
  pelo PC que criou a chave — com ele, quem grava em `chaves` ou `entregas` não
  planta outra chave. Riscos aceitos: quem tem acesso de root a um PC da escola
  lê todas as senhas (o NetworkManager as guarda no disco do PC, sem a frota já
  era assim); um PC da escola comprometido pode apagar ou trocar redes para
  todos; qualquer PC da escola pode apagar ou trocar a chave selada para um
  guardião (só atrasa: o celular confere o `kcv`, apaga a que não bate e um PC
  sela de novo); e um MEMBRO pode se fazer de PC da escola com qualquer conta,
  até a do próprio professor: o `/devices/{id}/meta` e o `/device_uids` dela, e
  a entrada em `/school/devices`, que todo MEMBRO grava. Esse PC recebe a chave
  como qualquer outro (de PC ou de guardião) e lê todas as senhas; as rules não
  o distinguem de um PC de verdade, e a defesa é liberar em `/school/members`
  só professor de confiança.
- **Requisitos do console:** Auth anônima ON; rules publicadas. (Auth padrão
  não apaga contas anônimas; só com upgrade p/ Identity Platform existe
  "Automatic clean-up" — manter OFF nesse caso.)

## 6. Cliente Celita OS (agente do sistema)

No Celita OS o cliente do protocolo **não é a extensão**: é o
`controle-de-aula-agent`, um serviço do sistema (Python, systemd) que sobe no
boot e mantém identidade, pareamento, stream, presença e relatório — tudo
acima, sem mudança de formato. A extensão no Voges vira só o braço para abas,
ligada ao agente por native messaging. Consequências para o app: o PC aparece
online desde a tela de login, o `tab_report` chega com `tabs` vazias enquanto
ninguém abriu o navegador, `meta/ext` vem como `celita-<versão>`, e os tipos
`capture_screen`/`screen_snapshot` e os campos `apps`/`user` só existem nesse
cliente. O pareamento por QR é o mesmo (a extensão exibe o QR que o agente
gera). O `health_report` (§3) também só existe nesse cliente.

- **`meta/ext` = `celita-<versão do pacote>`**: o build do `.deb` grava a
  versão do pacote no `VERSION` do agente (e falha se não trocar exatamente
  uma linha). **`meta/os`** (agente ≥ 0.12.0, ≤ 20 caracteres) = versão
  instalada do `celita-os-completo` (`dpkg-query`), lida a cada registro — o
  apt reinicia o agente ao atualizar, então ela acompanha. É a que o app mostra
  entre parênteses ao lado do nome do PC (app ≥ 0.19.0), com
  " · desatualizado" quando for mais velha que a publicada no canal.
- **Página inicial:** o agente lê `/home/escola` (público) ao conectar, a
  cada sessão nova e a cada 60 s. Com resposta 200 e `cfg.url` válida
  (http/https, ≤ 2048) grava a política gerenciada
  `/etc/chromium/policies/managed/controle-de-aula-inicio.json`
  (`HomepageLocation`, `RestoreOnStartupURLs`, botão Início), só se mudou;
  nó `null` ou sem `url` válida apaga o arquivo; erro de rede/HTTP não mexe.
  A nova aba continua sendo a página do Celita (não redireciona).
- **Chamadas laterais** (arquivo, Storage, `/home/escola`,
  `school/meta/schoolUid`): 401/403 renova o token no máximo 1 vez a cada
  10 min, sem reconectar os streams; negação persistente = backoff de 10 min
  daquela funcionalidade.
- **Chat do aluno, trava e miniaturas** (agente ≥ 0.13.0): a janela
  "Falar com o professor" e o overlay da trava rodam como serviços
  transitórios do systemd com o uid do aluno (fora do cgroup do agente);
  a janela fala com o agente por `/run/controle-de-aula/aluno.sock` (grupo
  `nopasswdlogin`, só a sessão ativa). O histórico do chat fica no agente,
  por sessão. Miniaturas: `scrot -t 480x0` num diretório root `0711` com
  arquivos pré-criados para o aluno; leitura sem seguir links, só arquivo
  regular do uid certo, ≤ 256 KiB.
- **Apps fixados da escola:** o agente lê `/home/menu` junto com
  `/home/escola` e grava `/etc/celita/menu-fixados` (linha-marca
  `# controle-de-aula:`) só quando a lista muda; remove só arquivo com a
  marca. O "Fixar para todos" do menu grava o mesmo arquivo: vale o último.
- **Wi-Fi da escola** (pacote 1.30.0): só PC vinculado à escola (o mesmo
  critério do §7.1); detalhes no §9.
- **Energia** (pacote 1.30.0): o comando `energia` (§3) desliga, reinicia ou
  encerra a sessão; sem tela ou aviso no PC.
- **Páginas no diagnóstico** (extensão 0.8.0, pacote seguinte ao 1.31.1): com
  `diagnostico` (§3) vigente, o agente manda `{t:'diag', ativo:true}` pela
  ponte a cada `hello` e `{t:'diag', ativo}` quando a gravação liga, para ou
  vence; a queda da ponte desliga a medição. Ligada, a extensão mede as
  navegações da aba principal (webNavigation, fora o prerender; `ERR_ABORTED`,
  o aluno que parou ou saiu, não conta) e devolve `{t:'nav', itens:[{host, ms,
  resp?, erro?}]}` em lotes de 10 itens ou 5 s, até 50 guardados. Só o host
  sai, nunca caminho ou query. O agente só aceita da sessão ativa, descarta o
  item fora do formato (host em minúsculas sem caminho, `ms` e `resp` inteiros
  de 0 a 600000, `erro` = `net::ERR_*`) e guarda até 200 por minuto. No
  Chromebook não há agente, e a medição nunca liga.

## 7. Arquivo da unidade (fotos e histórico — Celita OS)

Pedido do usuário (2026-09-28). Só o agente do Celita grava; só o app lê.
Chave = **session key do par PC↔escola** (a mesma dos reports). A extensão
dos Chromebooks (ChromeOS) não participa.

### 7.1 Quem coleta e quando

- **Só PC vinculado à escola:** `bind.teacherUid == /school/meta/schoolUid`
  (o agente lê `schoolUid` com a conta anônima, guarda em cache e revê a cada
  conexão). Fora disso (professor isolado, que é anônimo e não teria como ver
  as fotos) não fotografa, não arquiva e descarta as filas. Desvincular
  descarta filas e cursores; o que já subiu fica (a retenção cuida).
- **Fotos (webcam) em qualquer conta** — aluno ou professor, inclusive no PC
  do professor: sessão gráfica ativa de conta humana (logind: Class=user,
  State=active, x11/wayland, uid ≥ 1000). Foto `login` ~10 s depois da entrada
  na conta; depois `login + 30 min·k` (`periodica`). Falha de captura: repete
  em 60 s, até 3 vezes, sem mexer no agendamento. Sessão que termina antes da
  foto de login não gera foto. Sem aviso visível no PC.
- **Tentativas** (`bloqueado`/`alerta`) e **histórico**: só nas contas
  controladas (onde a extensão roda e manda `report` pela ponte). O agente
  compara cada evento novo com `rules` (→ `bloqueado`, tem precedência) e
  `alerts` (→ `alerta`) pelo matching normativo; tentativa tira foto na hora,
  no máximo 1 a cada 60 s (evento dentro da janela reaproveita a última foto,
  se ela saiu) e não mexe no agendamento. O evento só ganha `foto` se a
  captura deu certo.
- Eventos com `ts` antes da entrada na conta (o navlog da extensão sobrevive
  entre sessões) ou mais de 60 s no futuro são ignorados. Dois cursores por
  sessão: um de exame (detecção) e um de envio (histórico, só avança com POST
  bem-sucedido), com dedup `ts|url` na fronteira.
- **Fila local** em `/var/lib/controle-de-aula`: toda foto é cifrada e gravada
  primeiro em `fotos-pendentes/` (dir 0700, arquivos 0600, teto 48, descarta
  > 15 dias) e só depois enviada; o histórico passa por `nav-pendente.json`
  (0600, teto 2000 eventos, descarta > 15 dias).

### 7.2 Dia e relógio

- **Dia** = data de `(ts_ms − 3 h)` em UTC (`AAAA-MM-DD`) — São Paulo é UTC−3
  fixo desde 2019. Mesma função no agente e no app (paridade testada perto da
  meia-noite UTC). O app nunca usa a data local do celular para nomes de nó;
  horas exibidas ficam no fuso do celular.
- **Relógio do PC:** o agente mede `offset = Date das respostas do Firebase
  − hora local` (RTDB e Storage; respostas sem `Date` não contam). Só com
  `|offset| > 2 min` o offset é somado ao que **sai** do PC: `ts` e nome da
  foto, `ts` dos eventos do lote, `login` do lote e do header, dia e
  retenção. Comparações internas (entrada na conta, cursores, dedup) ficam no
  relógio local cru, o mesmo da extensão e do logind — uma mudança de offset
  nunca reclassifica eventos. `login` é corrigido uma vez, ao criar o registro
  da sessão.

### 7.3 Foto arquivada ("foto-v1") — binário, sem base64

```
objeto    = nonce(12) || AES-256-GCM(key, nonce, plaintext)           (sem AAD)
plaintext = utf8(json_header) || 0x0A || jpeg_bytes
json_header = {"v":1,"type":"archived_photo","ts":<ms>,"motivo":"login"|"periodica"|"bloqueado"|"alerta"|"chat",
               "user":"<login da conta>","login":<ms da entrada na conta>,"url":"<só em bloqueado/alerta>",
               "mid":"<só em chat: o mid da mensagem do aluno (§3.2)>"}
```

JSON compacto (sem espaços, UTF-8): o primeiro `0x0A` separa. Abrir
**rejeita** `v != 1`, `type != "archived_photo"` e `header.ts` diferente do
`ts13` do nome. Funções: Python `seal_photo`/`open_photo` (`crypto.py`),
Dart `SessionCrypto.sealPhoto`/`openPhoto` (`lib/src/secure/crypto.dart`).
Vetor de paridade fixo: `agent/tests/fixtures/foto-v1.json` (Celita) =
`test/fixtures/foto-v1.json` (app).

Envio: `POST {storage}/v0/b/{bucket}/o?name=<fotos/{uid}/{dia}/{ts13}_{r}.bin>`
com `Authorization: Firebase <idToken>` e `Content-Type:
application/octet-stream`; depois do upload,
`PUT archive/{deviceId}/fotos/{dia}/{ts13} = {"u": uid, "r": r}`, com
`"l": true` a mais quando o motivo é `login` (Celita ≥ 1.30). A marca fica em
claro, como o horário do nome: só diz que ali começou uma sessão. Nunca
`getDownloadURL`. O app monta o caminho só com `u` e `r` do índice e baixa com
`getData` (teto 1 MiB).

### 7.4 Histórico arquivado ("nav-v1") — envelope de sempre (base64 de nonce||ct)

`POST archive/{deviceId}/nav/{dia}` = `{"env": seal(key, OBJ), "ts": {".sv":"timestamp"}}`

```
OBJ = {"v":1,"type":"archived_nav","user":"<login>","login":<ms>,
       "events":[{"ts":<ms>,"url":"...","title":"...","acao":"bloqueado"|"alerta" (opcional),
                  "foto":<ts13> (opcional — só se a foto saiu)}]}
```

- `aluno: {conta, nome, turma, ano?}` opcional no OBJ: quem entrou no portal
  naquela sessão (§3.3).

- Cortes: `url` ≤ 300, `title` ≤ 120, ≤ 50 eventos por lote, envelope
  < 64 KiB (o agente parte o lote ao meio até caber). Sem `sid/seq`.
- Um lote nunca cruza a meia-noite nem a sessão (dia do nó = dia dos eventos).
- "Finalizados" = todos menos o último; o último entra só depois de 60 s ou no
  fim da sessão (a extensão ainda pode preencher o título). Envio a cada 60 s
  (ou 50 eventos).
- O app descarta lote com `v != 1` ou `type != "archived_nav"` ("Parte do
  histórico deste dia não pôde ser aberta."), tira duplicatas por
  `login|user|ts|url` (POST reenviado após timeout), ordena por `ts` e agrupa
  por entrada na conta (`login` + `user`).

### 7.5 Qual foto mostrar para um site (app)

1. Se o evento tem `foto` e o índice `fotos/{dayOf(foto)}/{foto}` existe, é
   essa (o dia vem da própria foto: perto da meia-noite ela pode ser do dia
   anterior).
2. Senão, no dia do evento: `antes = orderByKey().startAt(ts13(max(login,
   início do dia))).endAt(ts13(ts)).limitToLast(1)` e `depois =
   orderByKey().startAt(ts13(ts)).limitToFirst(1)`; vale a mais próxima do
   `ts`. Se for a "depois", abre e confere `header.login`/`header.user` com os
   do lote; se não bater (ou não abrir), usa a "antes", se houver; se a
   "depois" não abrir e não houver "antes", mostra o erro da foto (apagada,
   ilegível ou falha de download). No passo 1, se a foto marcada não abrir,
   mostra o erro — não procura outra.
3. Sem nenhuma: "Nenhuma foto deste horário."

### 7.6 Retenção (15 dias: hoje e os 14 anteriores)

- **Agente** (quem poda de verdade): ao conectar e a cada 6 h,
  `GET archive/{id}/nav?shallow=true`, `.../navmon` e `.../fotos` e um PATCH com
  `null` nos dias `D <= hoje − 15`.
- **App** (reserva): 1 vez por dia por celular (data guardada nas prefs), para
  cada PC de `school/devices`, `update` multi-caminho com
  `archive/{id}/nav/{d}`, `.../navmon/{d}` e `.../fotos/{d}` = `null` para `d` de
  hoje−45 a hoje−15. Só poda depois de receber o relógio do servidor
  (`.info/serverTimeOffset` com conexão ativa; espera até 30 s, senão pula o
  dia) — um celular com a data adiantada apagaria dias ainda válidos.
  "Desconectar este PC" **não** apaga o arquivo.
- **Storage:** regra de ciclo de vida do bucket (idade > 15 dias, prefixo
  `fotos/`), versionada em `firebase/storage-lifecycle.json` e aplicada no
  console (§8, passo 2).
- O `/history` (ficha por aula/aluno gravada pelo celular) **não muda**: os 15
  dias valem só para `/archive` e as fotos.

### 7.7 Fotos e vídeos da Câmera (Celita OS ≥ 1.28.0)

O app Câmera do Celita grava tudo em `<Imagens>/Câmera` da conta (foto `.jpg`,
vídeo H.264/AAC `.mp4`). Conta de professor guarda as suas. No logout do aluno,
antes de a pasta voltar ao original, o `celita-reset-session` move o que a
Câmera gravou para `/var/lib/celita-camera/<conta>` (0700, só root): o próximo
aluno não vê, e o professor ainda recolhe. Guardado vence em 15 dias
(`mtime`), apagado pelo logout seguinte e pelo agente.

**Índice** — `midia/{deviceId}/{mid} = { env, ts }`, escrito só pelo PC
vinculado à escola; `env` (envelope de sempre, < 64 KiB) abre em:
```json
{ "v":1, "type":"midia", "mid":"AbCdEfGhIjKlMnOp", "tipo":"foto|video",
  "nome":"Vídeo 2026-10-07 10.01.00.mp4", "conta":"aluno", "ts":1791378060000,
  "bytes":7340032, "guardado":true, "expira":1792674060000,
  "duracao":3.5, "thumb":"<JPEG base64 de até 240 px | null>" }
```
`mid` = base64url dos 12 primeiros bytes de `sha256(conta \0 nome \0 mtime_ns \0 tamanho)`:
o mesmo antes e depois de o logout mover o arquivo. O agente varre a cada 20 s
(e logo depois de um `apagar_midia`), publica o que é novo e apaga do índice o
que sumiu. A miniatura e a duração saem de um processo à parte, como `nobody`,
que só recebe o descritor já aberto: o arquivo pode ter sido fabricado pelo
aluno, e decodificar vídeo como root seria abrir a porta.

**Envio ("midia-v1")** — depois do `enviar_midia`, o PC escreve
`envios/{deviceId}/{mid} = { u, r, partes, prontas, bytes, ts, erro? }`
(`u` = uid do PC, `r` = 22 caracteres aleatórios por envio) e sobe cada parte
de 4 MiB em `midia/{u}/{mid}/{r}_{n}.bin` como
`nonce(12) || AES-GCM(dados, aad = "midia-v1|{mid}|{r}|{n}|{partes}")`,
atualizando `prontas`. O aad prende a parte ao envio e à posição: trocada ou
fora de ordem, não abre. O app apaga o nó antes de pedir (um envio velho não
se confunde com o novo), baixa cada parte assim que fica pronta, monta o
arquivo, salva na galeria (álbum "Controle de Aula") e apaga as partes e o nó.
Sobra de envio que o app não recolheu o PC apaga depois de um dia. Erro do PC:
`erro: "falhou"`.

**Cópia na nuvem (Celita OS ≥ 1.44.0, app ≥ 0.38.0)** — pedido do dono
(2026-12-09): baixar sem o PC ligado. Sem pedido de ninguém, o PC sobe cada
item do índice, um por vez, do mais novo para o mais velho, depois dos
`enviar_midia` da fila. Mesmo formato midia-v1 (mesmo aad), com as partes em
`nuvem/{u}/{mid}/{r}_{n}.bin`; só com todas no Storage o PC escreve
`nuvem/{deviceId}/{mid} = { env, u, r, partes, bytes, ts }` (`env` = o mesmo
envelope do índice; `ts` = hora do servidor). O item vale **30 dias** a partir
de `ts`: o Storage apaga as partes pela regra de ciclo de vida (prefixo
`nuvem/`, 30 dias) e o PC apaga o nó quando passa do prazo. Cada `mid` sobe
uma vez só: apagada pelo app ou vencida, a cópia não volta, mesmo que o
arquivo continue no PC. Falha no envio: tenta de novo em 10 min. Baixar não
apaga a cópia (outro professor ainda baixa).

O app junta `midia` e `nuvem`: item só na nuvem (já saiu do PC) aparece pelo
`env` da cópia; cópia vencida (`ts` + 30 dias) não aparece. Com cópia, baixa
direto das partes, sem comando nem PC ligado; sem cópia, pede o envio de
sempre. "Apagar" manda `apagar_midia` ao PC (se ele estiver ligado) e apaga a
cópia (nó e partes). Leitura e escrita como `midia`: monitora não vê.

## 8. Ordem de implantação (escola fechada + arquivo)

1. Auditoria do Auth (só leitura): listar as contas com e-mail e conferir com o
   usuário — é a semente de `/school/members`. Conta desconhecida ⇒ fotos e
   histórico esperam uma troca de keypair da escola + re-pareamento.
2. Criar o bucket em modo produção; publicar `storage.rules` e a regra de ciclo
   de vida.
3. App novo (com "Professores da escola") no celular do fundador;
   `/school/members` semeado.
4. Deploy do `database.rules.json`.
5. Pacote do Celita (agente) e APK para os professores.

### Recursos de turma (app 0.20.0, extensão 0.7.0, Celita 0.13.0)

1. Publicar o `database.rules.json` novo no console (superconjunto: clientes
   antigos não percebem).
2. Pacote do Celita 0.13.0 (embute a extensão 0.7.0) e extensão 0.7.0 na Web
   Store. Nos Chromebooks, conceder "Permitir miniatura da tela" no popup
   (uma vez por aparelho) para a grade mostrar a tela.
3. APK 0.20.0 para os professores.
Fora de ordem nada quebra: escrita nova negada mostra ao professor "O
servidor da escola ainda não foi atualizado para este recurso".

### Fotos de entrada na conta (app 0.24.0, Celita 1.30.0)

1. `database.rules.json` com `l` no índice das fotos (superconjunto). Antes
   das rules, o agente 1.30 teria o índice recusado e as fotos esperariam na
   fila do PC.
2. Pacote do Celita 1.30.0 e APK 0.24.0, em qualquer ordem: foto sem `l` só
   não aparece na galeria (continua no histórico de cada PC).

### Push dos recados (app 0.23.0)

1. `database.rules.json` com `/fcm` e a função `avisarRecado`
   (`firebase deploy --only database,functions` na pasta `firebase/` do app).
2. APK 0.23.0. Sem as rules, o registro do token falha calado e o app segue
   notificando só com ele aberto; o PC não muda.

### Wi-Fi da escola e energia (app 0.25.0, Celita 1.30.0)

1. `database.rules.json` com `/school/wifi`
   (`firebase deploy --only database` na pasta `firebase/` do app). Sem as
   rules o agente recebe 401, recua 10 min e segue tentando; nada quebra.
2. Pacote do Celita 1.30.0 e APK 0.25.0, em qualquer ordem: PC antigo
   responde `tipo_desconhecido` ao `energia`, e o app diz que precisa
   atualizar.

### Wi-Fi sem outro PC ligado (app 0.29.0, Celita 1.31.0)

1. `database.rules.json` com `meta/kcv`, `guardioes` e `entregas` em
   `/school/wifi` (superconjunto), publicado pelo usuário no console.
2. Pacote do Celita 1.31.0, com prioridade para o PC de `meta.de` (hoje, a
   Unidade 28: só ele grava o `kcv` da meta antiga) e para as unidades ainda
   no 1.28.
3. APK 0.29.0 para os professores.

Com a `meta` já criada (a de hoje, da Unidade 28), a ordem não importa: sem as
rules, o agente só registra aviso e o guardião para calado. Sem `meta` (escola
nova, ou o recomeço do §9), as rules vêm antes: as antigas recusam a `meta` com
`kcv` (401), e o PC 1.31.0 descarta a chave que sorteou e tenta de novo a cada
1 min, sem nunca criá-la. Sem `kcv`, os celulares esperam e a chave segue só de
PC para PC. No console, conferir `meta/kcv` com 43 caracteres,
`guardioes/{uid}/chave` depois que um PC 1.31 ligar e `entregas/{id}/{uid}`
para cada PC de `pubs`. Se o PC de `meta.de` não voltar: o recomeço do §9, com
as rules novas já publicadas.

### Recados com o app fechado (app 0.30.0)

1. Função `avisarRecado` nova (`firebase deploy --only functions` na pasta
   `firebase/` do app). Vale para qualquer versão do app: o recado de PC sem
   reserva viva passa a ir ao fundador (§3, `up`). O log da função diz o
   motivo de cada execução: `sem_destinatario`, `sem_dados`, `sem_celular`
   ou `enviado`, com a contagem de celulares. Até o APK novo, com o app velho
   aberto na frente, esse recado não toca: o FCM o entrega ao app aberto, que
   não o mostra.
2. APK 0.30.0 (já inclui o 0.29.0). Abrir o app uma vez depois de instalar:
   só daí em diante o serviço em primeiro plano sobe sozinho no boot e depois
   de cada atualização, conta na notificação fixa os PCs ligados (§1,
   Presença) e renova a reserva da aula aberta (§1, `aulas`), também com o
   app fechado. No Samsung, a bateria do app em "Sem restrições" e o app em
   "Apps nunca suspensos" (passo a passo no guia do professor); sem isso, as
   listas de suspensão derrubam o serviço e podem segurar o push.

As rules não mudam: o serviço só lê o roster (`school/devices` ou
`teachers/{uid}/devices`), `devices/{id}/presence` e `school/aulas`, renova
a própria reserva e regrava o próprio token em `/fcm/{uid}`, o que elas já
permitem. Os PCs (extensão e agente do Celita) também não mudam. O app do
professor no Celita segue a mesma regra do destinatário a partir do próximo
pacote do Celita, em qualquer ordem.

### Diagnóstico de Wi-Fi e da tampa (app 0.31.0, Celita 1.31.1)

1. Rules com `/diag` (deploy).
2. Celita 1.31.1 (agente com o `diagnostico`); o PC escolhido pega pelo
   "Atualizar o Celita OS agora".
3. APK 0.31.0: no ⋮ do PC, "Gravar diagnóstico". PC sem o agente novo
   responde `tipo_desconhecido` ("versão antiga — atualize-o").
4. Internet e páginas (pacote seguinte ao 1.31.1, com a extensão 0.8.0 dentro):
   sem mudança de rules nem de app; o registro só ganha campos. A extensão 0.8.0
   na Web Store não muda nada no Chromebook (lá não há agente).

### Login obrigatório e galeria de telas (app 0.36.0, Celita 1.42.0)

1. APK 0.36.0: o app só abre com conta Google; conta sem vínculo (fundador,
   `/school/members` ou `/school/monitores`) fica na tela de espera, que
   confere de novo a cada 5 s. O papel decide o app: professor ou monitora
   (não há mais "Entrar como monitora" em Ajustes). Galeria de telas no
   professor (Aula) e na monitora (Sala).
2. Celita 1.42.0: o `carga_report` leva o aluno da chamada. Antes dele, a
   galeria da monitora mostra só a unidade.

### Chat com escolha de quem recebe (app 0.35.0, Celita 1.41.0)

1. Rules com `/school/equipe`, `state/aluno` e `mon/up` (deploy).
2. APK 0.35.0: professores e monitoras abrem o app uma vez para entrar na
   equipe; o professor marca o ano de cada turma.
3. Celita 1.41.0: a janela do chat pede nome e ano e mostra a equipe. Antes do
   passo 2 a lista fica vazia e o aluno vê "Nenhum professor disponível agora".

### Histórico para a monitora (app 0.34.0, Celita 1.41.0)

1. Rules com `archive/{id}/navmon` (deploy). Antes dele, o agente novo tem a
   cópia recusada e segue só com o lote da escola.
2. Celita 1.41.0 (agente 0.25.0 grava a cópia).
3. APK 0.34.0: "Histórico" no PC, no modo monitora. O número da unidade vem
   do `meta/label` ("Unidade N"), que o PC atualiza ao receber `set_unit`;
   `bind/numero` só vale enquanto o rótulo não tem número.

### Saúde da frota (app 0.32.0, Celita 1.38.0)

1. Rules com `devices/{id}/health` (deploy). Antes dele, o agente novo tem a
   gravação recusada e tenta de novo a cada hora, sem outro efeito.
2. Celita 1.38.0 (agente 0.23.0 com o `health_report`).
3. APK 0.32.0: em Ajustes, "Saúde da frota". PC com agente antigo aparece só
   pelos motivos que o app já conhece (versão do Celita e dias sem aparecer).

### Galeria na nuvem (app 0.38.0, Celita 1.44.0)

1. Rules com `nuvem/{deviceId}` (deploy de `database` e `storage`) e a regra
   de ciclo de vida de `firebase/storage-lifecycle.json` (prefixo `nuvem/`, 30
   dias) no bucket. Antes delas, o agente novo tem o envio recusado e tenta de
   novo a cada 10 min.
2. Celita 1.44.0: o PC passa a subir sozinho fotos e vídeos da Câmera.
3. APK 0.38.0: baixa da nuvem com o PC desligado. App antigo segue pedindo o
   envio ao PC, como antes.

## 9. Wi-Fi da escola (Celita OS ≥ 1.30.0)

Pedido do dono (2026-10-17): toda rede que uma unidade da escola conhece,
todas conhecem — inclusive as salvas na conta de aluno. Só o agente do Celita
lê e grava redes, e só em PC vinculado à escola (§7.1); o app só entra como
guardião da chave da frota (abaixo), sem ler redes.

**Chave da frota** — 32 bytes aleatórios, a mesma em todos os PCs da escola.
`meta = {de, ts, kcv}`: `kcv` (Celita ≥ 1.31.0) = `HMAC-SHA256(chave,
"wifi-frota-kcv-v1")` em base64url sem `=` (43 caracteres) diz qual é a chave
sem revelá-la, e é comparado com `==` (é público). Toda chave selada (PC→PC,
PC→celular, celular→PC) é o envelope (§3) com `{v:1, k:"<chave em
base64url>"}`, selado com `HKDF-SHA256(X25519(priv, pública do outro lado),
salt="controle-de-aula", info="wifi-frota-v1")`.

1. O PC publica a própria pública em `pubs/{deviceId}` (a do `meta/pub`).
2. Tem a chave guardada? Confere com a `meta`: sem `meta` (o console apagou
   `/school/wifi`) ou com `kcv` diferente, descarta a chave e recomeça. `meta`
   sem `kcv` (de antes da 1.31.0): o PC de `meta.de` grava `meta/kcv` uma vez;
   os outros seguem com a chave.
3. Sem chave, procura a entrega: de outro PC em `chaves/{deviceId}` =
   `{de, env}`, aberta com `pubs/{de}`, ou do celular de um professor em
   `entregas/{deviceId}/{uid}` = `{pub, env, kcv}`, com `pub` = pública de um
   par efêmero só daquela entrega e `kcv` = o da chave que vai dentro (o PC não
   confia nele: confere a chave aberta com o da `meta`). Com `kcv`, vale só a
   chave que bate com ele (a
   de PC errada é apagada, para um PC certo entregar de novo); sem `kcv`, só a
   de PC. Sem chave, o PC pergunta de novo a cada 1 min, também quando as
   rules o negam (PC recém-pareado antes de entrar no roster); com a chave,
   negado recua 10 min.
4. Sem entrega e sem `meta`: o PC sorteia a chave, guarda em disco **antes** e
   grava `meta = {de: deviceId, ts, kcv}` (create-once: se outro PC chegou
   primeiro, as rules recusam e ele descarta a dele). Caiu entre as duas
   gravações? Ao voltar, `meta.de` igual ao próprio id confirma a chave
   guardada.
5. A cada sincronização (5 min e a cada mudança nos perfis), quem tem a chave
   sela para cada `pubs/{id}` que ainda não tem `chaves/{id}` e para cada
   `guardioes/{uid}` que ainda não tem `chave` (até 50 por vez, somando os
   dois), com a pública do destino. Destino recusado (PC que saiu da escola)
   não para os outros.

**Guardiões** (app ≥ 0.29.0) — o celular de cada professor da escola (MEMBRO,
inclusive o fundador), com o app aberto, entrega a chave a PC novo mesmo sem
outro PC ligado:

- O par X25519 é só do celular (`wifi_guardiao.txt`): fica fora do backup do
  Android e do `/backup`, e nunca vira a chave da escola nem vai no login por
  QR. O app grava `guardioes/{uid} = {pub, ts}` com set no nó inteiro (celular
  trocado = pública nova, e a selada antiga sai junto); um PC sela a chave em
  `guardioes/{uid}/chave = {de, env}` no passo 5. A vaga é uma por conta: com
  a mesma conta em dois aparelhos (celular e tablet, ou o antigo ainda aberto),
  fica com ela o último que abriu, e o outro para até o app abrir de novo.
- Com `kcv`, o app abre a selada com `pubs/{de}` e confere o `kcv`; se não
  abre ou não bate, apaga `guardioes/{uid}/chave` e um PC sela de novo. Sem
  `kcv`, espera.
- Para cada PC do roster que publicou `pubs/{id}` e ainda não tem a entrega
  dele com o `kcv` atual, grava `entregas/{id}/{uid}` (par efêmero novo a cada
  entrega; a vaga de outra chave é regravada), uns 2 s depois da última
  mudança; o PC a recebe no passo 3.
- A chave da frota só existe na memória do app: zera quando o `kcv` ou o
  próprio nó mudam e quando o guardião para (saída da escola, acesso negado).
  O guardião nunca lê `redes` nem `chaves`, e para calado se as rules negam.

**Recomeço** — chave perdida em todos os PCs (nenhum a guarda), ou PC de
`meta.de` fora de vez antes de gravar o `kcv`: apagar `/school/wifi` no
console, só com as rules novas publicadas (as antigas recusam a `meta` com
`kcv`, §8) e com as outras unidades no 1.31.0 ou desligadas: um PC < 1.31.0
ligado não confere o `kcv` e regrava as redes com a chave antiga, e aí as
redes alternam, PC novo pode ficar sem elas e um "Esquecer" se perde. Os PCs
≥ 1.31.0 descartam a chave e publicam a pública de novo; o primeiro cria chave
e `kcv`, os outros recebem, os celulares se cadastram sozinhos e as redes
sobem de novo, inclusive as que a unidade recebeu da escola e não conectou.

**Uma rede** — `redes/{id}` = `{env, ts}`, `ts` do servidor, `env` = envelope
selado com a chave da frota com `{v:1, id, dados, ok}` ou, para rede esquecida,
`{v:1, id, apagada:true}`. `id` = os 22 primeiros caracteres do base64url de
`SHA-256(ssid ‖ 0x00 ‖ classe)`, classe `aberta` (aberta, OWE), `senha`
(WPA-PSK, SAE) ou `conta` (WPA-EAP). `ok` = hora (ms, relógio do servidor) da
última conexão que deu certo naquele PC depois da última gravação do perfil
(`timestamps` do NetworkManager; 0 se não conectou desde então).

```json
{ "v":1, "ssid":"U0FMQSA4", "oculta":false, "seguranca":"wpa-psk", "psk":"…" }
{ "v":1, "ssid":"ZWR1cm9hbQ", "oculta":true, "seguranca":"wpa-eap",
  "eap":{ "metodos":["peap","ttls"], "identidade":"…", "senha":"…",
          "fase2":"mschapv2", "anonima":"…", "dominio":"…" } }
```

Não viajam: WEP, rede com certificado (caminho de arquivo), EAP-TLS, senha
guardada no chaveiro de uma conta (`*-flags` ≠ 0), hotspot e ad hoc. A conexão
automática é de cada unidade (Celita ≥ 1.31.0, chave "Conectar automaticamente"
nas Redes salvas): não viaja e fica quando a escola regrava o perfil. Ao gravar,
o agente mexe só em rede e senha do perfil que a unidade já tem (IP,
prioridade e endereço físico ficam) ou cria `celita-<id>.nmconnection`.

**Preferidas** (pacote seguinte ao 1.31.1, chave "Preferida" nas Redes salvas
da Central) — as redes que puxam a unidade quando aparecem com sinal bom, em
todas as unidades. Viajam num registro reservado de `redes`, com o id da
classe que nenhuma rede tem: os 22 primeiros caracteres do base64url de
`SHA-256("celita-preferidas-v1" ‖ 0x00 ‖ "lista")`, e no `env` `{v:1, id,
preferidas:[ids de rede]}` (até 200). Vale a mudança mais nova: o pedido da
Central desta unidade (hora dele) contra o `ts` do registro; sem internet ou
sem a chave, o pedido espera. Cada unidade põe `autoconnect-priority` 10 no
perfil da rede preferida e tira do que saiu da lista; prioridade posta de
outro jeito fica. Agente de antes lê o registro como formato novo e o deixa
como está.

**Quem vence** (a cada 5 min e a cada mudança nos perfis):

- Só aqui: sobe **depois de conectar**, ou logo se é aberta. Só na escola:
  grava aqui.
- Os dois iguais: nada. Se a da escola nunca conectou (subiu de quem só a
  recebeu, no recomeço) e esta já, sobe com o `ok` daqui.
- Mudou só aqui: sobe **depois de conectar** (`ok` maior que o da escola, ou a
  da escola nunca conectou) — senha errada numa unidade não derruba as outras.
  Não conectou em 30 min e a da escola já conectou: volta a da escola.
- Mudou só na escola: grava aqui.
- Mudou dos dois lados: vence o `ok` maior; empate, o mais novo.
- Esquecida no "Esquecer" da Central de Configurações, que avisa o agente
  antes de apagar o perfil (em todo PC da escola, também sem internet ou antes
  de a chave chegar): quando aquele perfil some daqui, sobe `apagada` e as
  outras unidades apagam o perfil, mesmo que sobre aqui outro perfil da mesma
  rede sem a senha para todas as contas ou com certificado (esse não é
  completado); outro perfil completo dela mantém a rede. O pedido vale 10 min
  se o perfil continua aqui e uma semana se não chega à escola; versão salva em
  outra unidade depois dele vence, e a rede volta com ela. Sumiu de outro jeito
  (login que falhou, `nmcli`, conta de aluno): volta.
- `apagada` na escola: apaga aqui o perfil anterior à exclusão, e também o
  regravado depois dela sem mudar o que viaja (a chave "Conectar
  automaticamente", o NM completando o arquivo); salvo de novo com outra versão
  depois dela, sobe de novo para todas, depois de conectar ou logo se é aberta.
- Perfil da mesma rede sem a senha para todas as contas (pedido de senha
  cancelado, chaveiro de uma conta): a da escola completa o mesmo perfil. Com
  certificado desta unidade: não conta como esquecido nem ganha cópia.
- Rede da escola que esta versão não lê (formato novo) fica como está. Com
  `kcv`, a que não abre com a chave (de antes do recomeço) vale como ausente e
  é regravada por quem tem a rede; sem `kcv`, fica como está.

## 10. Tipos reservados (futuro)
`lock_screen`, `unlock_screen` e `focus_mode` foram aposentados: a trava é
estado (`set_lock` em `state/lock`) e o modo prova também (`set_exam` em
`state/exam`). Nenhum tipo reservado no momento.
