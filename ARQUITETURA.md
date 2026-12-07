# Arquitetura — Raízes da História

E-commerce de plantas com loja e pagamento Pix, encomendas personalizadas, hotel de plantas e área administrativa. O repositório é um **monorepo**: o front-end fica em `web/` e o back-end em `api/`.

## Visão geral

```mermaid
flowchart TB
    visitante["Visitante<br/>(celular ou computador)"]
    admin["Administrador"]

    subgraph web["web/ — Next.js 16 · PWA"]
        paginas["Páginas públicas<br/>loja · encomendas · hotel"]
        bff["BFF<br/>JWT em cookie httpOnly"]
        areaAdmin["Área admin"]
    end

    subgraph api["api/ — Spring Boot 3.5 · monólito modular"]
        modulos["usuarios · catalogo · vendas · encomendas · hotel<br/>estoque · producao · financeiro · painel"]
        shared["shared<br/>erros · e-mail · arquivos · limites de acesso · validação"]
    end

    subgraph infra["Serviços externos"]
        pg[("PostgreSQL 16<br/>migrations Flyway")]
        smtp["SMTP<br/>(Mailpit em dev)"]
        psp["PSP Pix<br/>(mock em dev)"]
        arquivos["Armazenamento de arquivos<br/>área pública e privada"]
    end

    visitante --> paginas
    admin --> areaAdmin --> bff
    paginas -- "REST / JSON" --> modulos
    bff -- "REST / JSON + JWT" --> modulos
    modulos --> pg
    modulos --> smtp
    modulos <--> psp
    modulos --> arquivos
```

- **Front-end:** páginas públicas renderizadas no servidor (catálogo, detalhe) e interações no navegador (carrinho, Pix, reservas). A área admin passa por um BFF do próprio Next.js, que guarda o JWT em cookie `httpOnly`: o token nunca fica acessível ao JavaScript da página.
- **Back-end:** um único deployable dividido em módulos. Cada módulo tem uma API pública (raiz do pacote) e uma implementação interna (`internal/`) que os outros não podem importar. O teste `ModularityTests` (Spring Modulith) quebra o build se alguém violar essa fronteira.
- **Serviços externos atrás de interfaces:** `PixGateway`, `EmailService` e `ArmazenamentoImagemService`. Em desenvolvimento rodam com mock do Pix, Mailpit e disco local; em produção basta trocar a implementação.

## Módulos e eventos

```mermaid
flowchart LR
    subgraph negocio["Módulos que geram dinheiro"]
        vendas["vendas<br/>carrinho, checkout, Pix"]
        encomendas["encomendas<br/>pedido com foto, orçamento"]
        hotel["hotel<br/>calendário, reservas"]
        estoque["estoque<br/>insumos"]
    end

    catalogo["catalogo<br/>plantas e estoque de mudas"]
    producao["producao<br/>lotes de mudas"]
    usuarios["usuarios<br/>admins, clientes, JWT"]
    financeiro["financeiro<br/>livro-caixa"]
    painel["painel<br/>indicadores"]

    vendas -. "PedidoPagoEvent" .-> financeiro
    encomendas -. "EncomendaPagaEvent" .-> financeiro
    hotel -. "HospedagemPagaEvent" .-> financeiro
    estoque -. "CompraInsumoRegistradaEvent" .-> financeiro

    vendas -- "reserva e devolve estoque" --> catalogo
    producao -- "soma lotes ao estoque" --> catalogo
    vendas & encomendas & hotel -- "cria cliente" --> usuarios
    painel -- "lê totais" --> financeiro
```

Linhas tracejadas são **eventos de domínio**; linhas cheias são chamadas à API pública de outro módulo.

## Decisões principais

| Decisão | Por quê |
| :--- | :--- |
| Monólito modular em vez de microsserviços | Um desenvolvedor, deploy simples e transações locais; as fronteiras entre módulos já permitem extrair um serviço no futuro |
| Eventos para o financeiro | Vendas, encomendas, hotel e estoque não conhecem o financeiro; novos tipos de receita entram sem mexer nos módulos existentes |
| Lançamento na **mesma transação** do pagamento (listener síncrono) | Nunca existe algo pago sem receita no caixa: se o lançamento falhar, o pagamento é desfeito junto |
| Lock pessimista no checkout, nas reservas do hotel, nos insumos e na produção | Duas pessoas não compram a última muda nem reservam a última vaga ao mesmo tempo (coberto por testes de concorrência) |
| Preço e total sempre calculados no back-end | O cliente nunca envia valores; o Pix confirmado é conferido no PSP antes de marcar o pedido como pago |
| Schema só por migrations Flyway | Banco reproduzível do zero; o Hibernate apenas valida |
| Testes de integração com PostgreSQL real (Testcontainers) | O que passa nos testes é o que roda em produção, inclusive SQL específico do PostgreSQL |
