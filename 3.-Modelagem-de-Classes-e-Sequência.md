## 3. Modelagem de Classes e Sequência

Esta seção apresenta os artefatos visuais que detalham a estrutura de dados (Diagrama de Classes) e o fluxo de interação (Diagrama de Sequência) da arquitetura MVC.

### 3.1. Diagrama de Classes (Modelo)

Conforme as boas práticas de MVC e a solicitação do professor, o diagrama de classes foca exclusivamente nas classes que compõem o **Modelo (Model)** do sistema. As classes de `View` e `Controller` foram omitidas intencionalmente para não poluir o diagrama e focar na estrutura de dados e regras de negócio.

<img width="841" height="651" alt="dgdeclasses" src="https://github.com/user-attachments/assets/962418a9-2b6b-4f40-8f0a-2a1e9a68b860" />

**Legenda dos Relacionamentos:**
* **Generalização:** As classes `TrainingBy...` herdam da classe `Training`.
* **Associação 1..*:** Um `Customer` pode ter vários `Training` (0..*), e um `Training` é composto por vários `Exercise` (1..*).
* **Dependência (uso):** As classes principais utilizam os Enums `Objective`, `TrainingType` e `MuscleGroup`.

---

### 3.2. Diagrama de Sequência (UC001 - Cadastrar Cliente)

O diagrama a seguir detalha o fluxo de interação do Caso de Uso `Cadastrar Cliente`. Ele demonstra a separação de responsabilidades da arquitetura MVC:

1.  A `View` (`CustomerView`) é responsável por capturar os dados do ator.
2.  A `View` aciona o `Controller` (`CustomerController`), passando os dados.
3.  O `Controller` orquestra a lógica: ele instancia o `Model` (`Customer`) e o persiste (na lista `customers`).
4.  O `Controller` não devolve dados complexos para a `View`, apenas confirma a operação.

Note a seta de retorno pontilhada (passo 5), que representa o **retorno de dados** (a instância `c` do novo cliente) do `Model` para o `Controller`, conforme solicitado nos requisitos da disciplina.

<img width="811" height="681" alt="dgdesequencia" src="https://github.com/user-attachments/assets/81f3862d-3d18-4211-a90e-cb070e785ba5" />

