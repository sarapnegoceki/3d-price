# 3D Price v5.0

**[Acessar o 3D Price online](https://sarapnegoceki.github.io/3d-price/)**

Site de precificação 3D responsivo, sem dependências externas e sem login.

## Como abrir

Extraia o ZIP e abra `index.html` em um navegador atual. Alternativamente, sirva a pasta em um servidor HTTP local ou hospedagem estática.

## Novidades

- Edite ou exclua peças já adicionadas ao orçamento.
- Identifique cliente e contato, configure desconto em reais, prazo de entrega e observações.
- Salve, abra, atualize e duplique orçamentos anteriores.
- Gere documento com logo da empresa, cliente, validade, subtotal, desconto, total, entrega e observações. Para gerar PDF, clique em "Gerar orçamento em PDF" e, na nova aba, em "Imprimir / salvar PDF"; selecione destino "Salvar como PDF".
- Edite materiais existentes com nome e valor por quilograma.
- Edite impressoras com consumo médio e opcionalmente custo de desgaste por hora individual.

## Regras importantes de cálculo

- Gasto de filamento e perdas/suportes são informados em gramas por unidade.
- Tempo em HH:MM; 02:30 corresponde a 2,5 h.
- Custos de cada item multiplicam pela quantidade. Custos opcionais de acabamento, embalagem, mão de obra e outras despesas são por unidade.
- Markup sobre custo não equivale a margem sobre venda.
- Taxas do Mercado Livre e da Shopee são **estimativas editáveis**, não tabelas oficiais garantidas. Verifique cada anúncio e atualize os parâmetros.
- Desconto em reais é aplicado ao orçamento inteiro e reduz o preço final, podendo reduzir o lucro.
- Não inclui impostos ou frete quando não configurados em despesas.

## Backup e privacidade

Dados são salvos no `localStorage` do navegador. Utilize "Exportar backup" para transferir informações. Apagar dados do navegador pode excluir os registros. Não há sincronização entre dispositivos.

## Validação

Sintaxe de JavaScript e integridade do pacote verificadas. Execução automatizada no navegador indisponível por restrição deste ambiente; teste manual recomendado antes do uso comercial.

## Identidade visual v5.1 e publicação

Logo selecionada: segunda proposta com camadas laranja, aplicada ao menu lateral (desktop), cabeçalho (mobile) e favicon. O upload da logo para **PDF de cada empresa** permanece independente.

Para testar online gratuitamente:
1. Entre em https://app.netlify.com/drop e faça login para manter controle dos deploys.
2. Extraia o ZIP. Arraste a **pasta `3d-price-online`**, com `index.html` na raiz, para o Netlify Drop.
3. Abra o endereço `*.netlify.app` que a plataforma fornecer e teste no celular.
4. Para atualizações, arraste a pasta novamente na área de deploys do mesmo site.

Atenção: as informações são armazenadas localmente em cada navegador, não sincronizam entre celular e PC. Use Exportar backup antes de migrar ou limpar o navegador. O site publicado é público; não cadastre dados reais sensíveis de clientes durante a fase de testes.
