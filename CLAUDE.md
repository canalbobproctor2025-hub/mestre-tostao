# Mestre Tostão (@mestretostao)
Reels animados em código, português do Brasil: ganhar, guardar e investir dinheiro. Meta: vender o e-book "As Lições do Mestre Tostão".
- Identidade: `identidade/perfil.md`.
- Mistura: ~70% listas e contas práticas, ~30% série com votação A ou B. Contas sempre com valores atuais e fonte na tela. Nunca prometer ganho.
- Postagem: skill /instagram-nuvem. Robô `scripts/postar_ig.py` (envio por link do Release), relógio `scripts/relogio.py`.
- Horários: 8h, 11h30, 14h, 18h, 21h (Brasília).
- Fila: `postagem/fila/<lote>/NN-nome.mp4` + `.txt` (legenda) + `.png` (capa) -> `python scripts/postar_ig.py nuvem` + commit + push.
- App da Meta reaproveitado: id 1667018381777844. Ao gerar token no Explorer, NUNCA desmarcar as outras Páginas, senão os tokens delas caem.
- Relógio LIGADO desde 18/12/2026 (`schedule` ativo, COMECA_EM 2026-12-19T08:00). Lote 02 = 50 reels, 5 por dia, de 19/12 a 28/12/2026 (último às 21h). Novo lote: basta pôr na fila, rodar `nuvem` e dar push.
- Token da Página no `.env` não expira; acesso aos dados até 18/03/2027 (renovar antes). Para o GitHub: `python scripts/copiar_token.py` copia o token e o usuário cola.
- Segredos só no `.env` (PC) e nos segredos do GitHub.

## Produção (Remotion, tudo em código; fica só no PC)
- Mascote: `src/mascote.tsx` (props humor, boca, mãos, dedos, olhar, bengala). Artes: `src/artes.tsx`. Fonte: Lilita One.
- Gerar: `npx remotion bundle src/index.tsx --out-dir out/bundle` e depois `npx remotion still out/bundle <Id> saida.png --browser-executable=<caminho em remotion.config.ts>` (o caminho desta pasta é longo demais para o navegador do Remotion).
- Reel 1: `roteiros/reel01.md` (aprovado e publicado em 18/12/2026 pela nuvem: https://www.instagram.com/reel/DhGxFMghcnN/; voz escolhida: Mestre Brio `cae522bf-91bf-4222-84fb-10786c5f68c3` no Dark Planner).
- Novo reel: fala -> áudio (Dark Planner) -> `audio/r16.wav` (16 kHz mono) -> `scripts/tempos.py NN` (tempo das palavras e boca) -> `src/reelNN.tsx` -> `scripts/trilha.py NN` (trilha sintetizada, -14 LUFS) -> render com `--concurrency=10`.
- Cartola não pode cobrir texto: topo dela = y - 495 x k do componente M. Legenda em y 1385 a 1500.
- Visual do mascote aprovado com o reel 1. Cada vídeo precisa do OK do usuário antes de publicar, salvo se ele autorizar o lote.

## Produção em lote (50 reels com 1 áudio só; arquivos só no PC)
1. Roteiros em `roteiros/loteNN.py` (só dados: cenas + fala; `|` marca quando cada elemento entra). Rodar o arquivo confere marcas e contas e grava `.json` e `_fala.txt` (reels separados por `[pause2]`).
2. Um único `darkplanner.py gerar roteiros/loteNN_fala.txt audio/loteNN/completo.mp3 <voz>`.
3. `scripts/cortar_lote.py NN cortar` -> `tempos <parte> 5` (5 em paralelo) -> `juntar`. Conferir no log "inicio/fim" e as diferenças (só números e homófonos).
4. `scripts/trilha_lote.py NN <parte> 5`; importar `src/loteNN.json` em `src/index.tsx`; `npx remotion bundle`.
5. `node scripts/render_lote.mjs capas|videos loteNN todos --conc=5` (um processo só: dois disputam a porta; ~28 s por vídeo; pula os prontos). `stills` + `scripts/folha.py` para revisar as cenas.
6. `scripts/montar_lote.py NN` -> `montar_lote.py NN preparar` -> `postar_ig.py nuvem` -> commit + push.
- Motor: `src/lote.tsx` (11 tipos de cena), ícones em `src/icones.tsx`. Cores: verde (contas), vinho (golpes e Natal), roxo (A ou B), noite (histórias).
- Pesquisa do nicho: `roteiros/pesquisa_2026-12.md`.
