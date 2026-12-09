# Sistema de Gestão para Transportadora

**Um sistema feito sob medida que trocou dezenas de planilhas por um só lugar: da nota fiscal ao acerto do mês, em uso diário por uma transportadora de médio porte.**

A empresa é uma transportadora que também mantém uma pequena revenda. Antes, cada parte da rotina vivia numa planilha diferente: frete das notas, romaneio de cada cliente, acerto semanal com o parceiro, combustível dos caminhões, boletos, seguro das cargas, estoque de embalagens. O sistema junta tudo, lê os arquivos que já chegam no dia a dia (notas fiscais, faturas, extratos, contratos em PDF), faz as contas e devolve as planilhas e relatórios no formato que cada parceiro já espera.

> Este repositório é só a **apresentação** do projeto. O código é privado (veja o fim da página).

![C#](https://img.shields.io/badge/C%23-.NET_10-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-API_REST-512BD4)
![Entity Framework](https://img.shields.io/badge/Entity_Framework_Core-ORM-512BD4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-banco-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React_18-telas-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-visual-06B6D4?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-deploy-2496ED?logo=docker&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-instalável_no_celular-5A0FC8)

---

## Números

| | |
|---|---|
| **47** telas | do painel do dia ao fechamento do mês |
| **570+** rotas na API | cada uma com permissão conferida no servidor |
| **78+** tabelas no banco | PostgreSQL |
| **360+** regras de negócio registradas | 300+ delas confirmadas com o dono da empresa |
| **105+** conferências automáticas | o sistema roda contra cópias dos arquivos reais e compara com o resultado esperado |
| **34** áreas de permissão | cada usuário recebe só as áreas que usa |
| **5** temas | claro e quatro escuros, todos com contraste mínimo de 4,5:1 |
| **810+** commits | desde junho de 2026, com entregas contínuas |

---

## Mapa do processo (do começo ao fim)

```mermaid
flowchart LR
    subgraph ENTRADA["Chega no dia a dia"]
        NF["Notas fiscais (XML)"]
        PDF["Contratos de frete (PDF)"]
        FAT["Faturas dos postos"]
        EXT["Extrato do banco"]
    end

    subgraph DIA["Dia a dia"]
        VIA["Viagens e frete"]
        ROM["Romaneios por cliente"]
        RET["Retornos dos caminhões"]
        ACV["Acerto de viagens\ne salários dos motoristas"]
        ABA["Abastecimento"]
        MOT["Painel do motorista\n(celular)"]
    end

    subgraph EST["Estoques e revenda"]
        REV["Revenda"]
        EMB["Embalagens\ne bobinas"]
        POR["Portal externo\ndas bobinas"]
    end

    subgraph FIN["Financeiro"]
        GRA["Acerto semanal\ncom o parceiro"]
        BOL["Boletos e e-mails\naos clientes"]
        PR["Pagamentos e\nrecebimentos"]
        CHQ["Cheques"]
        SOC["Contas dos sócios"]
    end

    subgraph MES["Fechamento do mês"]
        SEG["Planilha do seguro\ndas cargas"]
        PED["Vale-pedágio"]
    end

    NF --> VIA --> ROM --> BOL
    NF --> GRA
    VIA --> SEG
    PDF --> RET --> ACV
    MOT --> ACV
    VIA --> ACV
    FAT --> ABA --> BOL
    EXT --> BOL
    EXT --> PR
    ROM --> REV
    REV --> EMB
    POR --> EMB
    GRA --> PR
    BOL --> PR
    CHQ --> PR
    PR --> SOC
    VIA --> PED
```

---

## O que cada parte faz

### Início — o painel do dia
Abre mostrando o que precisa ser feito hoje, conforme a rotina da semana e do mês (o que vence, o que falta conferir, o que ainda não chegou). Uma busca única encontra nota, cliente, placa ou boleto de qualquer tela.
**No dia a dia:** ninguém precisa lembrar de cabeça qual planilha atualizar em cada dia.

### Viagens e frete
Lê o XML das notas fiscais, agrupa por carga e calcula o frete de cada cliente, na mesma ordem que o sistema de emissão de conhecimento de transporte usa. Gera os relatórios de frete no formato que cada cliente pede.
**No dia a dia:** o frete deixa de ser digitado nota por nota; o que sai do sistema bate com o que é emitido.

### Romaneios por cliente
Monta o romaneio de cada venda a partir das notas (produtos com os nomes de sempre, quantidades, boletos ligados), em Excel formatado, e guarda o histórico por cliente. Produto que veio sem nome conhecido gera pergunta, não chute.
**No dia a dia:** o romaneio que levava minutos por cliente sai pronto e igual ao modelo que o cliente conhece.

### Acerto de viagens e salários dos motoristas
Junta as viagens de cada caminhão, diárias, comissão e retornos, e calcula a sobra de cada viagem em cadeia (o saldo de uma passa para a próxima). Os salários dos motoristas e os holerites ficam na mesma área.
**No dia a dia:** o acerto com o motorista sai conferido, e a sobra não se perde entre uma planilha e outra.

### Retornos e contratos de frete
Lê os contratos de frete em PDF de um grande embarcador, liga cada contrato à viagem de volta (retorno) e classifica o pagamento (frete, reembolso ou a definir), avisando quando algo não fecha.
**No dia a dia:** o que a transportadora tem a receber dos retornos fica visível, sem depender de uma planilha mantida à mão.

### Painel do motorista (celular)
O motorista entra pelo celular com o próprio usuário e anota as viagens, com rascunho guardado no aparelho, manhã ou tarde na saída e na chegada e diárias extras (oficina, por exemplo). O sistema não deixa duas viagens do mesmo motorista se sobreporem nem ficarem abertas ao mesmo tempo, e a carga é ligada sozinha pelo controle de carregamento da placa e da data. É instalável como aplicativo (PWA) e funciona em pé e deitado.
**No dia a dia:** a informação da estrada chega ao escritório sem ligação nem papel.

### Abastecimento
Lê a fatura de cada posto, divide o consumo por dono de cada placa, gera a planilha de divisão e confere fatura × planilha × boleto entre si. A baixa do boleto pago vem do extrato do banco.
**No dia a dia:** a divisão do combustível entre os donos dos caminhões fecha no centavo, e boleto pago não fica esquecido como pendente.

### Revenda
Controle por embalagem (caixa e unidade), com entradas, saídas, quebras, despesas, comissões e salários da revenda. A conferência de cada período tem de dar zero; se não der, o sistema mostra onde está a diferença.
**No dia a dia:** o estoque da revenda passa a ser conferido, não estimado.

### Estoques: embalagens e bobinas
Embalagens por pacote e unidade (com o frete da compra), bobinas de filme pesadas em gramas e itens com controle próprio. Um parceiro externo acessa um **portal só das bobinas**, sem ver o resto do sistema.
**No dia a dia:** o material de embalagem não acaba de surpresa, e o parceiro consulta sozinho o que é dele.

### Acerto semanal com o parceiro
O acerto deixou de ser uma planilha montada no fim da semana e virou dados lançados ao longo dela. Um envio único reconhece cada arquivo, o saldo anterior entra sozinho (em cadeia) e a tela mostra o acerto com cara de planilha, pronto para conferir e exportar.
**No dia a dia:** o fechamento da semana com o parceiro vira uma conferência, não uma montagem.

### Boletos e e-mails aos clientes
Contas a pagar e a receber, montagem de boleto, conferência agendada com o banco (boletos e postos nos dias úteis; Pix a cada 15 minutos no horário comercial) e envio semanal de e-mail a cada cliente com os boletos e romaneios da semana (com modo de teste antes de enviar de verdade).
**No dia a dia:** cobrança enviada no dia certo, para a pessoa certa, com o anexo certo.

### Financeiro
Pagamentos e recebimentos por cliente, despesas divididas entre os sócios, controle da conta de cada sócio no banco (com previsões e crédito do mês anterior) e cheques recebidos — de onde vieram e para quem saíram, com repasse de vários cheques de uma vez (tudo ou nada, sem dois repasses do mesmo cheque). A leitura do cheque por foto com IA está em teste.
**No dia a dia:** a pergunta "quanto cada um deve a cada um" tem resposta na tela.

### Fechamento do mês
Gera a planilha do seguro das cargas a partir dos conhecimentos de transporte do mês (alíquotas por estado editáveis, valores do mês ajustáveis numa planilha já guardada) e o fechamento do vale-pedágio por caminhão.
**No dia a dia:** o fechamento que tomava uma tarde inteira vira gerar, conferir e enviar.

### Documentos fiscais (em desenvolvimento)
Emissor próprio do conhecimento de transporte (CT-e), do manifesto (MDF-e) e do CIOT, com DACTE e DAMDFE em PDF. Já autorizados no ambiente de homologação da SEFAZ e da ANTT, com uma trava em três barreiras que impede emitir em produção por engano; uma semana de cargas foi montada e comparada documento a documento com o sistema atual. Também consulta as NF-e da empresa na SEFAZ e guarda o XML e o DANFE de cada uma.
**Objetivo:** tirar a emissão de um sistema terceirizado e deixar tudo no mesmo lugar.

### Cadastros
Usuários e permissões, placas e donos, vínculo entre motorista e caminhão (arrastando de um lado para o outro), clientes e preços, tipos de produto e o arquivo das notas fiscais. As regras de comissão de cada cliente são configuradas na tela, sem mexer no código. Campos de placa, motorista e cliente sempre escolhem do cadastro, para não nascer o mesmo cliente duas vezes.

---

## Perfis e o que cada um enxerga

| Perfil | Quem é | O que enxerga |
|---|---|---|
| **Administrador** | o dono do sistema | tudo, inclusive usuários, permissões e as contas dos sócios |
| **Escritório** | sócios e equipe | só as áreas marcadas para ele, entre as 34 áreas do sistema |
| **Motorista** | motoristas da frota | só o próprio painel de viagens, pelo celular |
| **Parceiro externo** | quem fornece/guarda bobinas | só o portal das bobinas |

As permissões são marcadas por caixinha, área por área, numa tela única de usuários. Cada pedido à API confere a permissão no servidor; esconder o botão na tela é só conforto, não é a proteção.

---

## Arquitetura

```mermaid
flowchart LR
    U1["Escritório\n(computador)"] --> WEB
    U2["Motorista\n(celular, PWA)"] --> WEB
    U3["Parceiro externo\n(portal)"] --> WEB
    WEB["Telas\nReact + TypeScript\nsite estático em CDN"] -->|HTTPS + token| API

    subgraph API["API — ASP.NET Core (.NET 8), em contêiner Docker"]
        direction TB
        C["Controllers\n(rotas e permissões)"] --> S["Application\n(regras de negócio,\nleitores de XML, PDF e Excel)"]
        S --> I["Infrastructure\n(Entity Framework Core)"]
        S --> D["Core\n(entidades)"]
    end

    I --> DB[("PostgreSQL\ngerenciado na nuvem")]
    S --> MAIL["Serviço de e-mail\ntransacional"]
    S --> IA["Leitura de imagem por IA\n(cheques, em teste)"]
```

- **Camadas:** Core (entidades) → Application (regras e leitores de arquivo) → Infrastructure (acesso ao banco) → API (rotas e permissões).
- **Arquivos:** leitura de XML de nota fiscal, PDF (contratos e faturas) e planilhas Excel; geração de Excel no formato de cada parceiro.
- **Login:** usuário e senha, senha guardada com hash; a entrada vale 7 dias, com sessão por aparelho registrada no banco (só o hash), botão para sair de todos os aparelhos e encerramento das outras sessões ao trocar a senha; primeiro acesso com senha provisória e troca obrigatória.
- **Deploy:** cada envio ao ramo principal publica o site e a API sozinhos; depois de publicar, o funcionamento no ar é conferido (versão nova, banco com todas as tabelas).
- **Celular:** o site inteiro funciona no celular e pode ser instalado como aplicativo.

---

## Qualidade e segurança

- **Teste com o arquivo de verdade.** Em vez de dados inventados, mais de 105 conferências rodam os leitores e cálculos contra cópias dos arquivos reais (notas, faturas, planilhas, PDFs) e comparam com o resultado que a empresa já tinha. Se uma conta muda, a conferência aponta a linha. Essas cópias nunca vão para o repositório.
- **Regras escritas antes do código.** Cada regra de negócio é registrada com quem confirmou e quando; regra só "deduzida do código" fica marcada como tal até ser confirmada.
- **Revisão antes de publicar.** Mudanças que tocam login, permissões, banco ou dados pessoais passam por revisão de segurança e varredura de segredos antes de subir.
- **Auditoria de segurança periódica**, com plano de correção acompanhado.
- **Esteira de segurança no GitHub:** varredura de segredos (gitleaks), dependências com falha conhecida (osv-scanner, npm audit e NuGet) e análise estática com Semgrep e regras próprias.
- **Matriz de rotas por perfil:** testes automáticos conferem que cada perfil só alcança as próprias rotas e que nada abre sem login. XML com DTD é recusado e planilha exportada não executa fórmula.
- **Permissão no servidor** em todas as rotas; o perfil de administrador é conferido no banco, nunca só pelo token.
- **Segredos fora do código:** configuração de produção só nas variáveis do ambiente.
- **Acessibilidade:** contraste mínimo de 4,5:1 em todos os temas, arrastar-e-soltar de arquivos com alternativa pelo teclado, sem abreviações na tela.
- **Nada some em silêncio:** dado que não veio do arquivo aparece como aviso na tela, nunca como campo vazio; importar uma planilha de novo mescla, não duplica.

---

## Desafios que resolvi

### 1. O acerto semanal que era montado à mão
**Problema:** o acerto com o parceiro era uma planilha refeita toda semana a partir de vários arquivos, com o saldo da semana anterior copiado à mão. Um erro de cópia passava para todas as semanas seguintes.
**Solução:** transformei o acerto em dados lançados ao longo da semana. Um envio único reconhece sozinho cada tipo de arquivo, o saldo anterior é calculado em cadeia e uma tela de conferência mostra o que não bate antes de fechar.
**Resultado:** o fechamento da semana virou conferência; o histórico fica guardado e o saldo nunca mais é digitado.

### 2. Três documentos que precisam contar a mesma história
**Problema:** no combustível, a fatura do posto, a planilha de divisão entre os donos dos caminhões e o boleto vinham de fontes diferentes, e uma diferença pequena só aparecia no fim do mês.
**Solução:** o sistema lê a fatura, divide por dono de cada placa a partir do cadastro (placa desconhecida gera pergunta, não chute), gera a planilha e confere fatura × planilha × boleto entre si. A baixa do pagamento vem do extrato do banco.
**Resultado:** a divisão fecha no centavo, e boleto pago não fica como pendente.

### 3. Como testar regras de negócio sem inventar dados
**Problema:** as regras vinham de planilhas antigas cheias de exceções; teste com dado inventado passava e o resultado real saía errado.
**Solução:** montei um conferidor com mais de 100 modos que roda o código contra cópias dos arquivos reais e compara com o gabarito (a planilha que a empresa já usava). Divergência esperada é registrada; qualquer outra para a entrega.
**Resultado:** mudança só vai para o ar quando os arquivos reais continuam dando o mesmo resultado — e as diferenças achadas viraram correções nas planilhas antigas, não só no sistema.

---

## Sobre o código

O código é **privado por conter regras de um cliente real**. Mostro trechos e a arquitetura em entrevista.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
