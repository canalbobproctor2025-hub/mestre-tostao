# Mestre Tostão (@mestretostao)
Reels animados em código, português do Brasil: ganhar, guardar e investir dinheiro. Meta: vender o e-book "As Lições do Mestre Tostão".
- Identidade: `identidade/perfil.md`.
- Mistura: ~70% listas e contas práticas, ~30% série com votação A ou B. Contas sempre com valores atuais e fonte na tela. Nunca prometer ganho.
- Postagem: skill /instagram-nuvem. Robô `scripts/postar_ig.py` (envio por link do Release), relógio `scripts/relogio.py`.
- Horários: 8h, 11h30, 14h, 18h, 21h (Brasília).
- Fila: `postagem/fila/<lote>/NN-nome.mp4` + `.txt` (legenda) + `.png` (capa) -> `python scripts/postar_ig.py nuvem` + commit + push.
- App da Meta reaproveitado: id 1667018381777844. Ao gerar token no Explorer, NUNCA desmarcar as outras Páginas, senão os tokens delas caem.
- Relógio DESLIGADO. Para ligar: definir COMECA_EM, reativar o `schedule` em `relogio.yml` e rodar `gh workflow run relogio.yml`. Só com vídeos aprovados pelo usuário.
- Token da Página no `.env` não expira; acesso aos dados até 18/03/2027 (renovar antes). Para o GitHub: `python scripts/copiar_token.py` copia o token e o usuário cola.
- Segredos só no `.env` (PC) e nos segredos do GitHub.
