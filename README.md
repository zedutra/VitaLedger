# VitaLedger

> **A borderless solution for a borderless problem.**

## O Problema

Imagine uma criança que nasce em uma região de conflito. Ela recebe suas primeiras vacinas, porém, ao fugir com a família, perde sua carteira de vacinação. Quando chega a outro hospital, o médico não sabe quais vacinas ela já recebeu, qual é seu tipo sanguíneo ou se possui alguma alergia.

Esse problema não acontece apenas em guerras. Desastres naturais, migrações e sistemas de saúde desconectados fazem com que informações médicas essenciais se percam justamente quando a pessoa mais precisa.

Hoje, os registros médicos normalmente permanecem armazenados em bancos de dados isolados, administrados por hospitais, clínicas ou governos. Essa fragmentação dificulta o compartilhamento seguro das informações entre instituições e países.

---

# A Solução

O **VitaLedger** é uma plataforma global de identidade médica construída sobre a blockchain Solana.

O projeto cria um identificador único chamado **Vital ID**, associado à biometria da íris do paciente. Esse identificador não contém informações pessoais, funcionando apenas como uma chave para localizar seu histórico médico.

A blockchain atua como uma camada global de confiança, permitindo que hospitais, governos, ONGs e organizações internacionais consultem e registrem informações médicas de maneira segura, auditável e descentralizada.

Nosso caso de uso inicial é a vacinação infantil, mas a arquitetura foi projetada para suportar qualquer tipo de registro clínico.

---

# Como Funciona

## 1. Cadastro

Durante o primeiro atendimento, uma instituição autorizada realiza a leitura da íris do paciente.

A partir dessa leitura é gerado um **Vital ID**, um identificador criptográfico único utilizado para localizar seu histórico médico.

Nenhuma imagem da íris é armazenada na blockchain.

---

## 2. Registro Médico

Sempre que uma nova informação médica é gerada, uma instituição autorizada envia uma transação para a blockchain Solana.

Cada transação representa um novo evento no histórico do paciente.

Os registros nunca são alterados ou apagados.

Em vez disso, novas informações são adicionadas continuamente, preservando toda a linha do tempo clínica.

Esse modelo é conhecido como **Event Sourcing**.

---

## 3. Consulta

Quando o paciente é atendido novamente, basta realizar uma nova leitura da íris.

O sistema localiza o Vital ID correspondente e recupera todos os eventos registrados na blockchain.

Dessa forma, o profissional de saúde consegue reconstruir automaticamente todo o histórico médico do paciente.

---

# Operações da Plataforma

## Cadastro do Paciente

Cria um novo Vital ID e inicia o histórico médico do paciente.

---

## Registrar Vacinação

Adiciona um novo evento contendo:

- vacina aplicada
- fabricante
- lote
- data
- instituição responsável

---

## Registrar Tipo Sanguíneo

Adiciona ou atualiza essa informação através de um novo evento.

---

## Registrar Alergia

Permite incluir novas alergias identificadas ao longo da vida do paciente.

---

## Registrar Doença Crônica

Armazena diagnósticos importantes para futuros atendimentos.

---

## Registrar Exames

Arquivos grandes permanecem armazenados fora da blockchain.

Na Solana é registrado apenas o hash criptográfico do documento, garantindo sua autenticidade.

---

## Consultar Histórico

Recupera todos os eventos associados ao Vital ID e reconstrói automaticamente o prontuário do paciente.

---

# Arquitetura Técnica

O VitaLedger utiliza a blockchain **Solana** como camada de confiança.

Cada hospital possui uma carteira digital institucional utilizada para assinar digitalmente todas as operações realizadas.

As regras de negócio ficam implementadas em um **Smart Contract (Program)** responsável por:

- validar instituições autorizadas;
- verificar permissões;
- validar assinaturas digitais;
- registrar novos eventos;
- impedir alterações em registros existentes.

Cada operação gera uma **Transaction** composta por uma ou mais **Instructions**, que são executadas pelo programa na blockchain.

Os dados ficam armazenados em **Accounts** da Solana, identificadas por **Program Derived Accounts (PDAs)**, permitindo localizar o histórico de cada paciente através do Vital ID.

---

# Segurança

O VitaLedger foi projetado seguindo os princípios de segurança da blockchain.

- Todas as operações possuem assinatura digital.
- Cada registro recebe um timestamp.
- Nenhum dado pode ser apagado ou alterado.
- Toda operação é auditável.
- Apenas instituições autorizadas podem registrar novos eventos.
- O acesso às informações depende da autenticação biométrica do paciente.

Além disso, informações sensíveis permanecem criptografadas, reduzindo riscos de exposição.

---

# Por que Blockchain?

Um banco de dados tradicional dependeria de uma única organização para armazenar e controlar todas as informações.

Em uma infraestrutura global isso cria problemas de confiança, disponibilidade e interoperabilidade.

Com a blockchain:

- não existe um único controlador;
- os registros são permanentes;
- todas as operações são auditáveis;
- qualquer instituição autorizada pode verificar a autenticidade das informações.

---

# Por que Solana?

Escolhemos a Solana por oferecer características essenciais para um sistema global de saúde:

- alta velocidade de processamento;
- milhares de transações por segundo;
- baixa latência;
- custo extremamente reduzido por transação;
- alta disponibilidade da rede.

Essas características permitem registrar milhões de eventos médicos com baixo custo operacional.

---

# Escalabilidade

Embora o foco inicial seja o histórico de vacinação infantil, a plataforma foi concebida como uma infraestrutura global de identidade médica.

No futuro, o VitaLedger poderá armazenar:

- histórico completo de vacinação;
- alergias;
- tipo sanguíneo;
- doenças crônicas;
- prescrições;
- exames;
- prontuários clínicos;
- atendimentos hospitalares.

Isso permite integrar hospitais, governos, UNICEF, OMS, organizações humanitárias e demais instituições de saúde em um único protocolo global.

---

# Conclusão

O VitaLedger propõe uma nova forma de preservar informações médicas.

Em vez de depender de documentos físicos ou bancos de dados isolados, o histórico de saúde passa a acompanhar o paciente durante toda a vida, independentemente de fronteiras geográficas.

Mais do que uma carteira de vacinação digital, o VitaLedger representa uma infraestrutura global de identidade médica baseada em biometria, blockchain e confiança distribuída.

> **VitaLedger**

> **A borderless solution for a borderless problem.**