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

---

### Recorte 2: A Transição (View -> Controller)

O segundo recorte é a linha-chave onde a **View** finaliza seu trabalho e aciona o **Controller**, passando os dados que acabou de coletar. Note que a `View` não sabe *o que* o Controller fará com esses dados.

**Arquivo:** `src/view/CustomerView.java` (continuação do `case "1":`)

```java
    // ... (continuação do código acima) ...

    // --- ESTA É A TRANSIÇÃO DA CAMADA 1 PARA A CAMADA 2 ---
    controller.registerCustomer(nome, nascimento, objetivo);
    
    System.out.println("Cliente cadastrado com sucesso.");
    break;

---

### Recorte 3: O Controller (Controller -> Model)

O terceiro recorte é o método `registerCustomer` dentro da classe `CustomerController.java`. Ele mostra o **Controller** recebendo os dados da `View`, orquestrando a lógica de negócio e manipulando o **Model**:

1.  Ele instancia um novo objeto `Customer` (o **Model**).
2.  Ele persiste o novo objeto na lista `customers`.

**Arquivo:** `src/controller/CustomerController.java`

```java
public class CustomerController {
    private ArrayList customers;

    public CustomerController(ArrayList listOfCustomers) {
        this.customers = (listOfCustomers != null) ? listOfCustomers : new ArrayList();
    }

    // --- ESTA É A LÓGICA DA CAMADA 2 MANIPULANDO A CAMADA 3 ---
    public void registerCustomer(String name, LocalDate birthDate, Objective objective) {
        Customer c = new Customer(customers, name, birthDate, objective);
        customers.add(c);
    }

    // ... (outros métodos do controller) ...
}