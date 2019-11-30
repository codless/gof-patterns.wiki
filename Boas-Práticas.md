Acordo de Time (Clean Code)

## Controllers

- se existir métodos  no **controller** que recebem chamdas do próprio **controller** existe uma forte  chance que esse método deveria está no **service**

- Evitar  implementar métodos no **controller** com condições ou verificações, caso  exista, a uma grande possibilidade de refatoração, esse método deve chamar pequenas solicitações no **Service** que faça essas verificações.

- Nunca injetar um **Controller** principalmente se esse **Controller** tiver um método com **@PostConstruct**, pode entrar em lopp e/ou fazer uma série de  verificações que a regra atual não necessite

  ## Nomes

- Siginativos

  Nomes que revelam seu objetivo 

  ```java
  private Contract contractActive;
  private Contract contractBlocked;
  private List<Contract> contracts; //Basta colocar no plural
  private List<Contract> contractsBlocked; //caso exista várias vamos só completando
  private List<Contract> contractsToRemove;
  ```

- Pronunciáveis

  ```java
  public class Contract{
      ...
  }
  
  public interface PaymentValidator{
      ...
  }
  ```

- Não exponha tudo

  ```java
  public class Contract{
   	
      private LocalDate dateRegister;
      private int durationTimeInDays;
      private String customerId;
      
  	public boolean isExpired(){
          ....
      }
      
      public boolean belongsToCustomer(String customerId){
          ...
      }
  }
  
  //using - 1
  Contract contractMain = getContractMain();
  
  for( String customerId : customersId ){
      
  	contractMain.belongsToCustumer(customerId);
  }
  
  //using 2
  if( contractMain.isExpired() ){
      //make this
  }
  
  ```

- Classe devem reecber nomes de substantivos como um **Cargo** dentro de uma empresa

  -  Cliente
  - Fornecedor
  - NotaFiscal
  - ItemNotaFiscal
  - Venda

- Métodos 

  - devem receber nomes de **ação** ou seja são **verbos**
    - notaFiscal.enviarRecibo();
    - venda.fecharPedido();

  - ser simples
  - extraia o máximo possivel em método privados
    - ajuda a reaproveitar código
  - Muitos níveis = muitas responsabilidades

  ```java
  public void valid(Contract contract){
      
      if(rule1()){
          
          if(rule2()){
              // make 
          }else{
              
              //make other think
          }
      }else{
          
         if(rule3()){
             
             //make other think
         } else{
             
             //make other think
         }
      }
  }
  ```

  - deve fazer apenas uma coisa

  - método deve ser lido com uma narrativa

    ```java
    public Contract createContracts(String customerId){
        
        if( customerNotContainsAnActiveContract(customerId) ){
            
            return new Contract(customerId);
        }
     
        /** tentar sempre responder o que aconteceu com a chamada*/
        /** Não retorne null */
        throw new ExceptionPersonalitie("Customer already contain a contract");
    }
    ```

  - ​	Evitar muitos argumentos

    - evitar argumento boolean, usar outros objetos para tirar uma conclusão

      ```java
      //bad
      public void contrac(boolean withDependent){
       	doSomeThing();
          if(withDependent){
              
              doOtherdoSomeThing();
          } 
      }
      
      //good
      public void contracWithDependent(){
          doSomeThing();
          doOtherdoSomeThing();
      }
      
      public void contracWithoutDependent(){
          doSomeThing();
      }
      
      ```

      **DRY**

## Estrutura de Dados

um método **M** de uma classe **C** só conhece:

- Método de **C**
- Objetos criados por **M**	
- Objetos passados como argumentos para **M**
- Objetos em variáveis de Instancia de **C**