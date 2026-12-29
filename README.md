# Dados abertos do Brasil — servidores MCP

Vitrine dos quatro projetos MCP de dados abertos brasileiros, publicada em https://gersonfreire.github.io/.

- [mcp-portal-transparencia](https://github.com/gersonfreire/mcp-portal-transparencia) — gastos federais (CGU)
- [preco-na-bomba-mcp](https://github.com/gersonfreire/preco-na-bomba-mcp) — preços de combustíveis e GLP (ANP)
- [escola-da-minha-cidade-mcp](https://github.com/gersonfreire/escola-da-minha-cidade-mcp) — escolas e IDEB (INEP)
- [siconfi-mcp](https://github.com/gersonfreire/siconfi-mcp) — finanças de estados e municípios (Tesouro Nacional)

Suporte: issues de cada repositório. Apoio voluntário: https://www.patreon.com/gersonamorim

## Contagem de acessos

A página está preparada para usar o GoatCounter, serviço gratuito para uso público razoável, sem cookies e sem identificar visitantes. A contagem só é ativada depois de preencher `codigoGoatCounter` em `index.html`; com o código vazio, nenhum script externo é carregado.

Para ativar:

1. Criar a conta em https://www.goatcounter.com/signup e escolher um código, por exemplo `gersonfreire`, se estiver disponível.
2. Informar somente esse código (nunca a senha) para preencher `codigoGoatCounter` em `index.html`.
3. Publicar o `index.html` atualizado na branch `main`.
4. Acessar a página publicada e conferir o painel em `https://CODIGO.goatcounter.com`, substituindo `CODIGO` pelo código escolhido. Bloqueadores de anúncios podem impedir a contagem da visita de teste.
5. Para não contar as próprias visitas naquele navegador, abrir a página com `#toggle-goatcounter` no fim do endereço uma vez.

A integração só roda em `gersonfreire.github.io`, respeita os sinais de “não rastrear” do navegador, não conta cliques, envia apenas o caminho `/`, reduz a origem da visita ao domínio de origem e remove parâmetros de consulta do endereço antes da contagem. O GoatCounter ainda produz estatísticas agregadas, como navegador, localização aproximada e largura da tela.
