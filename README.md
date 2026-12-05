# 🌱 Raízes da História — E-commerce de Plantas

> Plataforma web para um viveiro de plantas que reúne **loja virtual com pagamento Pix**, **encomendas personalizadas**, **hotel de plantas**, uma **wiki botânica com curiosidades históricas** e uma **área administrativa com gestão de estoque e controle financeiro**.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Java](https://img.shields.io/badge/Java-Spring%20Boot%203-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-React%20%2B%20TypeScript-000000?logo=nextdotjs&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-mobile--first-5A0FC8?logo=pwa&logoColor=white)

> 🔒 **Código-fonte em repositório privado.** Este repositório apresenta o projeto, a arquitetura e as decisões técnicas. O acesso ao código pode ser liberado mediante solicitação para processos seletivos.

---

## 📌 Sobre o projeto

O **Raízes da História** é um sistema completo para um negócio familiar (em que eu sou parte da família, inclusive) feito com muita consideração e carinho. O raízes da história é tocado por um grande amigo meu e por minha irmã, na cidade de Diadema-SP. Ele substitui processos manuais (pedidos por mensagem, controle de estoque em planilhas, reservas combinadas por telefone) por uma plataforma única, acessível pelo celular e instalável como aplicativo (PWA), facilitando os processos do negócio.
O sistema atende dois perfis:

- **Cliente:** navega pelo catálogo, compra com Pix, encomenda plantas específicas, reserva hospedagem para suas plantas e consulta a wiki.
- **Administrador:** gerencia catálogo, estoque, produção, disponibilidade do hotel, conteúdo da wiki e acompanha as finanças por dashboards.

Os requisitos funcionais foram decididos em reuniões com os clientes, o método de levantamento de requisitos utilizado foi o da entrevista, no formato funil (dedutivo). 
## ✨ Funcionalidades

### 🛒 Catálogo e vendas
- Catálogo com nome popular, preço e informações de cultivo (rega e sol).
- Busca e filtros por nome, tipo, necessidade de rega e incidência de sol.
- Carrinho interativo: adicionar, alterar quantidades e remover itens.
- Finalização do pedido com **QR Code Pix gerado na tela**.

### 📦 Encomendas personalizadas
- Formulário para encomendar plantas específicas, com tipo, nome e **imagem de referência anexada**.
- Geração automática do pedido formalizado e **envio ao administrador via WhatsApp ou e-mail**.

### 🏨 Hotel de plantas
- Calendário com a disponibilidade de hospedagem.
- Seleção de intervalo de datas com **cálculo automático do valor**.
- Confirmação da reserva com os dados do cliente.

### 📖 Wiki Raízes da História
- Artigos sobre plantas, curiosidades e suas relações com fatos históricos.
- Conteúdo editado pelo administrador e somente leitura para visitantes.

### 🔐 Área administrativa
- Autenticação e autorização com **Spring Security + JWT**.
- Gestão do catálogo, do estoque de materiais e da produção.
- **Módulo financeiro integrado:** vendas, encomendas pagas e receitas do hotel alimentam automaticamente o financeiro.
- **Dashboards** gerenciais e financeiros consolidados.

## 🏗️ Arquitetura

O back-end é um **monólito modular**, organizado por domínios de negócio isolados. Isso garante entrega rápida e simplicidade de deploy agora, e deixa o caminho aberto para extrair microsserviços no futuro, se a escala exigir.

```mermaid
flowchart LR
    U["📱 Cliente / Admin<br/>(PWA — Next.js)"] -->|HTTPS / REST + JWT| API

    subgraph API["Back-end — Spring Boot 3 (Monólito Modular)"]
        direction TB
        CAT[Catálogo & Carrinho]
        ENC[Encomendas]
        HOT[Hotel de Plantas]
        WIKI[Wiki]
        FIN[Financeiro & Dashboards]
        SEC[Segurança<br/>Spring Security + JWT]
    end

    CAT -->|vendas| FIN
    ENC -->|encomendas pagas| FIN
    HOT -->|receitas de hospedagem| FIN

    API --> DB[(PostgreSQL)]
    CAT -.-> PIX[Pix<br/>QR Code]
    ENC -.-> MSG[WhatsApp / E-mail]
```

### Decisões técnicas

| Decisão | Motivo |
| --- | --- |
| **Monólito modular** em vez de microsserviços | Menor complexidade operacional para um time pequeno, sem abrir mão do isolamento entre domínios (Catálogo, Encomendas, Hotel, Wiki e Financeiro). |
| **Validação de valores no back-end** | Preços e totais do Pix são sempre recalculados no servidor, evitando manipulação de valores pelo cliente. |
| **Spring Security + JWT** | Autenticação stateless para a área administrativa, adequada a um front-end separado (SPA/PWA). |
| **PWA mobile-first** | A maioria dos clientes acessa pelo celular; o app pode ser instalado na tela inicial e tem cache offline para catálogo e wiki. |
| **Otimização de imagens** | Validação de formato e tamanho (WebP, JPEG, PNG até 5 MB) e compressão para manter o carregamento rápido. |
| **Conformidade com a LGPD** | Dados pessoais de reservas e encomendas trafegam via HTTPS e são armazenados de forma segura. |

### Requisitos não funcionais
- Buscas e filtros com resposta em **menos de 2 segundos**.
- Compatível com as versões recentes de Chrome, Safari, Firefox e Edge.
- Interface acessível, com contraste adequado e feedback visual claro em cada ação.

## 🧰 Stack

| Camada | Tecnologias |
| --- | --- |
| Back-end | Java, Spring Boot 3, Spring Security (JWT), Spring Data JPA |
| Front-end | TypeScript, React, Next.js (PWA) |
| Banco de dados | PostgreSQL |
| Pagamentos | Pix (QR Code) |
| Notificações | WhatsApp e e-mail |
| Infraestrutura | A definir |

## 🗺️ Roadmap

O desenvolvimento é dividido em 5 etapas, com validação junto ao cliente ao final de cada uma.

- [X] **Etapa 1:** Catálogo, busca/filtros e carrinho com pagamento Pix (Completo)
- [X] **Etapa 2:** Encomendas com anexo de imagem e envio por WhatsApp/e-mail (Completo)
- [X] **Etapa 3:** Hotel de plantas (calendário, cálculo e reserva) (Back-end)
- [ ] **Etapa 4:** Wiki Raízes da História (consulta e gestão editorial)
- [X] **Etapa 5:** Área administrativa (estoque, produção, financeiro e dashboards) (Back-end)

## 📸 Screenshots

> *Seguem algumas fotos de telas já desenvolvidas, Catálogo, detalhe da planta, Carrinho e Encomendas.
> *Em breve: Carrinho com QR Code Pix, hotel de plantas e dashboards.*
<img width="1280" height="1839" alt="Catálogo@1x" src="https://github.com/user-attachments/assets/71343b1f-4687-4726-9889-02f34481fcc3" />

<img width="1280" height="1400" alt="Detalhe da planta@1x" src="https://github.com/user-attachments/assets/cc4b02d8-5fb1-4e5a-85b7-7bede9e82733" />

<img width="1280" height="760" alt="Carrinho, checkout e Pix@1x" src="https://github.com/user-attachments/assets/a4df9bb6-8ea9-47de-a0e2-7c34085873ed" />

<img width="1280" height="1521" alt="Encomendar uma planta@1x" src="https://github.com/user-attachments/assets/2189f508-2e8e-41dc-a340-183e2498df4e" />

<img width="1280" height="860" alt="Acompanhar encomenda@1x" src="https://github.com/user-attachments/assets/7c6c61a2-ba50-42af-8869-f6903f6d0f6e" />
## 👨‍💻 Autor

**Mateus Chaves Barbosa** — Desenvolvedor Back-end Java

[LinkedIn](https://www.linkedin.com/in/mateus-barbosa-37b2a5219) · [GitHub](https://github.com/MatthPhysics) · mateuschavesbarbosa@gmail.com
