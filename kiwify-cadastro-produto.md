# Cadastro na Kiwify — Renda Extra com Faróis

Tudo pronto para copiar e colar. Os campos estão na ordem em que a Kiwify pede.

---

## 1. Dados básicos

**Nome do produto**
```
Renda Extra com Faróis
```

**Nome alternativo** (caso queira algo mais descritivo para buscas dentro da plataforma)
```
Renda Extra com Faróis — Método Completo de Restauração
```

**Tipo de produto:** Ebook / Produto digital
**Formato de pagamento:** Pagamento único
**Moeda:** Real (BRL)

**Página de vendas**
```
https://rendaextracomfarois.com.br
```

**Nome que aparece na fatura do cartão** (máx. ~22 caracteres — evita contestação de compra)
```
RENDAEXTRAFAROIS
```

---

## 2. Descrição do produto

**Descrição curta** (checkout / listagem)
```
Aprenda restauração de faróis do zero e transforme sábado e domingo em renda extra. Método completo em 10 capítulos — comece com menos de R$35, sem experiência e sem estrutura.
```

**Descrição completa**
```
Você não precisa de dinheiro, oficina ou experiência para começar a ganhar com restauração de faróis. Precisa de método.

Renda Extra com Faróis é o passo a passo completo de quem saiu de R$5 por lavagem em um lava-rápido e construiu o próprio salão automotivo usando exatamente o que está neste ebook.

São 10 capítulos diretos, sem teoria inútil:

• O processo completo de restauração — avaliação, proteção, lixamento, polimento, aplicação de polímero e finalização
• A lista exata de materiais, com marcas e faixas de preço, para começar com menos de R$35
• Quanto cobrar e como justificar o preço sem baixar o valor por insegurança
• Como conseguir os primeiros clientes sem seguidores e sem anúncio pago: grupos de Facebook, status do WhatsApp, indicação, parcerias com mecânicos e lava-jatos
• Como fotografar o antes e depois — a ferramenta que mais vende neste mercado
• Como escalar de renda extra para renda consistente com combos e serviços complementares
• Os 4 erros que mais travam iniciantes, e como evitá-los desde o primeiro farol

Um serviço de restauração custa em média entre R$150 e R$500 o par. Atendendo apenas nos finais de semana, os cenários vão de R$1.200 a mais de R$4.000 por mês.

Formato: PDF, 35 páginas, acesso imediato após a compra. Leia no celular ou no computador, quantas vezes quiser.
```

---

## 3. Categoria

Principal: **Empreendedorismo / Negócios**
Alternativa, se houver: **Automotivo** ou **Profissionalizante**

---

## 4. Imagens

| Arquivo | Onde usar |
|---|---|
| `capa-1024x1536.jpg` | Capa principal do produto (formato original do ebook) |
| `capa-quadrada-1080.jpg` | Thumbnail quadrado, caso a Kiwify peça 1:1 |

Se a plataforma reclamar do tamanho, ambas já estão otimizadas (350 KB e 192 KB).

---

## 5. Arquivo do produto

**Arquivo:** `renda_extra_com_farois.pdf` — 35 páginas, 2,4 MB
Bem abaixo do limite de 100 MB por arquivo.

**Estrutura sugerida na área de membros:**

| Módulo | Conteúdo | Liberação |
|---|---|---|
| Ebook completo | `renda_extra_com_farois.pdf` | Imediata |

Um módulo só já resolve. Se quiser dar mais percepção de valor, dá para separar em dois: "Ebook completo" + "Checklist do primeiro final de semana" (um PDF de 1 página com os passos do capítulo final — posso montar se quiser).

---

## 6. Preço

O ebook argumenta, no capítulo 9, que cobrar barato demais faz o cliente associar o serviço a baixa qualidade. Isso vale para o próprio ebook.

Faixa recomendada: **R$37 a R$47**, com ancoragem de preço "de/por".

| Preço | Taxa Kiwify aprox.* | Você recebe |
|---|---|---|
| R$ 27,90 | ~R$ 5,00 | ~R$ 22,90 |
| R$ 37,00 | ~R$ 5,82 | ~R$ 31,18 |
| R$ 47,00 | ~R$ 6,71 | ~R$ 40,29 |

\* Base de 8,99% + R$2,49 por venda. **Confirme a taxa atual no seu painel** — ela varia conforme o plano e pode ter mudado.

**Sugestão de ancoragem no checkout:**
```
De R$ 97,00 por R$ 37,00
```

Justificativa que você pode usar na página: o ebook ensina a cobrar R$150 por serviço. O primeiro cliente paga o investimento quatro vezes.

⚠️ Se mudar o preço, atualize em **quatro** lugares:
1. Kiwify
2. O texto "37,90" no `index.html` (aparece 3 vezes: herói, card de preço e barra fixa do celular)
3. `const PRICE_VALUE` no final do `index.html` (valor enviado ao Pixel)
4. `"price": "37.90"` no bloco JSON-LD do `index.html`

---

## 7. Garantia

```
7 dias
```
É o mínimo exigido pelo Código de Defesa do Consumidor para compra online. A página de vendas já informa isso.

---

## 8. Página de obrigado personalizada

```
https://rendaextracomfarois.com.br/obrigado.html
```

**Decisão importante antes de configurar:**

A página de obrigado tem um botão de download (`__LINK_DOWNLOAD__`). Você tem dois caminhos:

**Opção A — Área de membros da Kiwify (recomendado)**
O botão aponta para a área de membros. O comprador faz login e baixa de lá.
- ✅ Protege o arquivo: link não circula solto no WhatsApp
- ✅ Você vê quem acessou
- ❌ Um passo a mais para o comprador

**Opção B — Link direto do PDF**
O botão aponta para o arquivo hospedado (Drive, seu domínio, etc.).
- ✅ Download em um clique
- ❌ Qualquer pessoa com o link baixa de graça — e esse link vaza rápido

Para um produto de ticket baixo com público que compartilha muito por WhatsApp, a **Opção A** compensa o atrito.

---

## 9. E-mail de suporte

Preencha em dois lugares: no cadastro da Kiwify e no `obrigado.html` (substitua `__EMAIL_SUPORTE__`, aparece 2 vezes).

Se ainda não tem um e-mail do domínio, `contato@rendaextracomfarois.com.br` passa mais credibilidade que um Gmail pessoal.

---

## 10. Formas de pagamento

Ative todas:

- **Pix** — costuma ser a maior fatia em ticket baixo, e cai na hora
- **Cartão de crédito** — com parcelamento em até 12x
- **Boleto** — ative, mas espere conversão baixa (o comprador esfria antes de pagar)

---

## 11. Order bump (oferta no checkout)

Vale ativar depois que o produto principal estiver vendendo. Ideias que combinam com o conteúdo:

| Oferta | Preço sugerido | Por que funciona |
|---|---|---|
| Pacote de artes prontas para post de antes/depois | R$ 17 | Resolve o capítulo 05 na prática — e é a sua especialidade |
| Modelos de mensagem para WhatsApp e grupos | R$ 12 | Complementa direto os capítulos 06 e 07 |
| Planilha de controle de clientes e ganhos | R$ 9 | Baixo esforço, alta percepção de organização |

Order bump bem escolhido costuma elevar o ticket médio sem custo de tráfego adicional.

---

## 12. Afiliados

Comissão sugerida: **50%**

Ticket baixo só atrai afiliado com comissão alta. Como o custo marginal do PDF é zero, 50% de algo é melhor que 100% de nada. Ative depois de validar que a página converte — afiliado que manda tráfego para página ruim desiste e não volta.

---

## 13. Depois de criar o produto

1. Copie o **link do checkout** que a Kiwify gerar
2. No `index.html`, substitua `href="#"` do botão "Quero garantir meu acesso" por esse link
3. Faça o mesmo com os outros botões que levam ao checkout, se quiser pular a rolagem até a seção de preço
4. Suba a alteração no GitHub
5. Faça **uma compra de teste** — confira: e-mail chegou, página de obrigado abriu, download funcionou

---

## Pendências que só você resolve

- [ ] Definir o preço final
- [ ] Criar o e-mail de suporte
- [ ] Escolher entre Opção A e B do download
- [ ] Colar o link do checkout no `index.html`
- [ ] Colar o link de download no `obrigado.html`
- [ ] Compra de teste antes de divulgar
