## 5. Protótipo da Arquitetura (Item 7)

Esta seção apresenta o protótipo de código que demonstra a transição entre as camadas da arquitetura **Model-View-Controller (MVC)**, conforme solicitado.

O fluxo demonstrado é o do Caso de Uso `UC001 - Cadastrar Cliente`. Os três recortes de código a seguir mostram como a responsabilidade é passada da `View` para o `Controller` e, finalmente, para o `Model`.

---

### Recorte 1: A View (Interação com Usuário)

O primeiro recorte, da classe `CustomerView.java`, mostra a camada **View** interagindo com o usuário. Ela é responsável por exibir o menu, capturar a entrada (`Scanner`) e coletar os dados, sem possuir qualquer regra de negócio.

**Arquivo:** `src/view/CustomerView.java` (dentro do `case "1":`)

```java
case "1":
    System.out.print("Nome do cliente: ");
    String nome = entry.nextLine();

    System.out.print("Data de nascimento (dd/MM/yyyy): ");
    LocalDate nascimento = null;
    DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    try {
        nascimento = LocalDate.parse(entry.nextLine(), formatter);
    } catch (DateTimeParseException e) {
        System.out.println("Formato inválido. Use o formato dd/MM/yyyy.");
        // ... (bloco catch) ...
    }

    System.out.println("Objetivo: 1 - Hipertrofia  2 - Emagrecimento  3 - Condicionamento  4 - Saúde Geral");
    int opObj = Integer.parseInt(entry.nextLine());
    Objective objetivo;
    switch (opObj) {
        // ... (bloco switch para 'objetivo') ...
        default:
            objetivo = Objective.HYPERTROPHY;
            break;
    }