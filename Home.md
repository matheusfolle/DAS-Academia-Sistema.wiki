# Projeto de Arquitetura de Software - Sistema de Academia

Este documento representa o Documento de Arquitetura de Software (DAS) para o Sistema Gerenciador de Academia, como parte da avaliação da disciplina de Arquitetura de Software.

## 👥 Integrantes

* **RGM 8838988879:** Matheus Gustavo Saldanha Folle
* **RGM 8838693500:** Matheus Müller dos Santos
* **RGM 38263297:** Kalil Maciel Pock

---

## 1. Requisitos

Nesta seção, detalhamos os requisitos do sistema através de Estórias de Usuário (para uma visão ágil) e Requisitos Não Funcionais (para guiar as decisões de arquitetura).

---

### 1.1. Estórias do Usuário (US)

As estórias a seguir descrevem as funcionalidades do sistema sob a perspectiva dos atores que o utilizam, seguindo o formato: "Como [ator], eu quero [ação] para que [benefício]".

#### Ator: Administrador (Gerente/Instrutor)

* **US01:** Como **Administrador**, eu quero **cadastrar um novo cliente** no sistema, informando seus dados pessoais e objetivo (ex: Hipertrofia), para que ele possa ter um registro e montar seus treinos.
* **US02:** Como **Administrador**, eu quero **listar todos os clientes cadastrados**, para ter uma visão geral de quem está ativo na academia.
* **US03:** Como **Administrador**, eu quero **buscar um cliente específico por ID**, para consultar ou atualizar suas informações rapidamente.
* **US04:** Como **Administrador**, eu quero **remover o cadastro de um cliente**, para manter a base de dados atualizada com alunos ativos.
* **US05:** Como **Administrador**, eu quero **cadastrar um novo exercício** na base do sistema, para que ele fique disponível na montagem de treinos.
* **US06:** Como **Administrador**, eu quero **listar todos os exercícios disponíveis**, para gerenciar o catálogo de atividades da academia.
* **US07:** Como **Administrador**, eu quero **remover um exercício obsoleto**, para manter o catálogo de exercícios relevante.

#### Ator: Cliente (Aluno)

* **US08:** Como **Cliente**, eu quero **montar um novo treino**, selecionando exercícios do catálogo, para organizar minha rotina de atividades.
* **US09:** Como **Cliente**, eu quero **consultar meus treinos salvos**, para poder executá-los na academia.
* **US10:** Como **Cliente**, eu quero **remover um treino antigo**, para manter minha lista de treinos atualizada com meus objetivos.
* **US11:** Como **Cliente**, eu quero **adicionar exercícios a um treino existente**, para ajustar ou evoluir minha rotina.
* **US12:** Como **Cliente**, eu quero **remover exercícios de um treino existente**, para modificar minha rotina.

---

### 1.2. Requisitos Não Funcionais (RNF)

Os seguintes requisitos descrevem os atributos de qualidade e restrições técnicas do sistema, que influenciam diretamente a escolha da arquitetura.

* **RNF01 (Desempenho):** O sistema deve responder a consultas (como listar clientes ou exercícios) em menos de 2 segundos, mesmo com um aumento no volume de dados.
* **RNF02 (Manutenibilidade):** A arquitetura do sistema deve permitir fácil manutenção e evolução. Deve ser possível alterar a interface do usuário (ex: de console para web) com o mínimo impacto possível nas regras de negócio. (Justificativa para o Baixo Acoplamento do MVC).
* **RNF03 (Segurança):** O acesso às funções de gerenciamento (Manter Cliente, Manter Exercício) deve ser restrito a usuários autenticados com o perfil de `Administrador`.
* **RNF04 (Disponibilidade):** O sistema deve ter uma disponibilidade de 99%, garantindo que possa ser acessado por clientes e administradores durante o horário de funcionamento da academia.
* **RNF05 (Usabilidade):** O sistema deve ter menus claros e um fluxo de navegação intuitivo, minimizando a curva de aprendizado para novos administradores.