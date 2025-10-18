## 2. Modelagem de Casos de Uso

Esta seção apresenta o diagrama de Casos de Uso geral do sistema, seguido pelo detalhamento tabular do principal Caso de Uso de fluxo do sistema: `Cadastrar Cliente`.

### 2.1. Diagrama dos Casos de Uso

O diagrama a seguir ilustra as principais interações dos atores `Administrador` e `Cliente` com o sistema.

![Diagrama de Casos de Uso](https://github.com/matheusfolle/DAS-Academia-Sistema/blob/main/diagrama-uc.png?raw=true)

*(**Nota:** Para o link acima funcionar, você precisa subir o diagrama que você criou com o nome `diagrama-uc.png` para a pasta principal do seu repositório na aba `<> Code`.)*

---

### 2.2. Detalhamento do Caso de Uso

A seguir, detalhamos o Caso de Uso `Cadastrar Cliente` utilizando o formato tabular.

#### Caso de Uso: UC001 - Cadastrar Cliente

| Campo | Descrição |
| :--- | :--- |
| **Requisitos Relacionados** | US01 |
| **Descrição Detalhada** | Permite ao Administrador registrar um novo cliente na base de dados do sistema, coletando suas informações pessoais e objetivo. |
| **Pré-Condição** | O `Administrador` deve estar autenticado no sistema (RNF03). |
| **Pós-Condição de Sucesso** | O novo `Cliente` é criado e persistido na lista de clientes do sistema. |
| **Pós-Condição de Falha** | O sistema informa um erro (ex: formato de data inválido) e o cliente não é registrado. |
| **Atores Principais** | `Administrador` |
| **Atores Secundários** | N/A |
| **Gatilho (Trigger)** | `Administrador` seleciona a opção "1 - Cadastrar cliente" no Menu de Clientes. |

#### Fluxo Principal

| Passo | Ação |
| :--- | :--- |
| **01** | O `Administrador` seleciona a opção "1 - Cadastrar cliente" no menu (`CustomerView`). |
| **02** | O Sistema (`CustomerView`) solicita: "Nome do cliente: ". |
| **03** | O `Administrador` insere o nome. |
| **04** | O Sistema (`CustomerView`) solicita: "Data de nascimento (dd/MM/yyyy): ". |
| **05** | O `Administrador` insere a data de nascimento (ex: "10/05/1990"). |
| **06** | O Sistema (`CustomerView`) solicita: "Objetivo: 1 - Hipertrofia...". |
| **07** | O `Administrador` seleciona o número correspondente ao objetivo (ex: "1"). |
| **08** | O Sistema (`CustomerView`) invoca o `CustomerController` (método `registerCustomer`), passando os dados coletados. |
| **09** | O Sistema (`CustomerController`) instancia um novo objeto `Customer`, passando os dados e a lista de clientes (para geração do ID). |
| **10** | O Sistema (`CustomerController`) adiciona o novo objeto `Customer` à lista `customers`. |
| **11** | O Sistema (`CustomerView`) exibe a mensagem: "Cliente cadastrado com sucesso." |
| **12** | O caso de uso é finalizado. |

#### Fluxo Alternativo (A2.1 - Data em Formato Inválido)

| Passo | Ação |
| :--- | :--- |
| **05.1** | O `Administrador` insere uma data em formato inválido (ex: "10-05-1990"). |
| **05.2** | O Sistema (`CustomerView`) captura a exceção `DateTimeParseException` no bloco `try-catch`. |
| **05.3** | O Sistema (`CustomerView`) exibe a mensagem de erro: "Formato inválido. Use o formato dd/MM/yyyy." |
| **05.4** | O caso de uso é encerrado (ou retorna ao Passo 04, dependendo da implementação do loop). |