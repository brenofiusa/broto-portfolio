# Broto

![Breno Fiusa Lopes — IA, automação e software](assets/portfolio-identity.png)


Estudo de caso técnico. [Português](README.md) · [English](README.en.md)

Projeto comercial desenvolvido com apoio de IA. Este repositório apresenta um recorte público, sem a implementação comercial.

## Problema

Organizar a consulta a alimentos, receitas e registros alimentares em uma experiência acessível em diferentes idiomas e dispositivos.

## Solução e objetivos

Aplicativo em React Native, Expo e TypeScript, com recursos de catálogo, busca, planejamento e acompanhamento alimentar. O projeto também inclui PWA, serviços com Supabase/PostgreSQL e componentes de integração com Stripe e Cloudflare.

Tecnologias: TypeScript, React Native, Expo, Supabase, PostgreSQL, Stripe, Cloudflare, Jest, Playwright.

## Verificado em fontes ou artefatos

- Catálogos de alimentos e refeições, busca e favoritos.
- Planejamento, registros e histórico alimentar.
- Dicionários e tratamento de localidade para português, inglês, espanhol e francês.
- Camadas separadas para interface, domínio, estado e serviços.
- Implementações de autenticação, persistência, sincronização e controle de acesso.
- Código e testes de PWA, billing web e Worker Cloudflare.

## Arquitetura simplificada

![Arquitetura simplificada](docs/architecture-pt.svg)

O diagrama é uma visão conceitual de responsabilidades. Omite rotas internas, configurações operacionais e regras proprietárias.

## Desafio técnico

Manter idioma, estado e permissões coerentes entre interfaces e serviços, distinguindo testes com fixtures de homologação real.

## Aprendizados em evolução

Internacionalização, organização de interfaces e serviços, contratos de API, persistência e interpretação de testes.

Meu papel é de estudante na organização e no desenvolvimento de projetos com assistência de IA. O estudo não comprova domínio independente nem autoria exclusiva de todo o código.

## Estado atual e limites

Em desenvolvimento e homologação. Há implementação mobile/web e registros históricos de testes locais e de integrações. O código mais recente inclui modo comercial privado; isso não comprova disponibilidade pública, cobrança validada ou publicação nas lojas.

A liberação comercial e os ciclos completos de pagamento não foram revalidados nesta auditoria. A prioridade documentada é PWA; a homologação Android integral foi encerrada sem conclusão por mudança de prioridade. Não se afirma validação clínica ou conformidade jurídica.

## Escopo da evidência

Revisado em 25 de novembro de 2026 com fontes locais, dependências, testes e documentação. Resultados históricos pertencem às versões originais. Não se alegam novas operações comerciais de API nem métricas de negócio. As verificações executadas na preparação deste portfólio estão em VALIDATION.md.

## Imagens e demonstração

Captura da Home em 22/11/2026, com Broto Chef e perfil fictício preparado por teste automatizado. Mostra a interface recente, sem afirmar disponibilidade pública do serviço.

![Broto](assets/broto-screen.png)

## Propriedade intelectual

Não inclui código comercial, credenciais, prompts internos, configuração produtiva, dados de clientes ou histórico Git original. Não há concessão de licença de código aberto para o produto. Exemplos genéricos de código foram omitidos por não comprovarem uma funcionalidade do produto.

[Breno Fiusa Lopes](https://github.com/brenofiusa123) · [LinkedIn](https://www.linkedin.com/in/breno-fiusa-lopes-1513762bb/)

[Estudo de caso interativo](https://brenofiusa123.github.io/cases/broto.html)
