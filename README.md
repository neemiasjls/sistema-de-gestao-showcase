# Sistema de Gestão para Transportadora

**A operação inteira de uma transportadora num sistema só.** As notas e as faturas chegam por e-mail e entram sozinhas. O sistema calcula o frete, acerta com motoristas e parceiros, confere com o banco e avisa o que não bate. Feito sob medida e em uso diário por uma transportadora de médio porte.

> Este repositório é só a **apresentação** do projeto. O código e as telas são privados.

| | |
|---|---|
| **54** telas | do painel do dia ao fechamento do mês |
| **686** rotas na API | com permissão conferida no servidor |
| **177** tabelas | PostgreSQL |
| **630** regras de negócio escritas | 451 marcadas como confirmadas |
| **3.035** testes automáticos | 2.551 na API e 484 no site, mais 106 conferências contra cópias de arquivos reais |
| **37** áreas de permissão | conferidas no servidor em cada pedido |
| **1.050** envios de código | desde junho de 2026 |

**Tecnologias:** C# com .NET 10, ASP.NET Core, Entity Framework Core, PostgreSQL, React 18, TypeScript, Tailwind CSS e Docker. Instala no celular como aplicativo.

## Mapa do processo

```mermaid
flowchart LR
    N["Notas fiscais\npelo e-mail"] --> V["Viagens e frete"] --> A["Acerto com o parceiro"]
    N --> R["Romaneios"] --> E["Estoques e revenda"] --> P["Relatórios dos parceiros"]
    R --> B["Boletos e e-mails"] --> C["Clientes"]
    K["Contratos de frete"] --> T["Retornos"] --> F["Pagamentos e recebimentos"]
    M["Motorista\npelo celular"] --> AV["Acerto de viagens"] --> F
    PO["Faturas e cupons\ndos postos"] --> AB["Abastecimento"] --> B
    X["Extrato do banco"] --> AB
    B --> D["Painel do dia"]
    F --> D
    V --> S["Seguro das cargas"]
```

## As partes do sistema

Cada pessoa entra por uma porta e vê só o que é dela.

```mermaid
flowchart LR
    U1["Escritório"] --> P1["Sistema completo"]
    U2["Motorista"] --> P2["Painel do motorista"]
    U3["Quem anota pedidos"] --> P3["Painel de pedidos"]
    U4["Parceiro externo"] --> P4["Portal do parceiro"]
    subgraph AREAS["Áreas"]
        direction TB
        A1["Notas, viagens e frete"]
        A2["Motoristas e acertos"]
        A3["Pedidos e preços"]
        A4["Abastecimento"]
        A5["Financeiro e banco"]
        A6["Estoques"]
        A7["Fechamento do mês"]
        A8["Documentos fiscais"]
    end
    P1 --> AREAS
    P2 -.-> A2 & A4
    P3 -.-> A3
    P4 -.-> A6
    AREAS --> G["Permissões, histórico,\nrotinas automáticas e avisos"]
```

## O que ele faz

| Área | O que resolve |
|---|---|
| Notas e cargas | Lê as notas que chegam por e-mail, sugere a carga pela placa e pela rota e calcula o frete, dividindo o pedágio pelo peso e pela distância. |
| Motoristas | Painel no celular para viagem, despesas e abastecimento. O escritório confere e devolve o que faltar; diárias, comissão e sobra saem calculadas. |
| Pedidos e preços | Pedido por cliente, com o valor vindo da cotação do dia mais o combinado com cada um, e a mensagem pronta para enviar. |
| Combustível | Compara fatura do posto, cupons e boleto, e diz o motivo quando algo não bate. |
| Financeiro | Boletos emitidos pelo banco, Pix, cheques, contas a pagar e o acerto semanal com parceiros. |
| Estoques | Entradas com o frete no custo, saídas vindas do carregamento e um portal para o parceiro que guarda material. |
| Fechamento do mês | Junta viagens, combustível, salário, seguro e pedágio por caminhão. O que falta aparece antes de fechar. |
| Documentos fiscais | Emissor próprio de CT-e, CIOT e MDF-e, só em homologação. |

## O que roda sem ninguém abrir o sistema

| Quando | O que acontece | O que sobra para a pessoa |
|---|---|---|
| A cada 15 minutos | Lê a caixa de e-mail e põe notas, faturas, boletos e controles de carregamento no lugar certo. | Só o que ficou pendente |
| A cada 15 minutos, das 7h às 20h | Procura no extrato os Pix que pagaram boletos. | Confirmar a baixa |
| De hora em hora, em dia útil | Consulta no banco cada boleto emitido e marca o que foi recebido. | Nada, se tudo foi pago |
| A cada 5 minutos | Confere se os e-mails enviados foram entregues a cada destinatário. | Reenviar para quem deu erro |
| Toda madrugada | Copia o banco inteiro, cifrado, para outro provedor. | Nada; se atrasar, há aviso |

## Como os dados se ligam

Tudo gira em torno da viagem. É o que permite conferir uma informação contra a outra.

```mermaid
flowchart LR
    CL["Cliente"] --> NF["Notas fiscais"] --> V(("Viagem"))
    K["Caminhão e carreta"] --> V
    M["Motorista"] --> V
    F["Fatura e cupons"] --> AB["Abastecimentos"] --> V
    V --> FR["Frete"] --> B["Boleto"]
    V --> D["Documentos fiscais"] --> S["Seguro"]
    V --> AC["Acerto da viagem"] --> FM["Fechamento do mês"]
```

## Um fluxo passo a passo: o documento fiscal (só em homologação)

CT-e, CIOT e MDF-e de uma carga num passo só. Já autoriza nos ambientes de teste da SEFAZ e da ANTT. **Ainda não emitiu nenhum documento com valor fiscal.**

```mermaid
flowchart LR
    C["Carga pronta"] --> Q{"Falta algo?"}
    Q -->|sim| P["Mostra o que é e para"]
    Q -->|não| R["Reserva o número e\nguarda o XML assinado"] --> E["Envia à SEFAZ"]
    E -->|sem resposta| X["Consulta antes\nde reenviar"] --> A
    E --> A["Autorizado"] --> S["Averba o seguro"] --> M["CIOT e MDF-e"] --> Z["Encerra a viagem"]
```

- **Nota com CT-e não entra em outra carga.** Evita cobrar o mesmo frete duas vezes.
- **Manifesto aberto da mesma placa para tudo.** A SEFAZ recusaria; o sistema avisa antes de gastar um número.
- **Uma transmissão por vez.** Por carga e por placa, mesmo com duas pessoas clicando juntas.
- **Carga emitida não é editada.** Para mudar, cancela-se o documento antes.

## Estrutura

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

## Problemas reais e como resolvi

### Um erro numa semana contaminava todas as seguintes
**Decisão:** O saldo do acerto com o parceiro passou a ser calculado em cadeia, a partir dos arquivos de cada semana, em vez de digitado.

**Resultado:** Corrigir uma semana antiga acerta as seguintes, e o fechamento virou conferência.

### A internet cai no meio de um documento fiscal
**Decisão:** Número reservado e XML assinado são gravados juntos, antes do envio. Sem resposta, o sistema consulta a SEFAZ antes de tentar de novo.

**Resultado:** Uma queda não gera documento em dobro nem número perdido sem registro.

### Um Pix paga vários boletos de uma vez
**Decisão:** O sistema procura a soma que fecha entre os boletos do cliente, mas só sugere. A baixa depende de uma pessoa, porque duas combinações podem dar o mesmo valor.

**Resultado:** O trabalho de procurar some, e nenhum boleto é baixado por engano da máquina.

### Regra cheia de exceção passa no teste inventado e erra na vida real
**Decisão:** Além dos testes automáticos, um conferidor roda o código contra cópias dos arquivos da empresa e compara com o resultado já conhecido.

**Resultado:** Qualquer diferença não prevista segura a entrega.

### A mesma anotação aberta no celular e no computador
**Decisão:** O rascunho é salvo sozinho no servidor. Se os dois aparelhos mudaram, o sistema não escolhe calado: pergunta qual fica.

**Resultado:** Ninguém perde o que digitou nem apaga o trabalho do outro sem saber.

### Cópia de segurança que ninguém testou não é cópia
**Decisão:** A cópia diária sai cifrada para outro provedor. Baixei uma, restaurei num banco vazio e comparei tabela por tabela.

**Resultado:** A volta está provada e tem passo a passo escrito.

## Qualidade e segurança

- **Regra escrita antes do código.** Das 630 regras, 451 estão confirmadas, com data. O que foi só deduzido fica marcado assim até alguém confirmar.
- **Teste com arquivo de verdade.** São 3.035 testes automáticos e mais 106 conferências contra cópias de arquivos reais, que nunca vão para o repositório.
- **Um perfil não alcança o outro.** A permissão é conferida no servidor em cada pedido. Testes percorrem as rotas com cada perfil e sem login, e falham se algo abrir para quem não devia.
- **Tudo tem histórico.** Cada alteração guarda quem fez, quando, o valor de antes e o de depois.
- **Revisão de segurança em todo envio.** Varredura de segredos e dependências, revisão do que mudou e auditoria periódica.
- **Dado que falta vira aviso.** O que não veio no arquivo aparece como aviso na tela, nunca campo vazio. Importar de novo não duplica.

## O que eu fiz

- Levantei as regras com quem usa o sistema e escrevi cada uma antes de virar código.
- Modelei o banco, a API e as telas, para computador e celular.
- Integrei e-mail, banco, SEFAZ e ANTT.
- Cuido da publicação, da segurança, da cópia do banco e do suporte no dia a dia.

## Em que pé está cada parte

Situação em 30 de dezembro de 2026.

| Parte | Situação |
|---|---|
| Operação, financeiro, estoques e fechamentos | Em uso diário |
| Abastecimento ligado sozinho à viagem | Em teste; a anotação do motorista continua valendo |
| Painel de pedidos e preço por cliente | Em teste; no ar, com pedidos de teste antes de virar rotina |
| Leitura de cheque por foto | Em teste, com IA; a pessoa confere antes de guardar |
| Emissor de CT-e, CIOT e MDF-e | Só em homologação; falta a primeira emissão real |
| CT-e de subcontratação | Ainda não feito |

<details>
<summary>Como os números foram contados</summary>

- **54 telas:** arquivos de página do site.
- **686 rotas:** endpoints declarados nos controllers da API.
- **177 tabelas:** entidades mapeadas nos dois contextos do banco.
- **630 regras e 451 confirmadas:** entradas numeradas na documentação interna e as que têm situação "confirmado".
- **3.035 testes:** 2.551 da API e 484 do site, todos passando.
- **106 conferências:** modos do conferidor que roda contra arquivos reais.
- **37 áreas:** catálogo de permissões do servidor.
- **1.050 envios:** commits no ramo principal, de 29/06/2026 a 30/12/2026.

</details>

## Sobre o código

O código é privado, porque contém regras de um cliente real. Por isso também não há fotos de telas aqui. Mostro o sistema e explico as decisões em entrevista.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
