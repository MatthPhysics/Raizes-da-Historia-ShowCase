# Estrutura do back-end — Raízes da História

API REST do e-commerce de plantas **Raízes da História**: catálogo com pagamento Pix, encomendas personalizadas, hotel de plantas e área administrativa (estoque, produção, financeiro e painel).

**Stack:** Java 21 · Spring Boot 3.5 · Spring Modulith · Spring Security (JWT) · Spring Data JPA · PostgreSQL 16 · Flyway · JUnit 5 · Testcontainers

**Arquitetura:** monólito modular. Cada domínio é um pacote de primeiro nível com uma **API pública** (classes na raiz do pacote) e uma **implementação interna** (`internal/`), que nenhum outro módulo pode importar. Os módulos conversam por serviços públicos ou por **eventos de domínio**, e o teste `ModularityTests` (Spring Modulith) quebra o build se essa regra for violada.

---

## Módulos

| Módulo | Responsabilidade | O que expõe aos outros módulos |
| :--- | :--- | :--- |
| `usuarios` | Administradores, clientes, login e JWT | `AdministradorService`, `ClienteService` |
| `catalogo` | Tipos de planta, plantas, busca e estoque de mudas | `CatalogoService` (consulta, reserva e devolução de estoque) |
| `vendas` | Carrinho, checkout, pedidos e pagamento Pix | `PedidoPagoEvent`, `VendasService` |
| `encomendas` | Encomendas de plantas fora do catálogo, com envio por e-mail | `EncomendaPagaEvent`, `EncomendasService` |
| `hotel` | Calendário de vagas, simulação de preço e reservas | `HospedagemPagaEvent`, `HotelService` |
| `estoque` | Insumos (vasos, substratos, adubos) e movimentações | `EstoqueService`, `CompraInsumoRegistradaEvent` |
| `producao` | Lotes de mudas produzidas (alimentam o estoque do catálogo) | — |
| `financeiro` | Livro-caixa alimentado automaticamente pelos pagamentos | `FinanceiroService` |
| `painel` | Indicadores e dashboards (somente leitura) | — |
| `shared` | Infraestrutura comum: erros, e-mail, arquivos, limites de acesso, validações | Módulo aberto a todos |

---

## Árvore de arquivos

```text
api/
├── pom.xml                              # dependências e build (Maven)
├── mvnw · mvnw.cmd · .mvn/wrapper/      # Maven Wrapper: build sem instalar o Maven
├── docker-compose.yml                   # PostgreSQL 16 + Mailpit (SMTP de desenvolvimento)
├── README.md                            # como rodar o projeto
├── CLAUDE.md                            # regras de arquitetura e convenções do projeto
├── .gitignore
│
├── docs/
│   ├── etapas/                          # especificação de cada entrega
│   │   ├── etapa-1-catalogo.md
│   │   ├── etapa-2-encomendas.md
│   │   ├── etapa-3-hotel.md
│   │   └── etapa-5-gestao.md
│   ├── testes-manuais-swagger.md        # roteiro de demonstração pelo Swagger
│   ├── usuarios-ordem-criacao.md        # ordem em que cada módulo foi construído
│   ├── catalogo-ordem-criacao.md
│   ├── vendas-ordem-criacao.md
│   └── guia-estudo-catalogo.md          # guia de estudo do módulo de catálogo
│
└── src/
    ├── main/
    │   ├── java/br/com/raizesdahistoria/
    │   │   ├── RaizesDaHistoriaApplication.java
    │   │   │
    │   │   ├── shared/                                  # infraestrutura comum (módulo aberto)
    │   │   │   ├── package-info.java
    │   │   │   ├── config/
    │   │   │   │   ├── AsyncConfig.java                 # execução assíncrona (envio de e-mails)
    │   │   │   │   ├── ClockConfig.java                 # Clock injetável (datas testáveis)
    │   │   │   │   ├── CorsConfig.java
    │   │   │   │   └── OpenApiConfig.java               # Swagger / OpenAPI
    │   │   │   ├── email/
    │   │   │   │   ├── EmailService.java                # interface (provedor trocável)
    │   │   │   │   ├── SmtpEmailService.java            # implementação SMTP
    │   │   │   │   ├── RenderizadorEmail.java           # templates Thymeleaf
    │   │   │   │   ├── MensagemEmail.java · AnexoEmail.java
    │   │   │   │   ├── EmailProperties.java
    │   │   │   │   └── EnvioEmailException.java
    │   │   │   ├── exception/
    │   │   │   │   ├── GlobalExceptionHandler.java      # erros no padrão RFC 7807 (ProblemDetail)
    │   │   │   │   ├── ApiException.java                # base das exceções de negócio
    │   │   │   │   ├── RequisicaoInvalidaException.java          # 400
    │   │   │   │   ├── NaoAutorizadoException.java               # 401
    │   │   │   │   ├── RecursoNaoEncontradoException.java        # 404
    │   │   │   │   ├── ConflitoException.java                    # 409
    │   │   │   │   ├── TransicaoStatusInvalidaException.java     # 409
    │   │   │   │   ├── RegraNegocioException.java                # 422
    │   │   │   │   └── MuitasTentativasException.java            # 429
    │   │   │   ├── ratelimit/
    │   │   │   │   └── LimitadorPorChave.java           # limite de requisições por IP (janela deslizante)
    │   │   │   ├── storage/
    │   │   │   │   ├── ArmazenamentoImagemService.java  # interface (áreas pública e privada)
    │   │   │   │   ├── ArmazenamentoLocalImagemService.java
    │   │   │   │   ├── ValidadorImagem.java · TipoImagem.java   # tipo real pelo conteúdo (magic bytes)
    │   │   │   │   ├── ArquivoPrivado.java
    │   │   │   │   ├── ImagemInvalidaException.java     # 415
    │   │   │   │   └── ImagemMuitoGrandeException.java  # 413
    │   │   │   ├── util/
    │   │   │   │   ├── Mascaramento.java                # LGPD: CPF, e-mail e telefone nos logs
    │   │   │   │   └── PeriodoConsulta.java             # períodos de datas no fuso de São Paulo
    │   │   │   └── validation/
    │   │   │       ├── Cpf.java                         # anotação @Cpf
    │   │   │       └── CpfValidator.java
    │   │   │
    │   │   ├── usuarios/
    │   │   │   ├── package-info.java
    │   │   │   ├── AdministradorService.java · AdministradorDto.java    # API pública
    │   │   │   ├── ClienteService.java · ClienteDto.java · NovoCliente.java
    │   │   │   └── internal/
    │   │   │       ├── dominio/
    │   │   │       │   ├── Administrador.java · AdministradorRepository.java
    │   │   │       │   └── Cliente.java · ClienteRepository.java
    │   │   │       ├── security/
    │   │   │       │   ├── SecurityConfig.java          # regras de acesso (público × admin)
    │   │   │       │   ├── JwtConfig.java · JwtProperties.java · TokenService.java
    │   │   │       │   ├── AuthController.java · LoginService.java
    │   │   │       │   ├── LoginRateLimiter.java        # proteção contra força bruta
    │   │   │       │   ├── ProblemDetailSecurityHandler.java
    │   │   │       │   └── AdminInicialSeeder.java      # cria o primeiro admin a partir de variáveis de ambiente
    │   │   │       └── web/
    │   │   │           └── AdministradorController.java
    │   │   │
    │   │   ├── catalogo/
    │   │   │   ├── package-info.java
    │   │   │   ├── CatalogoService.java · PlantaResumo.java              # API pública
    │   │   │   ├── EstoqueInsuficienteException.java
    │   │   │   └── internal/
    │   │   │       ├── CatalogoConsultaService.java · CatalogoAdminService.java
    │   │   │       ├── PlantaNaoEncontradaException.java
    │   │   │       ├── dominio/
    │   │   │       │   ├── Planta.java · PlantaRepository.java
    │   │   │       │   ├── PlantaSpecifications.java    # filtros dinâmicos e busca sem acento
    │   │   │       │   ├── TipoPlanta.java · TipoPlantaRepository.java
    │   │   │       │   └── FrequenciaRega.java · ExposicaoSol.java
    │   │   │       └── web/
    │   │   │           ├── CatalogoPublicoController.java
    │   │   │           ├── CatalogoAdminController.java
    │   │   │           └── CatalogoDtos.java
    │   │   │
    │   │   ├── vendas/
    │   │   │   ├── package-info.java
    │   │   │   ├── VendasService.java · PlantaVendida.java               # API pública
    │   │   │   ├── PedidoPagoEvent.java                                  # evento consumido pelo financeiro
    │   │   │   └── internal/
    │   │   │       ├── pedido/
    │   │   │       │   ├── Pedido.java · ItemPedido.java · PedidoRepository.java
    │   │   │       │   ├── StatusPagamento.java · StatusEntrega.java
    │   │   │       │   ├── CarrinhoService.java         # validação do carrinho (preço sempre do servidor)
    │   │   │       │   ├── CheckoutService.java         # lock pessimista no estoque
    │   │   │       │   ├── PagamentoService.java        # confirmação idempotente do Pix
    │   │   │       │   ├── PedidoAdminService.java
    │   │   │       │   ├── ExpiracaoPedidosJob.java     # expira Pix não pagos e devolve o estoque
    │   │   │       │   └── ItensSolicitados.java · Dinheiro.java
    │   │   │       ├── pix/
    │   │   │       │   ├── PixGateway.java              # interface (PSP trocável)
    │   │   │       │   ├── MockPixGateway.java          # simulação para desenvolvimento
    │   │   │       │   ├── PspPixGateway.java           # integração com a API Pix do Bacen
    │   │   │       │   ├── BrCode.java · GeradorTxid.java · QrCodeService.java
    │   │   │       │   ├── PixProperties.java
    │   │   │       │   └── PspIndisponivelException.java
    │   │   │       └── web/
    │   │   │           ├── PedidoPublicoController.java
    │   │   │           ├── PedidoAdminController.java
    │   │   │           ├── WebhookPixController.java    # notificações do PSP
    │   │   │           ├── DevPixController.java        # simular pagamento (só no profile dev)
    │   │   │           └── VendasDtos.java · NomesPlantas.java
    │   │   │
    │   │   ├── encomendas/
    │   │   │   ├── package-info.java
    │   │   │   ├── EncomendasService.java                                # API pública
    │   │   │   ├── EncomendaPagaEvent.java                               # evento consumido pelo financeiro
    │   │   │   └── internal/
    │   │   │       ├── Encomenda.java · StatusEncomenda.java · EncomendaRepository.java
    │   │   │       ├── EncomendaService.java · EncomendasProperties.java
    │   │   │       ├── dto/
    │   │   │       │   ├── EncomendaRequest.java · OrcamentoRequest.java
    │   │   │       │   ├── EncomendaCriadaResponse.java · EncomendaPublicaResponse.java
    │   │   │       │   └── EncomendaAdminResponse.java · EncomendaResumoAdmin.java
    │   │   │       ├── notificacao/
    │   │   │       │   ├── EncomendaSolicitadaEvent.java · OrcamentoEnviadoEvent.java
    │   │   │       │   ├── NotificacaoEncomendaListener.java   # envio assíncrono após o commit
    │   │   │       │   └── NotificadorEncomenda.java · EmailsEncomenda.java
    │   │   │       └── web/
    │   │   │           ├── EncomendaController.java     # criação multipart (dados + foto)
    │   │   │           ├── EncomendaAdminController.java
    │   │   │           └── LimiteEncomendasPorIp.java · EncomendasWebConfig.java
    │   │   │
    │   │   ├── hotel/
    │   │   │   ├── package-info.java
    │   │   │   ├── HotelService.java                                     # API pública
    │   │   │   ├── HospedagemPagaEvent.java                              # evento consumido pelo financeiro
    │   │   │   └── internal/
    │   │   │       ├── HotelProperties.java · Periodos.java
    │   │   │       ├── configuracao/
    │   │   │       │   ├── ConfiguracaoHotel.java · ConfiguracaoHotelRepository.java
    │   │   │       │   └── ConfiguracaoHotelService.java
    │   │   │       ├── calendario/
    │   │   │       │   ├── CalendarioService.java       # vagas por dia e ocupação
    │   │   │       │   ├── OcupacaoConsultas.java       # SQL de ocupação com generate_series
    │   │   │       │   ├── BloqueioCalendario.java · BloqueioCalendarioRepository.java
    │   │   │       │   ├── ReservaAtiva.java
    │   │   │       │   └── BloqueioComReservasException.java
    │   │   │       ├── hospedagem/
    │   │   │       │   ├── Hospedagem.java · StatusHospedagem.java · HospedagemRepository.java
    │   │   │       │   ├── HospedagemService.java       # reserva com lock e regras de disponibilidade
    │   │   │       │   ├── CalculadoraHospedagem.java   # diárias × plantas × valor (classe pura)
    │   │   │       │   ├── ValidadorReserva.java · Motivo.java
    │   │   │       │   ├── ExpiracaoHospedagensJob.java # cancela reservas não pagas no prazo
    │   │   │       │   └── HospedagemIndisponivelException.java
    │   │   │       ├── dto/
    │   │   │       │   ├── HospedagemRequest.java · SimulacaoResponse.java
    │   │   │       │   ├── HospedagemCriadaResponse.java · HospedagemPublicaResponse.java
    │   │   │       │   ├── HospedagemAdminResponse.java · HospedagemResumoAdmin.java
    │   │   │       │   ├── ConfiguracaoHotelRequest.java · ConfiguracaoHotelResponse.java
    │   │   │       │   └── BloqueioRequest.java · BloqueioResponse.java
    │   │   │       ├── notificacao/
    │   │   │       │   ├── HospedagemSolicitadaEvent.java · HospedagemConfirmadaEvent.java
    │   │   │       │   ├── NotificacaoHospedagemListener.java
    │   │   │       │   └── NotificadorHospedagem.java · EmailsHospedagem.java
    │   │   │       └── web/
    │   │   │           ├── HotelController.java         # configuração, disponibilidade e simulação
    │   │   │           ├── HospedagemController.java    # criação e consulta pública
    │   │   │           ├── HotelAdminController.java · HospedagemAdminController.java
    │   │   │           └── LimiteReservasPorIp.java · HotelWebConfig.java
    │   │   │
    │   │   ├── estoque/
    │   │   │   ├── package-info.java
    │   │   │   ├── EstoqueService.java · InsumoResumo.java · InsumosAbaixoDoMinimo.java   # API pública
    │   │   │   ├── CompraInsumoRegistradaEvent.java                      # evento consumido pelo financeiro
    │   │   │   └── internal/
    │   │   │       ├── Insumo.java · UnidadeMedida.java
    │   │   │       ├── InsumoRepository.java · InsumoSpecifications.java
    │   │   │       ├── InsumoAdminService.java      # entradas, saídas e inventário com lock
    │   │   │       ├── InsumoNaoEncontradoException.java · SaldoInsuficienteException.java
    │   │   │       └── web/
    │   │   │           ├── InsumoAdminController.java
    │   │   │           └── InsumoDtos.java
    │   │   │
    │   │   ├── producao/
    │   │   │   ├── package-info.java
    │   │   │   └── internal/
    │   │   │       ├── RegistroProducao.java · RegistroProducaoRepository.java · LoteProducao.java
    │   │   │       ├── ProducaoService.java         # registra e estorna lotes no estoque do catálogo
    │   │   │       ├── EstoqueJaComprometidoException.java
    │   │   │       └── web/
    │   │   │           └── ProducaoAdminController.java
    │   │   │
    │   │   ├── financeiro/
    │   │   │   ├── package-info.java
    │   │   │   ├── FinanceiroService.java · ResumoFinanceiro.java        # API pública
    │   │   │   ├── PontoSerie.java · Agrupamento.java
    │   │   │   └── internal/
    │   │   │       ├── MovimentacaoFinanceira.java · MovimentacaoRepository.java
    │   │   │       ├── TipoMovimentacao.java · OrigemMovimentacao.java
    │   │   │       ├── LancamentosAutomaticos.java  # listeners síncronos dos eventos de pagamento
    │   │   │       ├── LivroCaixa.java              # lançamento idempotente na mesma transação do pagamento
    │   │   │       ├── LivroCaixaAdminService.java · ConsultasFinanceiras.java
    │   │   │       ├── MovimentacaoSpecifications.java · Descricoes.java
    │   │   │       ├── LancamentoAutomaticoException.java · MovimentacaoNaoEncontradaException.java
    │   │   │       └── web/
    │   │   │           ├── LivroCaixaAdminController.java
    │   │   │           ├── FinanceiroAdminController.java   # resumo e série histórica
    │   │   │           └── MovimentacaoDtos.java
    │   │   │
    │   │   └── painel/
    │   │       ├── package-info.java
    │   │       └── internal/
    │   │           ├── PainelService.java           # compõe dados das APIs públicas dos módulos
    │   │           ├── Indicadores.java · PainelDtos.java · PainelProperties.java
    │   │           └── web/
    │   │               └── PainelAdminController.java
    │   │
    │   └── resources/
    │       ├── application.yml                  # configuração (segredos só por variável de ambiente)
    │       ├── application-dev.yml
    │       ├── db/migration/                    # schema versionado com Flyway
    │       │   ├── V1__extensoes.sql            # unaccent, pg_trgm e f_unaccent
    │       │   ├── V2__modulo_usuarios.sql
    │       │   ├── V3__modulo_catalogo.sql
    │       │   ├── V4__modulo_vendas.sql
    │       │   ├── V5__modulo_encomendas.sql
    │       │   ├── V6__modulo_hotel.sql
    │       │   └── V7__modulo_gestao.sql        # estoque, produção, financeiro + importação do histórico
    │       └── templates/email/                 # e-mails HTML (Thymeleaf)
    │           ├── encomenda-nova-admin.html
    │           ├── encomenda-orcamento-cliente.html
    │           ├── hospedagem-nova-admin.html
    │           └── hospedagem-confirmada-cliente.html
    │
    └── test/
        ├── java/br/com/raizesdahistoria/
        │   ├── ModularityTests.java                     # verifica as fronteiras entre módulos
        │   ├── AbstractIntegrationTest.java             # base dos testes com Testcontainers
        │   ├── Fixtures.java · EmailsRecebidos.java
        │   ├── MutableClock.java · MutableClockTest.java · TestClockConfig.java   # relógio controlável
        │   ├── MigrationsIT.java                        # migrations do zero em PostgreSQL real
        │   ├── ImportacaoHistoricoV7IT.java
        │   ├── OpenApiPaginacaoIT.java · GestaoOpenApiIT.java
        │   │
        │   ├── shared/
        │   │   ├── email/        MensagemEmailTest · RenderizadorEmailTest · SmtpEmailServiceTest
        │   │   ├── exception/    GlobalExceptionHandlerTest
        │   │   ├── ratelimit/    LimitadorPorChaveTest
        │   │   ├── storage/      ArmazenamentoLocalImagemServiceTest · TipoImagemTest · ValidadorImagemTest
        │   │   ├── util/         MascaramentoTest · PeriodoConsultaTest
        │   │   └── validation/   CpfValidatorTest
        │   ├── usuarios/
        │   │   ├── AutenticacaoIT.java
        │   │   └── internal/security/   LoginRateLimiterTest · TokensDeTeste
        │   ├── catalogo/
        │   │   └── CatalogoIT.java · CatalogoServiceIT.java
        │   ├── vendas/
        │   │   ├── CheckoutIT.java · PagamentoIT.java
        │   │   ├── ConcorrenciaCheckoutIT.java          # duas compras simultâneas da última unidade
        │   │   └── internal/
        │   │       ├── pedido/   PedidoTest
        │   │       └── pix/      BrCodeTest · GeradorTxidTest
        │   ├── encomendas/
        │   │   ├── EncomendaPublicaIT.java · EncomendaAdminIT.java
        │   │   ├── NotificacaoEncomendaIT.java · NotificacaoFalhaSmtpIT.java · OrcamentoEmailIT.java
        │   │   └── internal/
        │   │       ├── EncomendaTest · EncomendaServiceTest · EncomendaRepositoryIT
        │   │       └── notificacao/   EmailsEncomendaTest
        │   ├── hotel/
        │   │   ├── HotelConfiguracaoIT.java · DisponibilidadeIT.java · SimulacaoIT.java · BloqueiosIT.java
        │   │   ├── HospedagemPublicaIT.java · HospedagemAdminIT.java · ExpiracaoHospedagensIT.java
        │   │   ├── ConcorrenciaHospedagemIT.java        # duas reservas simultâneas da última vaga
        │   │   ├── NotificacaoHospedagemIT.java · NotificacaoHospedagemFalhaSmtpIT.java
        │   │   ├── HotelOpenApiIT.java
        │   │   └── internal/
        │   │       ├── hospedagem/    CalculadoraHospedagemTest · HospedagemTest · ValidadorReservaTest
        │   │       └── notificacao/   EmailsHospedagemTest
        │   ├── estoque/
        │   │   ├── InsumosAdminIT.java · EstoqueServiceIT.java
        │   │   ├── ConcorrenciaInsumosIT.java
        │   │   └── internal/   InsumoTest
        │   ├── producao/
        │   │   └── ProducaoAdminIT.java · ConcorrenciaProducaoIT.java
        │   ├── financeiro/
        │   │   ├── LancamentosAutomaticosIT.java · FalhaNoLancamentoIT.java   # rollback conjunto pagamento + receita
        │   │   ├── LivroCaixaAdminIT.java · ResumoESerieIT.java
        │   │   └── internal/   DescricoesTest · MovimentacaoFinanceiraTest
        │   └── painel/
        │       ├── PainelIT.java
        │       └── internal/   IndicadoresTest
        │
        └── resources/
            ├── application-test.yml
            └── templates/email/teste-renderizador.html
```

---

## Como ler a estrutura

- **Raiz de cada módulo = contrato público.** Só o que está ali (serviços, records de resumo e eventos) pode ser usado por outro módulo. Todo o resto fica em `internal/`.
- **Dentro de `internal/`**, a organização se repete: entidades e repositórios (`dominio/` ou na raiz do `internal`), regras em `*Service`, entrada HTTP em `web/` (`*Controller` + DTOs como `record`) e e-mails em `notificacao/`.
- **Sem relacionamento JPA entre módulos:** uma entidade guarda só o ID da outra (ex.: `Pedido.clienteId`). As chaves estrangeiras continuam existindo no banco.
- **Eventos de domínio** (`*PagaEvent`, `PedidoPagoEvent`, `CompraInsumoRegistradaEvent`) ligam as vendas, encomendas, hotel e estoque ao financeiro, sem que esses módulos conheçam o financeiro.
- **Interfaces para serviços externos** (`PixGateway`, `EmailService`, `ArmazenamentoImagemService`) deixam o provedor de Pix, de e-mail e de arquivos trocáveis sem mudar as regras de negócio.
- **Banco versionado:** o schema nasce e evolui só por migrations Flyway (`V1` a `V7`); o Hibernate apenas valida.
- **Testes:** `*Test` são unitários (sem Spring ou com Mockito) e `*IT` são de integração com **PostgreSQL real via Testcontainers**, incluindo testes de concorrência (`Concorrencia*IT`) para estoque, vagas do hotel, insumos e produção.
