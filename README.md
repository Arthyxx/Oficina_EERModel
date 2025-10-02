# 🔧 Modelo EER - Oficina Mecânica

Este repositório contém o **modelo EER (Enhanced Entity-Relationship)** de um sistema de **gestão de ordens de serviço (OS)** em uma oficina mecânica, desenvolvido como parte de um desafio prático.  
O objetivo é representar de forma clara as entidades, relacionamentos e regras de negócio essenciais para o funcionamento da oficina.

---

## 📝 Descrição do Projeto

O modelo contempla os principais elementos do ambiente de uma **oficina mecânica**, incluindo clientes, veículos, mecânicos, equipes, ordens de serviço, serviços (mão de obra) e peças.  

Além disso, foram aplicados refinamentos solicitados no desafio:
- **Equipe** → Cada ordem de serviço é executada por uma equipe de mecânicos, e cada mecânico pode participar de várias equipes.  
- **Serviços (Mão de Obra)** → Cada OS pode ter múltiplos serviços, escolhidos a partir de uma tabela referencial de mão de obra.  
- **Peças** → Cada OS pode incluir várias peças, que também compõem o valor total da ordem.  
- **Relacionamentos N:M** → Modelados por tabelas associativas (`Servicos_OS`, `Itens_OS`, `Equipe_Mecanico`).  

---

## 📊 Estrutura do Modelo

### Entidades principais
- **Cliente**
  - `idCliente` (PK)  
  - `Nome`  

- **Veículo**
  - `idVeiculo` (PK)  
  - `Chassi`  
  - FK para **Cliente**  

- **Mecânico**
  - `idMecanico` (PK)  
  - `Nome`  
  - `Endereço`  
  - `Especialidade`  

- **Equipe**
  - `idEquipe` (PK)  
  - `Status` (ENUM)  
  - `EspecialidadePrincipal`  
  - `Turno`  

- **OrdemServico**
  - `idOrdemServico` (PK)  
  - `DataEmissao` (DATE)  
  - `DataConclusao` (DATE)  
  - `Status` (ENUM)  
  - `PrecoTotal` (DECIMAL)  
  - FK para **Equipe**  
  - FK para **Veículo**  

- **Mão de Obra (Referencial)**
  - `idMaoDeObra` (PK)  
  - `Descricao`  
  - `Preco`  

- **Peça**
  - `idPeca` (PK)  
  - `Descricao`  
  - `Preco`  

---

### Relacionamentos principais
- **Cliente ↔ Veículo**  
  Relação 1:N → Um cliente pode ter vários veículos.  

- **Veículo ↔ OrdemServico**  
  Relação 1:N → Um veículo pode gerar várias ordens.  

- **Equipe ↔ Mecânico**  
  Relação N:M modelada pela tabela `Equipe_Mecanico` (com atributos `Papel`, `Data_Inicio`, `Data_Fim`).  

- **Equipe ↔ OrdemServico**  
  Relação 1:N → Uma equipe pode executar várias ordens de serviço.  

- **OrdemServico ↔ Mão de Obra**  
  Relação N:M modelada pela tabela `Servicos_OS` (com possibilidade de atributos como `Quantidade`, `Subtotal`).  

- **OrdemServico ↔ Peça**  
  Relação N:M modelada pela tabela `Itens_OS` (com possibilidade de atributos como `Quantidade`, `Subtotal`).  

---

## 🚀 Como usar este projeto
1. Clone o repositório.  
2. Abra o modelo no **MySQL Workbench** ou outra ferramenta de modelagem EER.  
3. Analise as entidades, relacionamentos e constraints aplicadas.  
4. Utilize como base para implementação de um banco de dados relacional para oficina mecânica.  

---

## 📌 Tecnologias
- MySQL Workbench (Modelagem EER)  
- SQL

---

## 👨‍💻 Autor
Projeto desenvolvido como parte de desafio educacional da **DIO - Digital Innovation One**.  
