
***
> ![easyparkingremovido (1)](https://github.com/ViniciusPovoa/Trabalho-Final-POO2-Java/assets/111245979/5d03d85d-0c35-47a0-9c21-0a35f62f9f03)





#  •	01 – Introdução:

- O EasyParking é um software criado com o objetivo de simplificar a gestão de estacionamentos. Foi desenvolvido por Vinícius Horácio Marques Póvoa e Diogo Miranda Silva, ambos alunos da UFU. Com esse software, é possível registrar os dados dos clientes, fazer edições quando necessário e calcular o valor que o cliente deve pagar de forma eficiente e conveniente. O próprio sistema calcula o valor conforme o tempo utilizado no estacionamento, facilitando assim no gerenciamento do estacionamento.

- Escolhemos esse sistema para desenvolver para promover a tecnologia, desenvolvendo um software que demonstra um interesse em adotar tecnologia avançada para resolver problemas do mundo real, contribuindo para a modernização do setor de estacionamentos, reduzindo assim a burocracia, pois ele simplifica a quantidade papéis e a administração manual, tornando assim o processo mais eficiente e ecológico.

> Tela Inicial – EasyParking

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


###  Observer

O padrão Observer foi usado no nosso software para observar todas mudanças que ocorrerem nas informações do veículo (nome, tipo de automóvel, placa...) e caso necessário adicionar um novo observador e notificar os observadores existentes quais foram essas mudanças (nesse caso, o Observado é a própria classe Veículo).

- Interface VeiculoObserver que implementa o método veiculoAtualizado que irá atualizar informações do veículo:

public interface VeiculoObserver {
    void veiculoAtualizado(String nome, String tipo, String placa, String hora);
}

- A classe abstrata Veiculo implementa os métodos adicionarObservador e notificarObservadores de acordo com o sistema, e implementa também o método atualizarVeiculo que atualiza as informações do veículo e notifica os observadores dessas mudanças

public void adicionarObservador(VeiculoObserver observador) {
        observadores.add(observador);
    }

    public void atualizarVeiculo(String nome, String tipo, String placa, String hora) {
        this.nomeCondutor = nome;
        this.automovel = tipo;
        this.placaCarro = placa;
        this.horaEntrada = hora;
        notificarObservadores();
    }

    private void notificarObservadores() {
        for (VeiculoObserver observador : observadores) {
            observador.veiculoAtualizado(nomeCondutor, automovel, placaCarro, horaEntrada);
        }
    }


###  Strategy

Usamos o padrão Strategy para podermos implementar diferentes estratégias de pagamento de acordo com cada tipo de Veículo. Por exemplo, o veículo Carro terá um calculo de valor do pagamento diferente do veículo Moto, dessa forma podemos diferenciar esses pagamentos de forma simples, e torna fácil também de adicionar novos cálculos de pagamentos caso sejam adicionados novos tipos de veículos (Exemplo: caso seja adicionado o veículo Caminhão, basta implementar o método de calcular pagamento do Strategy e modifica-lo da forma que for necessário para o pagamento do caminhão



- Interface PagamentoStrategy que implementa o método calcularPagamento que será usado pelos diferentes tipos de veículos

public interface PagamentoStrategy {
    
    double calcularPagamento(String horasUtilizadas, String minutosUtilizados);
}

- Classes CarroPagamentoStrategy e MotoPagamentoStrategy que implementam a interface PagamentoStrategy e modificam o método calcularPagamento de acordo com os sesu requisitos específicos



public class CarroPagamentoStrategy implements PagamentoStrategy {
    
    
    @Override
    public double calcularPagamento(String horasUtilizadas, String minutosUtilizados) {
        int horas = Integer.parseInt(horasUtilizadas);
        int minutos = Integer.parseInt(minutosUtilizados);

        // Converter o tempo total em minutos
        int tempoTotalMin = horas * 60 + minutos;

        double valor = 0.0;

        // Lógica de cálculo para carros
        if (tempoTotalMin < 60) {
            valor = 2.00;
        } else if (tempoTotalMin == 60) {
            valor = 4.00;
        } else if (tempoTotalMin > 60 && tempoTotalMin < 120) {
            valor = 6.00;
        } else {
            // Cálculo adicional, se necessário
            valor = tempoTotalMin * 0.066;
        }

        return valor;
    }
}


public class MotoPagamentoStrategy implements PagamentoStrategy {


    @Override
    public double calcularPagamento(String horasUtilizadas, String minutosUtilizados) {
        int horas = Integer.parseInt(horasUtilizadas);
        int minutos = Integer.parseInt(minutosUtilizados);

        // converte o tempo total em minutos
        int tempoTotalMin = horas * 60 + minutos;

        double valor = 0.0;

 
        if (tempoTotalMin < 60) {
            valor = 1.00;
        } else if (tempoTotalMin == 60) {
            valor = 2.00;
        } else if (tempoTotalMin > 60 && tempoTotalMin < 120) {
            valor = 3.00;
        } else {

            valor = tempoTotalMin * 0.033;
        }

        return valor;
    }
}

- Depois na classe TelaInicial instanciamos um objeto Pagamento Strategy e usamos ele pra se adequar com o tipo de pagamento de cada tipo de veículo
PagamentoStrategy strategy;

            // Verifica o tipo de veículo e define a estratégia apropriada
            if (carroSelecionado instanceof Carro) {
                strategy = new CarroPagamentoStrategy();
            } else if (carroSelecionado instanceof Moto) {
                strategy = new MotoPagamentoStrategy();
            } else {
                // Caso padrão, defina uma estratégia padrão ou trate o erro de alguma forma
                strategy = null; // Defina a estratégia padrão ou trate o erro de outra forma
            }






***
