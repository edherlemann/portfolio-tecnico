# WordPress, WooCommerce e desenvolvimento de plugins

Plugins, temas, comércio eletrônico, pagamentos, fretes, automação comercial e administração de sites WordPress.

[Voltar ao portfólio](../README.md) · [Contato profissional](../README.md#contato-profissional)

## Índice de projetos

- [EdHerlemann Course Sync for Moodle](#course-sync)
- [Woo Moodle Integration PRO](#woo-moodle-pro)
- [Pix Gateway / Pix Direto](#pix-gateway)
- [Administrador Master](#administrador-master)
- [Edherlemann Multi Shipping](#multi-shipping)
- [WooCommerce Premium Layout](#premium-layout)
- [Recovery — recuperação de carrinhos](#recovery)
- [Edherlemann Billing CRM](#billing-crm)
- [Plugin Hub Client](#plugin-hub-client)
- [PWA para WordPress](#pwa)
- [Shopee Affiliate](#shopee-affiliate)

<a id="course-sync"></a>

## EdHerlemann Course Sync for Moodle

Plugin publicado no diretório oficial WordPress.org para integração WooCommerce–Moodle.

**Escopo técnico e funcionalidades:** Sincronização entre comércio eletrônico e ambiente educacional, associação de produtos a cursos e fluxos de cadastro e matrícula.

**Tecnologias e competências:** WordPress · WooCommerce · PHP · Moodle Web Services.

**Situação ou referência:** Publicado: [página oficial do plugin](https://wordpress.org/plugins/edherlemann-course-sync-for-moodle/).

---

<a id="woo-moodle-pro"></a>

## Woo Moodle Integration PRO

Solução de integração comercial e educacional.

**Escopo técnico e funcionalidades:** Vinculação de produtos e cursos, matrícula automatizada, criação de usuários, comunicação e gestão da integração.

**Tecnologias e competências:** WooCommerce · PHP · REST · Moodle.

---

<a id="pix-gateway"></a>

## Pix Gateway / Pix Direto

Soluções de pagamento PIX para WooCommerce.

**Escopo técnico e funcionalidades:** QR Code, código copia e cola, comunicação via WhatsApp e regras de desconto PIX no checkout, conforme a solução.

**Tecnologias e competências:** WooCommerce · PHP · PIX · checkout.

---

<a id="administrador-master"></a>

## Administrador Master

Projeto de administração e controle de acesso WordPress.

**Escopo técnico e funcionalidades:** Organização de permissões e simplificação de interfaces administrativas conforme perfis de acesso.

**Tecnologias e competências:** WordPress · PHP · roles e capabilities.

---

<a id="multi-shipping"></a>

## Edherlemann Multi Shipping

Plugin para gestão de modalidades de frete e prazos.

**Escopo técnico e funcionalidades:** Configuração de regras de entrega, diferentes origens ou vendedores e mensagens de prazo no checkout, incluindo frete grátis.

**Tecnologias e competências:** WooCommerce · PHP · shipping API.

---

<a id="premium-layout"></a>

## WooCommerce Premium Layout

Projeto de personalização da experiência de compra.

**Escopo técnico e funcionalidades:** Interfaces de produtos, carrinho e checkout, incluindo elementos de vídeo, PIX e redes sociais.

**Tecnologias e competências:** WooCommerce · HTML · CSS · JavaScript · PHP.

---

<a id="recovery"></a>

## Recovery — recuperação de carrinhos

Solução voltada ao acompanhamento de compras não concluídas.

**Escopo técnico e funcionalidades:** Organização de informações de carrinhos e pagamentos pendentes e fluxos de recuperação comercial.

**Tecnologias e competências:** WooCommerce · PHP · MySQL · notificações.

---

<a id="billing-crm"></a>

## Edherlemann Billing CRM

Sistema de gestão de contratos e cobranças recorrentes.

**Escopo técnico e funcionalidades:** Cadastro de clientes e contratos, registro de recebimentos, regras de desconto, notificações e controles administrativos; evolução de relatórios e recibos.

**Tecnologias e competências:** WordPress · PHP · MySQL · PIX · automação.

**Situação ou referência:** Piloto implementado e em evolução.

---

<a id="plugin-hub-client"></a>

## Plugin Hub Client

Componente cliente para gestão de extensões.

**Escopo técnico e funcionalidades:** Escopo de comunicação com hub de distribuição, licenciamento, atualização e suporte de plugins.

**Tecnologias e competências:** WordPress · PHP · REST API.

---

<a id="pwa"></a>

## PWA para WordPress

Recursos para transformar sites em experiências web instaláveis.

**Escopo técnico e funcionalidades:** Manifesto, experiência de instalação, identidade visual, splash e adaptação de navegação em dispositivos móveis.

**Tecnologias e competências:** WordPress · JavaScript · Web App Manifest · PWA.

---

<a id="shopee-affiliate"></a>

## Shopee Affiliate

Projeto de apoio à curadoria e publicação de produtos afiliados.

**Escopo técnico e funcionalidades:** Organização de dados de produtos e fluxos editoriais para comércio de afiliados.

**Tecnologias e competências:** WordPress · PHP · integrações de catálogo.

**Situação ou referência:** Projeto catalogado; estágio atual não confirmado.


---

## Demonstrações e informações

Os itens representam projetos e competências em diferentes estágios. Quando não indicado, o estágio individual não foi validado para este catálogo; não se presume publicação ou conclusão integral. Detalhes de implementação, códigos privados e informações de clientes não são divulgados. Diagramas e descrições são conceituais.

[Contato, propostas e demonstrações](../README.md#contato-profissional)

## Visão conceitual da integração educacional

```mermaid
flowchart LR
 A[WooCommerce] --> B[Camada de integração]
 B --> C[Moodle Web Services]
 C --> D[Matrículas e cursos]
```
