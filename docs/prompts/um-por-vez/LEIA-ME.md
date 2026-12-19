# Um problema por mensagem

Cada arquivo é **uma** mensagem para o agente do Lovable. Mande na ordem, espere
terminar e confira antes do próximo. Mensagem pequena gasta menos crédito e fica
mais fácil de revisar.

Os problemas de **banco** não estão aqui: foram corrigidos direto no banco em
16/10. O registro está em [`../../sql/2026-10-16-correcoes.sql`](../../sql/2026-10-16-correcoes.sql).

| # | Problema | Precisa de | Estado |
|---|---|---|---|
| 01 | Não tem botão de Entrar | — | ✅ 23/10 (bc492d8) |
| 02 | Não tem "Minha conta" nem excluir conta | 01 | ✅ 23/10 (63f07e3, fechado em c822af3) |
| 03 | A tela finge que salvou (chat e lembrete do grátis) | 01 | ✅ 24/10 (c822af3) |
| 04 | Resultado com cartões vazios | — | ✅ 25/10 (62c82d1) |
| 05 | Cara de app genérico e confiança inventada | — | ✅ 25/10 (29847b5) |
| 06 | Candidatas sem foto de exemplo | — | ✅ 27/10 (b15e73a) |
| 07 | Catálogo não abre a planta; busca quebra | — | ✅ 27/10 (41531a9) — falta ver no navegador, pedido no 08 |
| 08 | Carregamento infinito | — | ✅ 31/10 (780a5ed) |
| 09 | Privacidade, termos, toxicidade, crédito do Pl@ntNet | — | ✅ 19/12 (15d1166 + `09b`, b9f6d61) |
| 10 | App não instala no iPhone (sem notificação) | 05 | ⏳ |
| 11 | Origem permitida larga demais | — | ⏳ |
| 12 | Lembrete da planta identificada | 03 | ⏳ |
| 13 | Histórico do chat carrega as mensagens antigas | — | ⏳ |
| 14 | Foto do usuário some ao recarregar | 01 | ⏳ |
| 15 | Fotos do catálogo ainda do Unsplash | — | ⏳ |
| 16 | Publicar e consertar o cron | 01 a 11 | ⏳ |
| 17 | Registrar o SQL de 16/10 como migration | — | ⏳ |

**Depois do 16, o app está pronto para mostrar.**
