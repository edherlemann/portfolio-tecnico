# Sistemas imobiliários, CRM e integrações de portais

Desenvolvimento de sistemas de gestão imobiliária, catálogos, integrações XML, APIs, webhooks e interfaces de atendimento.

[Voltar ao portfólio](../README.md) · [Contato profissional](../README.md#contato-profissional)

## Índice de projetos

- [Edimobi / Horizonte](#edimobi)
- [Imóveis Core](#imoveis-core)
- [Property Enhancer](#property-enhancer)
- [Property Connect](#property-connect)
- [Integração Órulo](#orulo)
- [Integrações de portais imobiliários](#portais-imobiliarios)
- [Portal imobiliário gratuito e classificados](#portal-classificados)

<a id="edimobi"></a>

## Edimobi / Horizonte

Ecossistema de portal e CRM imobiliário.

**Escopo técnico e funcionalidades:** Gestão de imóveis, leads, negócios, agenda, corretores, permissões, relatórios e integrações de divulgação; interfaces públicas e administrativas.

**Tecnologias e competências:** PHP · WordPress · MySQL · REST · XML · webhooks.

**Situação ou referência:** Solução em evolução.

---

<a id="imoveis-core"></a>

## Imóveis Core

Projeto de núcleo funcional para gestão de imóveis.

**Escopo técnico e funcionalidades:** Organização dos dados de propriedades, atributos, interfaces e componentes de catálogo.

**Tecnologias e competências:** PHP · WordPress · MySQL.

---

<a id="property-enhancer"></a>

## Property Enhancer

Ferramenta de apoio à migração e adaptação de catálogos imobiliários.

**Escopo técnico e funcionalidades:** Mapeamento de dados de imóveis, características e imagens entre estruturas de sistemas.

**Tecnologias e competências:** PHP · WordPress · MySQL · importação de dados.

---

<a id="property-connect"></a>

## Property Connect

Projeto de integração de catálogos com canais de divulgação.

**Escopo técnico e funcionalidades:** Organização de sincronização, publicação e atualização de anúncios; tratamento de divergências de catálogo.

**Tecnologias e competências:** PHP · XML · APIs · webhooks.

---

<a id="orulo"></a>

## Integração Órulo

Projeto de integração com catálogo imobiliário externo.

**Escopo técnico e funcionalidades:** Mapeamento e sincronização de informações imobiliárias para fluxos de publicação e gestão.

**Tecnologias e competências:** PHP · APIs · integração de dados.

**Situação ou referência:** Projeto catalogado; estágio atual não confirmado.

---

<a id="portais-imobiliarios"></a>

## Integrações de portais imobiliários

Frente de engenharia de integração do ecossistema Edimobi.

**Escopo técnico e funcionalidades:** Feeds XML, publicação e atualização de anúncios, sincronização de catálogo e tratamento de exclusões; protocolos e escopos variam por canal.

**Tecnologias e competências:** XML · VRSync · APIs · webhooks · PHP.

**Situação ou referência:** Integrações em diferentes estágios de implementação.

---

<a id="portal-classificados"></a>

## Portal imobiliário gratuito e classificados

Conceito de produto para divulgação de imóveis e serviços especializados.

**Escopo técnico e funcionalidades:** Proposta de anúncios de proprietários e compradores, classificados de prestadores e páginas de bairros e edifícios voltadas à descoberta orgânica.

**Tecnologias e competências:** PHP · arquitetura de produto · SEO local · CRM.

**Situação ou referência:** Projeto em concepção; não apresentado como produto concluído.


---

## Demonstrações e informações

Os itens representam projetos e competências em diferentes estágios. Quando não indicado, o estágio individual não foi validado para este catálogo; não se presume publicação ou conclusão integral. Detalhes de implementação, códigos privados e informações de clientes não são divulgados. Diagramas e descrições são conceituais.

[Contato, propostas e demonstrações](../README.md#contato-profissional)

## Visão conceitual do ecossistema imobiliário

```mermaid
flowchart LR
 A[Catálogo de imóveis] --> B[Portal]
 A --> C[Integrações e feeds]
 B --> D[Leads]
 D --> E[CRM e negócios]
```
