## 📌 Descrição dos Padrões Utilizados  

1. Singleton

> O padrão de projeto Singleton é utilizado para garantir que determinadas classes possuam apenas uma instância durante a execução da aplicação. No projeto desenvolvido, esse padrão foi aplicado na classe ConfigurationManager, que gerencia as configurações globais da aplicação como nome, versão e modo de depuração, assegurando que apenas uma instância seja utilizada e compartilhada pelas demais partes do sistema.

2. Factory

> Já o padrão Factory é utilizado para criar objetos sem expor a lógica de criação ao cliente e se referir ao objeto recém-criado usando uma interface comum. No projeto, esse padrão foi implementado através da classe PinFactory, que encapsula a lógica de criação de diferentes tipos de pins, permitindo que o código cliente crie pins sem conhecer os detalhes específicos de sua implementação.

3. Strategy

> O padrão Strategy é aplicado para definir diferentes algoritmos de ordenação de pins, permitindo que o usuário escolha visualizar pins por diferentes critérios. No projeto, foi implementado através da interface SortingStrategy com implementações concretas como DateStrategy e PopularityStrategy, possibilitando a troca dinâmica dessas estratégias de ordenação sem modificar a estrutura das classes principais.

4. Observer

> Empregado para permitir que diferentes partes do sistema sejam notificadas automaticamente quando determinadas ações ocorrem. No projeto, o padrão Observer foi implementado através das interfaces PinObserver e PinSubject, com implementações concretas como ActivityLogObserver e PinNotificationService, permitindo que componentes sejam notificados quando ações relacionadas aos pins ocorrem, melhorando a comunicação entre os componentes de forma desacoplada.

5. Decorator

> O padrão Decorator foi utilizado para estender a funcionalidade de pins de forma dinâmica sem alterar sua estrutura principal. Implementado com a interface PinComponent e decoradores como FeaturedPinDecorator e SocialSharingDecorator, este padrão permite adicionar comportamentos como destaque ou funcionalidades de compartilhamento social aos pins básicos em tempo de execução.

---

## 📌 Exemplos de Código  

### 📖 Padrão: **Singleton** 

Implementado na classe **ConfigurationManager** para garantir uma única instância das configurações da aplicação.

```javascript
public class ConfigurationManager {
  private static ConfigurationManager instance;
  private String appName;
  private String version;
  private boolean debugMode;
  
  private ConfigurationManager() {
    this.appName = "Pinboard";
    this.version = "1.0.0";
    this.debugMode = false;
  }
  
  public static synchronized ConfigurationManager getInstance() {
    if (instance == null) {
      instance = new ConfigurationManager();
    }
    return instance;
  }
  
  // Getters e setters
}
```
Em nossa implementação do padrão Singleton no ConfigurationManager, optamos por utilizar o método getInstance() sincronizado para garantir thread-safety em ambientes multithread. Um dos desafios que enfrentamos foi determinar quais configurações realmente precisavam ser centralizadas em uma única instância. Decidimos manter apenas configurações globais essenciais como nome da aplicação, versão e modo de depuração, evitando sobrecarregar esta classe com responsabilidades adicionais.

---

### 📖 Padrão: Factory (para Criação de Layouts)

Implementado nas classes `BoardLayoutFactory` e `LayoutFactory` para criar diferentes tipos de layouts (grid, lista e masonry) sem expor os detalhes de implementação.

```javascript
public class BoardLayoutFactory {

  public static BoardLayout createLayout(String type) {
    return switch (type.toLowerCase()) {
      case "grid" -> new BoardGridLayout();
      case "list" -> new BoardListLayout();
      case "masonry" -> new BoardMasonryLayout();
      default -> new BoardGridLayout(); // Layout padrão
    };
  }
}

public class LayoutFactory {

  public static PinLayout createLayout(String type) {
    return switch (type.toLowerCase()) {
      case "grid" -> new GridLayout();
      case "list" -> new ListLayout();
      case "masonry" -> new MasonryLayout();
      default -> new GridLayout(); // Layout padrão
    };
  }
}
```

Ao implementar o padrão Factory para os layouts, enfrentamos o desafio de manter a flexibilidade para diferentes tipos de exibição (grid, lista e masonry). Nossa solução atual com switch oferece um bom equilíbrio entre simplicidade e extensibilidade, permitindo fácil adição de novos layouts no futuro. Embora a abordagem com switch seja eficiente para os casos atuais, podemos considerar em versões futuras a implementação de um sistema baseado em registro ou reflexão para reduzir ainda mais o acoplamento e facilitar a extensão do sistema.

---

### 📖 Padrão: Strategy
Implementado através da interface SortingStrategy e classes concretas para diferentes estratégias de ordenação.

```javascript
public interface SortingStrategy {
  <T> List<T> sort(List<T> items);
  String getDescription();
}

public class DateStrategy implements SortingStrategy {
  @Override
  public <T> List<T> sort(List<T> items) {
    return items.stream()
        .sorted((o1, o2) -> {
          if (o1 instanceof Pin && o2 instanceof Pin) 
              return ((Pin) o2).getCreatedAt().compareTo(((Pin) o1).getCreatedAt());
          return 0;
        })
        .collect(Collectors.toList());
  }
  
  @Override
  public String getDescription() {
    return "Ordenar por Data";
  }
}
```
A implementação do padrão Strategy para ordenação nos trouxe bastante flexibilidade ao sistema. Um dos desafios que enfrentamos foi tornar as estratégias genéricas o suficiente para trabalhar com diferentes tipos de coleções, mas específicas o suficiente para ordenar corretamente os pins. Decidimos usar generics com verificação de tipo em tempo de execução, o que não é ideal em termos de design, mas foi uma solução prática para nosso caso de uso. No futuro, pretendemos refinar esta abordagem para melhorar a segurança de tipos.

---

### 📖 Padrão: Observer
Implementado para notificar componentes sobre alterações nos pins.

```javascript
public interface PinObserver {
  void update(String message, Long pinId);
}

public interface PinSubject {
  void registerObserver(PinObserver observer);
  void removeObserver(PinObserver observer);
  void notifyObservers(String message, Long pinId);
}

@Service
public class PinNotificationService implements PinSubject {
  private List<PinObserver> observers = new ArrayList<>();
  
  @Override
  public void registerObserver(PinObserver observer) {
    observers.add(observer);
  }
  
  @Override
  public void removeObserver(PinObserver observer) {
    observers.remove(observer);
  }
  
  @Override
  public void notifyObservers(String message, Long pinId) {
    for (PinObserver observer : observers) {
      observer.update(message, pinId);
    }
  }
}
```
Nossa implementação do padrão Observer com o PinNotificationService apresentou desafios interessantes, especialmente em relação ao gerenciamento do ciclo de vida dos observadores. Utilizamos a anotação @Service do Spring para garantir que o serviço fosse um singleton gerenciado pelo container, simplificando o registro de observadores. Um aspecto que consideramos crítico foi a definição da granularidade das notificações - optamos por notificações em nível de pin com identificadores específicos, em vez de notificações mais genéricas, para permitir um tratamento mais preciso pelos observadores.

---

### 📖 Padrão: Decorator

Implementado para estender funcionalidades de pins dinamicamente.

```javascript
public interface PinComponent {
  String render();
  int getLikes();
}

public class FeaturedPinDecorator extends PinDecorator {
  public FeaturedPinDecorator(PinComponent decoratedPin) {
    super(decoratedPin);
  }
  
  @Override
  public String render() {
    return "<div class='pin featured'>" +
           "<div class='featured-badge'><i class='fa fa-star'></i> Destaque</div>" +
           decoratedPin.render().replace("<div class='pin'>", "");
  }
}
```

Na implementação do padrão Decorator para estender as funcionalidades visuais dos pins, encontramos desafios relacionados à composição de múltiplos decoradores. O principal foi garantir que a ordem de aplicação dos decoradores mantivesse a integridade do HTML gerado. Como cada decorador manipula diretamente a estrutura do markup, tivemos que ser cuidadosos com a sequência de substituições de strings. Em uma próxima iteração, estamos considerando migrar para uma abordagem baseada em componentes com estrutura em árvore, que seria mais adequada para representar estruturas de UI aninhadas.
