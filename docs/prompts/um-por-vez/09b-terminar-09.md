Termine o item 09: o commit 15d1166 ficou pela metade. **Não investigue de novo.** As páginas `/privacidade` e `/termos` e o `LegalFooter.tsx` já existem. Faça só isto:

1. **`plants.ts`: toxicidade** (fonte: lista de plantas tóxicas da ASPCA).
   - samambaia (falta): `{pets:'não', criancas:'não', nota:'A samambaia (Nephrolepis exaltata) não é considerada tóxica para cães e gatos.'}`
   - girassol: `{pets:'não', criancas:'não', nota:'O girassol não é considerado tóxico para cães e gatos.'}`
   - rosa: `{pets:'não', criancas:'não', nota:'A rosa não é considerada tóxica. Cuidado com os espinhos.'}`
   - lavanda: `{pets:'sim', criancas:'incerto', nota:'Tóxica para cães e gatos se ingerida: pode causar enjoo e vômito. O óleo essencial é mais perigoso que a planta.'}`
   - palmeira, só a nota: `'Varia conforme a espécie. A cica (palmeira-sagu), que parece palmeira, é muito tóxica para animais e pessoas.'`
2. **`src/routes/api/identify-plant.ts`:**
   - acrescente `toxicidade` **opcional** ao schema do plano de cuidado, no mesmo formato do tipo em `plants.ts`;
   - no prompt, peça: "sim" só com registro confiável de toxicidade; na dúvida, "incerto";
   - se o campo vier ausente ou inválido, **descarte só o campo** e não reprove a resposta.
3. **Aviso no resultado.**
   - Em `src/lib/plant-result.ts`, crie `toxicityLevel(plant)`, que devolve `'toxic' | 'uncertain' | 'safe' | null`:
     - `'toxic'` se pets ou crianças for "sim";
     - `'uncertain'` se algum for "incerto";
     - `'safe'` se os dois forem "não";
     - `null` se não houver o campo.
   - Escreva testes para ela em `plant-result.test.js`.
   - No `ResultBody` do `SmartGarden.tsx`, use o nível assim:
     - **toxic**: caixa em destaque `.sg-toxic-alert` com "⚠️ Planta tóxica", para quem ela é tóxica (animais e/ou crianças) e a nota;
     - **uncertain**: uma linha discreta com a nota e "Mantenha longe de crianças e animais";
     - **safe**: uma linha discreta com a nota;
     - **null**: nada.
   - Isso vale também para a planta aberta pelo catálogo.
4. **Rodapé:** coloque o `<LegalFooter />` na home, em `/plantas`, em `/conta` e em `/auth`. No login, ele fica abaixo do cartão.
5. **CSS** em `smart-garden.css`:
   - `.sg-legal-footer`: texto pequeno, centralizado e discreto, links sublinhados, espaço embaixo com `env(safe-area-inset-bottom)`;
   - `.sg-legal-page`: largura máxima de 720px, margem lateral de 16px e títulos legíveis;
   - `.sg-toxic-alert`: fundo vermelho claro, borda vermelha e texto escuro.
6. **Confira um texto:** a privacidade diz que a foto sai comprimida e sem GPS. Confirme no código que a foto é redesenhada num canvas antes do envio. Se não for, tire essa frase.
7. **Não peça o secret `CONTACT_EMAIL` agora.** O dono cadastra depois pelo formulário de secrets, e a página já esconde o contato quando ele falta.

No fim: build limpo, testes rodando e uma lista curta do que mudou.
