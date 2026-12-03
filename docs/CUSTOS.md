# Quanto custa lançar o Glammi

Levantamento feito em 03/12/2026. Câmbio usado: **US$ 1 = R$ 6,00**. A cotação mais recente encontrada foi R$ 5,99, em 23/11/2026.

Legenda:
- ✅ = preço oficial conferido
- ≈ = estimativa (confira antes de fechar)

O desenvolvimento do app e da API não entra na conta: já está pronto no repositório.

---

## Resumo

| Cenário | Custo inicial (uma vez) | Por mês | **1º ano** |
|---|---|---|---|
| **Enxuto**: pessoa física, infra pequena, sem advogado | ~R$ 1.200 | ~R$ 560 | **~R$ 8 mil** |
| **Recomendado**: CNPJ, termos revisados, infra de produção | ~R$ 5.200 | ~R$ 1.900 | **~R$ 28 mil** |
| Recomendado + marketing de lançamento | ~R$ 10–15 mil | ~R$ 3.000–5.000 | **~R$ 45–75 mil** |

**O que mais pesa:** a infraestrutura da AWS, entre 55% e 65% do custo mensal. Logo depois vêm o contador e o advogado.

**O que não custa nada:** o push (Expo), o Pix (comprovante manual, sem gateway) e a comissão das lojas, porque o app não vende nada dentro dele.

---

## 1. Custos de uma vez só (ou anuais)

| Item | Valor | Em R$ | Observação |
|---|---|---|---|
| Conta Google Play ✅ | US$ 25, uma vez | R$ 150 | Por conta, não por app |
| Apple Developer Program ✅ | US$ 99 **por ano** | R$ 594/ano | Sem ela, não há App Store nem TestFlight |
| Domínio `glammi.com.br` ≈ | ~R$ 40/ano | R$ 40/ano | registro.br |
| Marca no INPI ✅ (pedido) | R$ 880 por classe, ou R$ 440 com desconto (ME/EPP/MEI/pessoa física) | R$ 440–1.760 | Recomendado: classes 42 (software) e 44 (beleza). A taxa de concessão, paga só se a marca for aprovada, vem depois: ≈ R$ 300–750 por classe (não confirmada na tabela nova) |
| Revisão jurídica dos termos e da privacidade (LGPD) ≈ | — | R$ 1.500–5.000 | Os textos já estão no app (`npm run legal:gen`). O advogado revisa e ajusta os dados da empresa |
| Abertura de empresa (ME, Simples Nacional) ≈ | — | R$ 0–1.000 | Muitos contadores online abrem de graça com plano mensal. **MEI não serve** para desenvolvimento de software |
| Ícone/arte das lojas e prints ≈ | — | R$ 0–3.000 | Opcional: a marca da Bruna já existe |

## 2. Custos mensais

| Item | Enxuto | Recomendado | Observação |
|---|---|---|---|
| **AWS: produção** ≈ | US$ 85 (R$ 510) | US$ 200 (R$ 1.200) | Enxuto: o tamanho do staging usado como produção (1 cópia da API, banco micro). Recomendado: o `prod.tfvars` (2 cópias de 1 vCPU/2 GB, banco `db.t4g.small`, proteção contra exclusão) |
| AWS: staging ≈ | — | ~US$ 30 (R$ 180) | Ligado só quando for testar (veja "Desligar para economizar" em [AWS.md](AWS.md)) |
| Expo EAS (builds) ✅ | US$ 0 | US$ 19 (R$ 114) | O plano grátis tem builds limitados e em fila lenta. O Starter dá prioridade e US$ 45 de crédito de build |
| E-mail `@glammi.com.br` ✅ | R$ 0 | R$ 49 | Grátis: redirecionamento de e-mail (ex.: Cloudflare) para o seu Gmail. Pago: Google Workspace Starter, 1 usuário, com `contato@` e `privacidade@` como apelidos (R$ 40,90 no plano anual) |
| Monitoramento de erros (Sentry) ✅ | US$ 0 | US$ 0 | O plano Developer é grátis (5 mil erros/mês). O Team custa US$ 26–29 quando houver equipe |
| Contador ≈ | — | R$ 150–400 | Só com CNPJ |
| **Código de login (OTP)** | ~R$ 50 | ~R$ 100 | Varia com o uso (veja o item 3) |
| **Total/mês** | **~R$ 560** | **~R$ 1.900** | |

## 3. Custos que crescem com o uso

### Código de login (falta escolher: SMS ou WhatsApp)

O código só é pedido no cadastro e quando a pessoa sai e entra de novo; o app renova a sessão sozinho. Estimativa de 1,5 código por usuário ativo por mês:

| Usuários ativos | WhatsApp (autenticação) ✅ ~R$ 0,035–0,19 | SMS (Twilio Verify) ✅ ~US$ 0,11 ≈ R$ 0,66 |
|---|---|---|
| 1.000 | R$ 50–285 | R$ 990 |
| 10.000 | R$ 525–2.850 | R$ 9.900 |

**Recomendação: WhatsApp**, com SMS só como reserva. Sai de 3 a 20 vezes mais barato, e o público já usa o WhatsApp. A faixa larga do WhatsApp acontece porque as fontes divergem: a Meta mudou a cobrança em 2025.

### AWS conforme o app cresce ≈

| Fase | Por mês |
|---|---|
| Até ~5 mil usuários | US$ 150–250, a produção recomendada aguenta |
| 5 a 50 mil usuários | US$ 300–700: banco maior, mais cópias da API, mais tráfego de fotos |

O alerta de orçamento já está configurado no Terraform (`monthly_budget_usd`).

### Pix e lojas

- **Pix:** hoje a cliente paga o sinal direto na chave da profissional e envia o comprovante, então **o Glammi não paga taxa**. Se no futuro houver Pix automático (Mercado Pago, Asaas, Efí…), o custo fica em ~0,99% por transação ou ~R$ 0,50–2,00 por Pix, conforme o provedor.
- **Comissão das lojas:** é zero enquanto o app não cobrar nada dentro dele. Se um dia houver assinatura para profissionais, cobrada pelo app, Apple e Google ficam com 15% (programa para pequenas empresas).

---

## 4. Contas do 1º ano

**Enxuto**
- Inicial: 150 (Play) + 594 (Apple) + 40 (domínio) + 440 (INPI, 1 classe) = **R$ 1.224**
- Mensal: 510 (AWS) + 50 (OTP) = **R$ 560** × 12 = R$ 6.720
- **Total: ~R$ 7.950**
- Riscos: termos sem revisão de advogado e a profissional como responsável pelos dados (LGPD) em nome próprio. Sem redundância: se a API cair, o app fica fora do ar até ela voltar.

**Recomendado**
- Inicial: 150 + 594 + 40 + 880 (INPI, 2 classes) + 3.000 (advogado) + 500 (empresa) = **R$ 5.164**
- Mensal: 1.200 + 180 (AWS) + 114 (EAS) + 49 (e-mail) + 250 (contador) + 100 (OTP) = **R$ 1.893** × 12 = R$ 22.716
- **Total: ~R$ 27.900**
- Mais tarde: concessão do INPI (≈ R$ 600–1.500).

**Marketing (opcional)**
- Anúncios no Instagram/TikTok: R$ 1.000–3.000/mês.
- Fotos/vídeos: R$ 2.000–5.000.
- Indicação de profissionais (ex.: 1º mês grátis): sem custo direto.

## 5. Como gastar menos no começo

1. **Créditos da AWS:** o AWS Activate dá de US$ 1 mil a 5 mil para startups e pode cobrir os primeiros meses de infraestrutura.
2. **Lançar só com produção:** apagar o staging (`terraform destroy`) e testar num ambiente local. Economiza ~R$ 180/mês.
3. **us-east-1 em vez de São Paulo:** cerca de 30% mais barato, com mais latência (~120 ms).
4. **Apple por último:** publicar primeiro no Android (US$ 25) para validar e pagar os US$ 99 quando for para o iPhone.

## Fontes

- Apple Developer Program: https://developer.apple.com/br/support/enrollment/
- Google Play Console: https://support.google.com/googleplay/android-developer/answer/6112435
- Expo EAS: https://expo.dev/pricing
- WhatsApp (autenticação, Brasil): https://www.flowcall.co/blog/whatsapp-business-api-pricing e https://vectalk.com.br/blog/en/whatsapp-api-pricing-brazil/
- Twilio SMS e Verify: https://www.twilio.com/en-us/sms/pricing/br e https://www.twilio.com/en-us/verify/pricing
- Domínio .com.br: https://www.locaweb.com.br/blog/produtos/registro-de-dominio/registro-de-dominio-importancia-para-empresas/
- INPI, tabela de 20/12/2025: https://www.gov.br/inpi/pt-br/servicos/custos-e-pagamento/NovaTabeladeRetribuiesINPI_MARCAS_Final_20_dez_25.pdf
- Google Workspace: https://workspace.google.com/pricing?hl=pt-br
- Sentry: https://sentry.io/pricing/
- Câmbio: https://economicnewsbrasil.com.br/2026/11/23/cotacao-do-dolar-hoje-real-dxy/
- AWS: as estimativas vêm da infra do `infra/terraform`. Confira na https://calculator.aws
