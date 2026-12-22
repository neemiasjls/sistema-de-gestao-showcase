# Sistema de Gestão para Transportadora

**A operação inteira de uma transportadora num sistema só.** As notas e as faturas chegam por e-mail e entram sozinhas. O sistema calcula o frete, acerta com motoristas e parceiros, confere com o banco e avisa o que não bate. Feito sob medida e em uso diário por uma transportadora de médio porte.

> Este repositório é só a **apresentação** do projeto. O código é privado. Nas fotos, todos os nomes, placas, valores e documentos são inventados.

![Tela de início no computador](imagens/inicio.webp)

| | |
|---|---|
| **48** telas | do painel do dia ao fechamento do mês |
| **610** rotas na API | com permissão conferida no servidor |
| **161** tabelas | PostgreSQL |
| **555** regras de negócio escritas | 394 marcadas como confirmadas |
| **741** testes automáticos | mais 107 conferências contra cópias de arquivos reais |
| **34** áreas de permissão | conferidas no servidor em cada pedido |
| **948** envios de código | desde junho de 2026 |

**Tecnologias:** C# com .NET 10, ASP.NET Core, Entity Framework Core, PostgreSQL, React 18, TypeScript, Tailwind CSS e Docker. Instala no celular como aplicativo.

## O que roda sem ninguém abrir o sistema

| Quando | O que acontece | O que sobra para a pessoa |
|---|---|---|
| A cada 15 minutos | Lê a caixa de e-mail: notas viram cargas sugeridas; faturas e boletos dos postos e a fatura do vale-pedágio entram no lugar certo | Só o que ficou pendente |
| A cada 15 minutos, das 7h às 20h | Procura no extrato os Pix que pagaram boletos, inclusive um Pix que soma vários | Confirmar a baixa |
| De hora em hora, em dia útil | Consulta no banco cada boleto emitido e marca o que foi recebido | Nada, se tudo foi pago |
| A cada 5 minutos | Confere se os e-mails enviados foram entregues a cada destinatário | Reenviar para quem deu erro |
| 3 vezes por dia | Busca a cotação de referência do produto da revenda e guarda o histórico | Olhar antes de negociar |
| Em cada gravação | Registra quem fez, quando e o que mudou | Consultar quando surgir dúvida |

### Um exemplo: a fatura do posto

![Conferência da fatura do posto](imagens/abastecimento.webp)

1. Os cupons chegam por e-mail ao longo da semana e são ligados à viagem pela placa, pelo dia e pela hora (ligação em teste).
2. A fatura chega no fechamento e o sistema lê cada abastecimento.
3. Fatura, cupons e boleto são comparados. Valor diferente, placa trocada ou cupom cobrado duas vezes vira "Não confere", com o motivo.
4. O boleto é dado como pago quando aparece no extrato.

## Emissor próprio de documentos fiscais (só em homologação)

CT-e, CIOT e MDF-e de uma carga num passo só. Já autoriza nos ambientes de teste da SEFAZ e da ANTT. **Ainda não emitiu nenhum documento com valor fiscal.**

![Emissor com uma carga aberta](imagens/emissor.webp)

| Passo | O que faz | Trava |
|---|---|---|
| 1. Escolher a carga | Traz notas, clientes, frete, placa e motorista já calculados | Nota que já tem CT-e não entra em outra carga |
| 2. Resolver as pendências | Mostra o que falta antes do envio | Manifesto aberto da mesma placa para tudo antes de gastar um número |
| 3. CT-e, um por um | Reserva o número e guarda o XML assinado antes de sair | Sem resposta da SEFAZ, consulta antes de reenviar |
| 4. Averbação do seguro | Averba cada CT-e autorizado (simulada nos testes) | Sem o seguro de todos, CIOT e MDF-e não saem |
| 5. CIOT e MDF-e | Um manifesto por estado de descarga | Uma transmissão de cada vez por carga e por placa |
| 6. Depois de emitida | PDF, XML, cancelamento e encerramento na tela | Carga emitida não é editada; cancela-se o CT-e antes |

![Documentos da carga](imagens/emissor-documentos.webp)

## Por dentro das telas

### Notas que chegam por e-mail
Cada nota vira parte de uma carga sugerida, pela placa e pela rota. O que foge do padrão fica separado para conferir.

![Notas que chegam por e-mail](imagens/notas-email.webp)

### Cálculo do frete
O pedágio é dividido entre os conhecimentos pelo peso e pela distância. A conta fecha no total da carga.

![Cálculo do frete](imagens/viagens-frete.webp)

### CT-e de uma carga
O sistema monta os CT-e da carga e mostra qual nota ainda falta para transmitir.

![CT-e de uma carga](imagens/emissor-ctes.webp)

### Viagens do mês
Cada caminhão com frete, despesas, resultado e a sobra que passa para a viagem seguinte.

![Viagens do mês](imagens/viagens-lista.webp)

### Acerto de uma viagem
O que o motorista enviou pelo celular chega pronto para conferir. Se faltar algo, volta para ele corrigir.

![Acerto de uma viagem](imagens/acerto-viagem.webp)

### Boletos a receber
Um Pix que pagou dois boletos aparece ligado aos dois, esperando só a confirmação.

![Boletos a receber](imagens/boletos.webp)

### Acerto semanal com o parceiro
O saldo da semana anterior entra sozinho. Boleto sem valor fica destacado até alguém completar.

![Acerto semanal com o parceiro](imagens/acerto.webp)

### Estoque de embalagens
Entradas com o frete no custo, saídas vindas do carregamento e saldo por tamanho.

![Estoque de embalagens](imagens/estoque.webp)

### No celular

| Painel do motorista | Viagens do motorista | Fatura do posto | Boletos a pagar |
|---|---|---|---|
| <img src="imagens/motorista.webp" width="200" alt="Painel do motorista"> | <img src="imagens/motorista-viagens.webp" width="200" alt="Viagens do motorista"> | <img src="imagens/abastecimento-celular.webp" width="200" alt="Fatura do posto"> | <img src="imagens/boletos-celular.webp" width="200" alt="Boletos a pagar"> |

Também fazem parte: romaneios por cliente, retornos ligados aos contratos de frete, salários dos motoristas, fechamento do mês por caminhão, seguro das cargas, cheques, pagamentos e recebimentos, e-mails aos clientes, revenda e um portal para o parceiro que guarda as bobinas.

## Arquivos que ele lê

| Arquivo | O que sai dele | O que é conferido |
|---|---|---|
| Nota fiscal (XML) | Cliente, cidade, produtos, peso, placa e motorista | Nota repetida, nota cancelada e placa fora do cadastro |
| Fatura de posto (PDF) | Cada abastecimento, por placa | Soma da fatura, cupons, boleto e pagamento |
| Cupom de combustível (XML) | Dia, hora, placa, produto e valor | A viagem certa e a fatura do posto |
| Contrato de frete (PDF) | Valor, taxas, dia do frete e nota | O retorno a que pertence e o repasse no banco |
| Conhecimento de transporte (XML) | Valor da carga, frete e estados | O seguro do mês e os cancelados |
| Vale-pedágio (PDF e Excel) | Passagens e tarifas por caminhão | Fatura contra relatório de viagens |
| Holerite, CNH e documento do veículo (PDF) | Folha, validade da habilitação e dados do caminhão | Holerite repetido e habilitação perto de vencer |
| Foto de cheque (em teste) | Número, valor, datas e titular | Valor em número contra valor por extenso |

Dado que não veio no arquivo vira aviso na tela, nunca campo vazio. Importar de novo não duplica.

## Quem vê o quê, e quem mudou o quê

![Acesso por pessoa](imagens/permissoes.webp)

- **Administrador:** o sistema inteiro, inclusive usuários e histórico.
- **Motorista:** só o próprio painel, pelo celular.
- **Parceiro externo:** só o portal das bobinas.

O servidor confere a permissão em cada pedido. O histórico mostra o valor de antes e o de depois, e só administradores consultam.

![Histórico de ações](imagens/historico.webp)

## Arquitetura

```mermaid
flowchart LR
    U1["Escritório\n(computador)"] --> WEB
    U2["Motorista\n(celular)"] --> WEB
    U3["Parceiro externo\n(portal)"] --> WEB
    WEB["Telas\nReact + TypeScript"] -->|HTTPS + token| API
    subgraph API["API: ASP.NET Core (.NET 10), em contêiner Docker"]
        direction TB
        C["Controllers\nrotas e permissão por área"] --> S["Application\nregras de negócio e leitores"]
        S --> I["Infrastructure\nEntity Framework Core"]
        S --> D["Core\nentidades"]
        R["Rotinas agendadas"] --> S
    end
    I --> DB[("PostgreSQL")]
    S --> MAIL["Caixa de e-mail\nlê e envia"]
    S --> BANCO["Banco\nboletos, Pix e extrato"]
    S --> GOV["SEFAZ e ANTT\n(homologação)"]
    S --> IA["Leitura por IA\n(cheque, em teste)"]
```

## Qualidade e segurança

- **Regra escrita antes do código.** O que foi só deduzido fica marcado assim até alguém confirmar.
- **Teste com arquivo de verdade.** 107 conferências rodam contra cópias de arquivos reais, que nunca vão para o repositório.
- **Um perfil não alcança o outro.** Testes percorrem as rotas com cada perfil e sem login.
- **Sessão por aparelho.** O login vale 7 dias e pode ser encerrado em todos os aparelhos.
- **Revisão de segurança em todo envio**, com varredura de segredos e dependências, e auditoria periódica.
- **Celular.** O que o motorista digitou fica guardado no aparelho se a internet cair.

## Em que pé está cada parte

Situação em 22 de dezembro de 2026.

| Parte | Situação |
|---|---|
| Operação, financeiro, estoques e fechamentos | Em uso diário |
| Abastecimento ligado sozinho à viagem | Em teste; a anotação do motorista continua valendo |
| Leitura de cheque por foto | Em teste, com IA; a pessoa confere antes de guardar |
| Emissor de CT-e, CIOT e MDF-e | Só em homologação; falta a primeira emissão real |
| CT-e de subcontratação | Ainda não feito |

<details>
<summary>Como os números foram contados</summary>

- **48 telas:** arquivos de página do site.
- **610 rotas:** endpoints declarados nos controllers da API.
- **161 tabelas:** entidades mapeadas nos dois contextos do banco.
- **555 regras e 394 confirmadas:** entradas numeradas na documentação interna e as que têm situação "confirmado".
- **741 testes:** casos executados pela suíte da API, além dos 26 arquivos de teste do site.
- **107 conferências:** modos do conferidor que roda contra arquivos reais.
- **34 áreas:** catálogo de permissões do servidor.
- **948 envios:** commits no ramo principal, de 29/06/2026 a 22/12/2026.

</details>

## Sobre o código

O código é privado, porque contém regras de um cliente real. Mostro trechos e a arquitetura em entrevista.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
