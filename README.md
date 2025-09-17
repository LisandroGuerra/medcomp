# medcomp
Comparador de preços de medicamentos - Projeto mentoria Django

## Quais sites serão utilizados para obter os dados?
### Scraping/API privada de farmácias para capturar preço real.
### MED/ANVISA para validar preço máximo permitido.

## Coletar dados das últimas compras do usuário?
### Compartilharia por texto ou por coleta da NF?

Etapas:
1) Coletar base oficial de preço máximo MED/ANVISA
2) Coletar em 2 ou mais farmácias ou marketplaces (Geolocalização)
3) Armazenamento de forma estruturada dados básicos necessários
4) Comparação de preços (LLM?)
5) Disponibilizar API de busca de medicamentos, filtros


TODO:
Criar as Issues conforme whatsapp
StartProject/Log/Sentry/CI-CD

As farmácias e drogarias, assim como laboratórios, distribuidores e importadores, não podem cobrar pelos medicamentos preço acima do permitido pela CMED. A lista de preços máximos permitidos para a venda de medicamentos é disponibilizada para consulta dos consumidores e é atualizada mensalmente.

O Preço Máximo ao Consumidor (PMC) é o preço-teto autorizado para o comércio varejista de medicamentos, ou seja, farmácias e drogarias. Já o Preço Máximo de Venda ao Governo (PMVG) é o preço-teto para vendas de medicamentos constantes do rol anexo ao Resolução CTE-CMED Nº 6, de 27 de maio de 2021, ou para atender ordem judicial e corresponde ao resultado da aplicação de um desconto mínimo obrigatório em relação ao Preço Fábrica (PF), que é o teto de preço pelo qual um laboratório ou distribuidor pode comercializar um medicamento no mercado brasileiro.

