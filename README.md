# vigia-portal

Avisa no celular (app ntfy) quando o Portal Minas Rodas cai e quando volta. Roda no GitHub Actions a cada 5 minutos,
de fora do servidor, e testa só o endereço público `https://portal.minasrodas.com.br/saude`.

- `vigia.yml`: o teste. Duas tentativas com 30 s entre elas; avisa ao cair, de hora em hora enquanto continua fora e ao voltar.
- `manter-ligado.yml`: religa o vigia toda semana (o GitHub desliga rotinas paradas há 60 dias em repositório público).
- O canal do ntfy fica no segredo `NTFY_TOPICO` do repositório. Para trocar: `gh secret set NTFY_TOPICO`.
- Testar o aviso: Actions › vigia › Run workflow, com "Mandar um aviso de teste" marcado
  (ou `gh workflow run vigia -f teste=true`).

O GitHub às vezes atrasa as rodadas agendadas em alguns minutos. Demanda P22 do painel da Nayelle.
