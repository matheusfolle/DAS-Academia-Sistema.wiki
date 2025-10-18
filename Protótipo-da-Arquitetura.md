## 5. Protótipo da Arquitetura (Item 7)

Esta seção apresenta o protótipo de código que demonstra a transição entre as camadas da arquitetura **Model-View-Controller (MVC)**.

O fluxo demonstrado é o do Caso de Uso `UC001 - Cadastrar Cliente`. Conforme a solicitação do professor por "prints" ou "recortes", usaremos **três screenshots (imagens)** do código-fonte para ilustrar a sequência exata da transição entre as camadas.

---

### Recorte 1: A View (Interação com Usuário)

O primeiro print, da classe `CustomerView.java`, mostra a camada **View** interagindo com o usuário. Ela é responsável por exibir o menu, capturar a entrada (`Scanner`) e coletar os dados, sem possuir qualquer regra de negócio.

<img width="1888" height="1062" alt="Screenshot 2025-10-17 at 5 16 35 pm" src="https://github.com/user-attachments/assets/5672cdd5-9b2b-4b24-858c-573860077ee9" />

---

### Recorte 2: A Transição (View -> Controller)

O segundo print mostra a linha-chave onde a **View** (ainda na `CustomerView.java`) finaliza seu trabalho e aciona o **Controller**, passando os dados que acabou de coletar. Esta é a fronteira exata entre a primeira e a segunda camada da arquitetura.

<img width="1888" height="1062" alt="Screenshot 2025-10-17 at 5 19 43 pm" src="https://github.com/user-attachments/assets/53261f1b-7952-4c15-83cd-cfe64d9fe994" />

---

### Recorte 3: O Controller (Controller -> Model)

O terceiro print é do método `registerCustomer` dentro da classe `CustomerController.java`. Ele mostra o **Controller** recebendo os dados da `View`, orquestrando a lógica de negócio e manipulando o **Model**: ele instancia um novo objeto `Customer` e o persiste na lista `customers`.

<img width="1888" height="1062" alt="Screenshot 2025-10-17 at 5 20 34 pm" src="https://github.com/user-attachments/assets/8b3bd6a8-29ce-4b00-9df2-35f0f165d9f9" />
