## 4. Arquitetura e Padrões de Projeto

Esta seção detalha as decisões de design do sistema, justificando a escolha da arquitetura (Item 5) e os Padrões de Projeto (Item 6) aplicados.

### 4.1. Justificativa da Arquitetura (MVC)

O sistema foi projetado utilizando o padrão arquitetural **Model-View-Controller (MVC)**.

A escolha pelo MVC se baseia principalmente no Requisito Não Funcional de **Manutenibilidade (RNF02)**. O objetivo era construir um sistema com **baixo acoplamento** entre os componentes, facilitando futuras evoluções.

No padrão MVC:
* O **Model** (ex: classes `Customer`, `Training`) encapsula os dados e as regras de negócio, sem ter conhecimento de como será exibido.
* A **View** (ex: classes `CustomerView`, `ExerciseView`) é responsável por toda a interação com o usuário (no nosso caso, o console), sem conter regras de negócio.
* O **Controller** (ex: `CustomerController`) atua como o intermediário, recebendo requisições da `View` e manipulando o `Model` para responder.

A principal vantagem desta separação é a flexibilidade. Conforme o RNF02, se no futuro decidirmos substituir a `View` atual (console `System.out.println`) por uma interface Web (HTML/CSS), **nenhuma alteração seria necessária no `Model`**. Apenas o `Controller` seria ajustado para se comunicar com a nova `View`, provando o baixo acoplamento e a alta manutenibilidade da arquitetura.

#### Análise Comparativa: MVC vs. Microsserviços

Durante a defesa, pode ser questionado por que não utilizamos uma arquitetura mais moderna, como Microsserviços.

Embora Microsserviços ofereçam alta escalabilidade e tolerância a falhas, sua adoção traria uma complexidade de infraestrutura (gerenciamento de rede, deploy de múltiplos serviços, consistência de dados) desnecessária para o escopo deste projeto.

Para um sistema de gerenciador de academia (provavelmente de pequeno ou médio porte), a arquitetura MVC já atende plenamente aos requisitos de manutenibilidade e desempenho (RNF01), representando uma solução mais simples, coesa e robusta para o problema proposto.

---

### 4.2. Padrões de Projeto (GOF) Aplicados

Conforme solicitado (Item 6), selecionamos um conjunto de padrões de projeto (GOF) que se aplicam ou poderiam se aplicar ao sistema para resolver problemas comuns de design.

#### 1. Factory Method (Método de Fábrica)
* **Onde se aplica:** Na classe `TrainingFactory`.
* **Justificativa:** O sistema possui diferentes tipos de treinos (`TrainingByInnerGym`, `TrainingByInternet`, `TrainingByPersonal`), que são "filhos" da classe `Training`. O padrão **Factory Method** é usado aqui para encapsular a lógica de criação desses objetos. O `Controller` não precisa saber *como* criar um treino específico; ele apenas pede à `TrainingFactory`: "me dê um treino do tipo 'Internet'", e a fábrica cuida da instanciação correta.

#### 2. Singleton (Instância Única)
* **Onde se aplica:** (Fictício, conforme permissão) Em uma classe `DatabaseConnection.java`.
* **Justificativa:** Para gerenciar o acesso ao banco de dados, o padrão **Singleton** garantiria que *apenas uma instância* da conexão com o banco fosse criada e compartilhada por todo o sistema. Isso economiza recursos (evitando abrir e fechar múltiplas conexões) e previne inconsistências de dados.

#### 3. Adapter (Adaptador)
* **Onde se aplica:** (Fictício, conforme permissão) Em uma classe `CatracaLegadaAdapter.java`.
* **Justificativa:** Se o nosso sistema precisasse se integrar a um hardware legado (como uma catraca de academia com uma API antiga e incompatível), usaríamos um **Adapter**. Ele atuaria como um "tradutor", convertendo as chamadas do nosso `Controller` moderno para o formato que a API antiga da catraca entende, permitindo que sistemas incompatíveis trabalhem juntos.

#### 4. Composite (Composto)
* **Onde se aplica:** Na relação entre `Training` e `Exercise`.
* **Justificativa:** O padrão **Composite** permite tratar objetos individuais (um `Exercise`) e composições de objetos (uma `List<Exercise>`) da mesma maneira. No nosso sistema, uma classe `Training` é um "composto" que possui uma `List<Exercise>` (as "partes"). Esse padrão facilita a manipulação de estruturas em árvore (ex: um treino é feito de exercícios), permitindo que um `Training` calcule sua duração total simplesmente somando a duração de suas partes.