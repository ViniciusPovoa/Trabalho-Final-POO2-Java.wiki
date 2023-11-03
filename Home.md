
***
> ![easyparkingremovido (1)](https://github.com/ViniciusPovoa/Trabalho-Final-POO2-Java/assets/111245979/5d03d85d-0c35-47a0-9c21-0a35f62f9f03)





#  •	01 – Introdução:

- O EasyParking é um software criado com o objetivo de simplificar a gestão de estacionamentos. Foi desenvolvido por Vinícius Horácio Marques Póvoa e Diogo Miranda Silva, ambos alunos da UFU. Com esse software, é possível registrar os dados dos clientes, fazer edições quando necessário e calcular o valor que o cliente deve pagar de forma eficiente e conveniente. O próprio sistema calcula o valor conforme o tempo utilizado no estacionamento, facilitando assim no gerenciamento do estacionamento.

- Escolhemos esse sistema para desenvolver para promover a tecnologia, desenvolvendo um software que demonstra um interesse em adotar tecnologia avançada para resolver problemas do mundo real, contribuindo para a modernização do setor de estacionamentos, reduzindo assim a burocracia, pois ele simplifica a quantidade papéis e a administração manual, tornando assim o processo mais eficiente e ecológico.

> Acima: Tela Inicial – EasyPark

![image](https://github.com/ViniciusPovoa/Trabalho-Final-POO2-Java/assets/111245979/a672e38f-d388-47af-a310-c41adb61563c)






> Tela de Cadastro:

![image](https://github.com/ViniciusPovoa/Trabalho-Final-POO2-Java/assets/111245979/4f38286f-b5b7-4f49-8c03-13c64bc12a00)




> Tela com o TicketGerado:

![image](https://github.com/ViniciusPovoa/Trabalho-Final-POO2-Java/assets/111245979/21b156bd-9b80-4c70-8556-962dd3b01d74)
> Tela de Edição de Dados Cadastrais: (mesma interface do Cadastro, entretanto, com dados já preenchidos para edição)




![image](https://github.com/ViniciusPovoa/Trabalho-Final-POO2-Java/assets/111245979/c1c11a7a-ac51-4d75-8baa-ba0cb4febeea)
> Tela de Finalização com dados do Cliente:




![image](https://github.com/ViniciusPovoa/Trabalho-Final-POO2-Java/assets/111245979/5c9a9e81-e137-43b7-a63a-804e9ec4d102)
> Essas são as interfaces do projeto.



#	02 – Padrões de Projeto
- Utilizamos em nosso projeto diversos Padrões de Projeto, com o objetivo de tornar o software mais extensível e flexível à mudanças futuras, bem como, seguir boas práticas de programação.

### Factory Abstract
- O padrão Factory foi utilizado para a criação de novos objetos do tipo Moto e Carro, tornando assim um código com menor acoplamento e com mais encapsulamento, visto que o padrão Factory ajuda a encapsular a criação de objetos e facilitando a reutilização do código.

Criamos primeiro uma Interface VeiculoFactory que contém o método ‘criarVeiculo’

public interface VeiculoFactory {
    Veiculo criarVeiculo(String nomeCondutor, String horaEntrada, String placaCarro);
}
 
Após isso, cada Objeto do Tipo Carro ou Moto, implementava essa interface através do @Override.


CarroFactory Implementando a Interface VeiculoFactory:

public class CarroFactory implements VeiculoFactory {
  
       @Override
    public Veiculo criarVeiculo(String nomeCondutor, String horaEntrada, String placaCarro) {
        return new Carro(nomeCondutor, horaEntrada, placaCarro);
    }

MotoFactory Implementando a Interface VeiculoFactory:

    @Override
    public Veiculo criarVeiculo(String nomeCondutor, String horaEntrada, String placaCarro) {
        return new Moto(nomeCondutor, horaEntrada, placaCarro);
    }
}

### Singleton
- O padrão Singleton foi utilizado para a criação de uma única instância  da TelaInicial, isso garante que independente de quantas vezes chamarmos o método da classe Singleton ‘getInstance()’, sempre obteremos a mesma instância de ‘Tela Inicial’. 

public class TelaInicialSingleton {
    private static TelaInicial telaInicial;

    public static TelaInicial getInstance() {
        if (telaInicial == null) {
            telaInicial = new TelaInicial();
        }
        return telaInicial;
    }
}

Classe Estacionamento iniciando uma instância de TelaInicial com Singleton: 

        public static void main(String args[]) {
         TelaInicial telaInicial = TelaInicialSingleton.getInstance();

###  Visitor
- O padrão Visitor foi utilizado para gerarmos um TicketDialog, através do Visitor, é permitido a funcionalidade de coleta de informações das classes Carro e Moto, sem modificar essas classes diretamente, e essas informações são obtidas para a classe TicketDialog poder extrair e criar um ‘Ticket’.

Classe Abstrata Veículo com método accept:

    public abstract void accept(VeiculoVisitor visitor);

Interface VeiculoVisitor:
public interface VeiculoVisitor {
    void visit(Carro carro);
    void visit(Moto moto);
    
    String getNomeCondutor(); 
    String getAutomovel();
    String getPlacaVeiculo(); 
    String getHoraEntrada();
}

Classe Concreta VeiculoInfoVisitor que implementa VeiculoVisitor, ela obtem os dados para setar no TicketDialog:

public class VeiculoInfoVisitor implements VeiculoVisitor {
    private String nomeCondutor;
    private String automovel;
    private String placaVeiculo;
    private String horaEntrada;

    @Override
    public void visit(Carro carro) {
        nomeCondutor = carro.getNomeCondutor();
        automovel = carro.getAutomovel();
        placaVeiculo = carro.getPlacaVeiculo();
        horaEntrada = carro.getHoraEntrada();
    }

    @Override
    public void visit(Moto moto) {
        nomeCondutor = moto.getNomeCondutor();
        automovel = moto.getAutomovel();
        placaVeiculo = moto.getPlacaVeiculo();
        horaEntrada = moto.getHoraEntrada();
    }

- Na classe Veículo, que é abstrata, temos um método Accept, que aceita um Objeto como parâmetro

   public abstract void accept(VeiculoVisitor visitor);

-  Cada classe Carro, Moto, são as classes que representam os objetos que podem ser visitados, e cada uma contém um método accept

    public void accept(VeiculoVisitor visitor) {
        visitor.visit(this);
    }









***
