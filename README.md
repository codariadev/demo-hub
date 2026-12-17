# Kit de demonstração CodariaDev — hub único

Respaldo visual real para prospecção: um hub estático com telas reais dos sistemas e links para as demonstrações navegáveis. Nada publicado ainda — aguardando aprovação do Lucas.

## O que tem aqui

- `index.html` — hub único (página estática, sem build). Seções: Codaria SaaS, cardápio digital, modelos de LP por setor, CodariaTickets.
- `assets/` — screenshots reais: telas do SaaS e do Tickets (as mesmas do portfólio) e previews desktop dos 6 templates de LP (estética, psicologia, doceria, buffet, restaurante, prestadores de serviço).
- `roteiro-apresentacao-5-minutos.md` — roteiro por tipo de negócio + objeções.

Transparência embutida na página: aviso de que demonstrações usam negócios/dados fictícios e o sistema é o real. Botão sem link configurado aparece como "Demonstração em preparação", nunca como link quebrado.

## Como trocar os links

No fim do `index.html`, objeto `LINKS`. Preencha as aspas vazias com a URL da demonstração:

- `saasDemo` — conta demo do Codaria SaaS (criar estabelecimento fictício completo antes)
- `cardapioDemo` — ex.: `https://SEU-DEPLOY.vercel.app/brasa-burger`
- `cardapioPainel` — ex.: `https://SEU-DEPLOY.vercel.app/login`
- `lpEstetica`, `lpPsicologia`, `lpDoceria`, `lpBuffet`, `lpRestaurante`, `lpPrestadores` — URL de cada modelo no deploy único de LPs

Já preenchidos: páginas de produto do portfólio e CodariaTickets ao vivo.

## Arquitetura recomendada: 3 deploys no total, não um por demo

1. **Hub** (esta pasta): estático puro. Um deploy.
2. **Cardápio digital**: já é multi-tenant por slug — um deploy serve todos os cardápios demo (`/brasa-burger`, `/acai-demo`, `/lanche-demo`...). Criar estabelecimentos fictícios novos é só cadastrar no banco/seed, sem deploy novo. Atenção: hoje o banco é `data/db.json`, que não persiste em serverless — para demo pública, migrar para Neon/Drizzle ou aceitar que edições do painel demo resetam (para demonstração, resetar é até bom).
3. **Modelos de LP**: um repositório `lp-demos` com os templates como rotas/subpastas (`/estetica`, `/psicologia`...) ou exports estáticos lado a lado. Um deploy serve os 6 modelos. Os templates já seguem a mesma base, então a conversão é mecânica.

Codaria SaaS e CodariaTickets já estão no ar — o hub só linka.

## Deploy único do hub na Vercel (quando aprovar)

Opção A — arrastar e soltar: vercel.com/new → importar esta pasta como projeto estático (framework preset "Other", sem build command, output = raiz).

Opção B — repositório: criar repo `codariadev/demos`, subir `index.html` + `assets/`, importar na Vercel uma vez. Depois, cada push atualiza sozinho.

Sugestão de endereço: `demos.codariadev.vercel.app` ou subdomínio próprio quando houver domínio. Um link só para mandar no WhatsApp e colocar na bio.

## Antes de publicar — checklist

- [ ] Criar conta demo do SaaS com barbearia fictícia completa (profissionais, serviços, horários, alguns agendamentos) e preencher `saasDemo`
- [ ] Subir cardápio demo e preencher `cardapioDemo`/`cardapioPainel`; trocar o WhatsApp do seed por um número seu de teste, para o pedido demo não cair em número fictício de terceiro
- [ ] Subir deploy único dos modelos de LP e preencher os 6 links `lp*`
- [ ] Conferir cada botão no celular, um por um
- [ ] Aprovação do Lucas para publicar
