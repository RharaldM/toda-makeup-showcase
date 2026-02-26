# Toda MakeUP

> E-commerce completo para cosméticos e produtos de beleza
>
> *Full-featured e-commerce platform for cosmetics and beauty products*

![Status](https://img.shields.io/badge/Status-Produção-brightgreen)
![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4)

[![Demo](https://img.shields.io/badge/Demo-toda--makeup.sinowavetech.com.br-blue?style=flat&logo=google-chrome&logoColor=white)](https://toda-makeup.sinowavetech.com.br/)

---

## Visão Geral | Overview

Toda MakeUP é uma plataforma de e-commerce completa construída do zero em PHP. Cobre todo o ciclo de compra — desde a navegação no catálogo com filtros avançados, passando pelo checkout com cálculo de frete em tempo real, até a gestão de pedidos e rastreamento de entrega.

A plataforma inclui programa de fidelidade, lista de desejos, avaliações de produtos com moderação, recuperação de carrinho abandonado e um painel administrativo completo com KPIs de negócio.

*Toda MakeUP is a complete e-commerce platform built from scratch in PHP. It handles the full purchasing lifecycle — from product browsing with advanced filters, through checkout with real-time shipping quotes, to order management and delivery tracking. The platform includes a loyalty program, wishlist system, product reviews with moderation, abandoned cart recovery, and a full admin panel with business KPIs.*

---

## Funcionalidades Principais | Key Features

**Experiência de Compra**
- Catálogo de produtos com filtros (categoria, faixa de preço, marca)
- Validação de estoque em tempo real no carrinho
- Lista de desejos com armazenamento persistente
- Avaliações e notas de produtos com moderação do admin
- Dark mode (detecta preferência do sistema automaticamente)
- PWA-ready, totalmente responsivo

**Checkout & Pagamentos**
- Sistema de cupons e descontos
- Cálculo de frete em tempo real via API Melhor Envio
- Geração automatizada de etiquetas de envio
- Múltiplos endereços por cliente

**Engajamento do Cliente**
- Programa de fidelidade com 3 níveis (Bronze, Prata, Ouro)
- Detecção e recuperação de carrinho abandonado
- Alertas de notificação de estoque (emails de produto disponível)
- Sistema de newsletter
- Notificações via WhatsApp (Evolution API)

**Painel Administrativo**
- Dashboard com KPIs em tempo real
- Gestão de pedidos com fluxo de status
- Gestão de produtos com variações (tamanho, cor)
- Gestão de clientes e métricas
- Alertas de estoque baixo
- Templates de email para todos os eventos do ciclo do pedido

**Sistema de Emails** (12+ templates)
- Boas-vindas, confirmação de pedido, pagamento aprovado
- Código de rastreio, confirmação de entrega
- Redefinição de senha, mensagens personalizadas
- Notificações admin (novos pedidos, estoque baixo)

---

## Arquitetura | Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Frontend Público                    │
│          (PHP Views + CSS/JS Vanilla)                │
│   Home, Catálogo, Carrinho, Checkout, Conta, Contato │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│                  Backend PHP                          │
│                                                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │  Services    │  │Repositories │  │   Views     │  │
│  │ (Lógica de  │  │  (Acesso a  │  │ (Templates  │  │
│  │  Negócio)   │  │   Dados)    │  │    PHP)     │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  │
│                                                      │
│  Services: Auth, Cart, Payment, Shipping, Email,     │
│  WhatsApp, Newsletter, Recommendations, Stock...     │
│                                                      │
│  Repositories: Product, Order, Customer, Category,   │
│  Coupon, Review, Wishlist, Loyalty, Notification...  │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│          Banco de Dados (MySQL / SQLite)              │
│              Conexão PDO Singleton                    │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│              Integrações Externas                     │
│  Melhor Envio (frete) | Evolution API (WhatsApp)     │
└─────────────────────────────────────────────────────┘
```

---

## Stack Tecnológica | Tech Stack

| Camada | Tecnologia |
|--------|-----------|
| **Backend** | PHP 8.1+ |
| **Banco de Dados** | MySQL 5.7+ (produção), SQLite (desenvolvimento) |
| **ORM** | PDO com Repository Pattern |
| **Autenticação** | JWT (implementação própria) |
| **Frete** | API Melhor Envio (cotações + etiquetas) |
| **Notificações** | WhatsApp (Evolution API), Email (SMTP) |
| **Testes** | Playwright (testes end-to-end) |
| **Frontend** | JavaScript Vanilla, CSS3 |
| **Design** | Responsivo, PWA-ready, Dark Mode |

---

## Números do Projeto | Project Stats

| Métrica | Valor |
|---------|-------|
| Total de arquivos | 455 |
| Services PHP | 15 |
| Repositories | 16 |
| Templates de email | 12+ |
| Views/Páginas | 25+ |
| Período de desenvolvimento | Out 2025 — Fev 2026 |

---

*Este é um repositório vitrine. O código-fonte está em um repositório privado.*

*This is a showcase repository. The source code is in a private repository.*
