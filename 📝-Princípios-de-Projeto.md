## 📌 Descrição dos Princípios Utilizados  

1. Responsabilidade Única 

> O Princípio da Responsabilidade Única (SRP) estabelece que uma classe deve ter apenas um motivo para mudar, ou seja, deve ser responsável por uma única parte da funcionalidade do sistema. Isso facilita a manutenção, o entendimento e a reutilização do código, evitando que alterações em um comportamento afetem indevidamente outros. No projeto, isso é evidenciado pela separação clara de responsabilidades entre as classes que gerenciam configurações, criam pins e implementam estratégias de ordenação, facilitando a manutenção e reutilização do código.

2. Aberto/Fechado

> O Princípio Aberto/Fechado (OCP) define que as classes devem estar abertas para extensão, mas fechadas para modificação, permitindo que novas funcionalidades sejam adicionadas por meio de heranças ou composição. No projeto, este princípio é aplicado através do uso de padrões como Strategy e Decorator, permitindo que novas estratégias de ordenação e funcionalidades de pins sejam adicionadas sem modificar o código existente, reduzindo riscos de erros em partes estáveis do sistema.

3. Substituição de Liskov

> O Princípio de Substituição de Liskov (LSP) afirma que objetos de uma classe derivada devem poder substituir objetos da classe base sem alterar o comportamento esperado do sistema. No projeto, isso é demonstrado na hierarquia dos diferentes tipos de pins (ImagePin, VideoPin, ArticlePin) que podem ser usados de forma polimórfica em qualquer contexto que espere um objeto do tipo Pin, garantindo a integridade do sistema.

4.  Inversão de Dependência

> O Princípio de Inversão de Dependência (DIP) orienta que módulos de alto nível não devem depender de módulos de baixo nível, ambos devem depender de abstrações. No projeto, isso é implementado através do uso de interfaces como PinComponent, PinObserver e SortingStrategy, permitindo que os componentes de alto nível trabalhem com abstrações em vez de implementações concretas, tornando o sistema mais flexível e desacoplado.

5. Demeter

> A Lei de Demeter (LoD) recomenda que um objeto deve se comunicar apenas com seus objetos diretamente associados. No projeto, isso é observado na forma como os componentes interagem, especialmente nas classes que utilizam o padrão Observer, onde cada observador interage apenas com as informações necessárias recebidas através da interface de notificação, sem precisar conhecer os detalhes internos dos outros componentes.

---

## 📌 Exemplos de Código  

### 📖 Princípio: Responsabilidade Única

Aplicado na separação de responsabilidades entre classes como PinFactory e as estratégias de ordenação.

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
Em nossa implementação do Princípio de Responsabilidade Única, buscamos isolar cada funcionalidade em classes específicas. Inicialmente, tínhamos classes com múltiplas responsabilidades, o que tornava o código confuso e difícil de manter. Ao refatorar e aplicar o SRP, conseguimos um código muito mais organizado e testável.

### 📖 Princípio: Aberto/Fechado 

Aplicado nas estratégias de ordenação e nos decoradores de pins.

```javascript
public interface SortingStrategy {
  <T> List<T> sort(List<T> items);
  String getDescription();
}

public class PopularityStrategy implements SortingStrategy {
  @Override
  public <T> List<T> sort(List<T> items) {
    return items.stream()
        .sorted((o1, o2) -> {
          if (o1 instanceof Pin && o2 instanceof Pin) 
              return ((Pin) o2).getLikes() - ((Pin) o1).getLikes();
          return 0;
        })
        .collect(Collectors.toList());
  }
  
  @Override
  public String getDescription() {
    return "Ordenar por Popularidade";
  }
}
```
Ao aplicar o Princípio Aberto/Fechado com o padrão Strategy, enfrentamos o desafio inicial de identificar quais partes do sistema realmente precisavam ser extensíveis. Descobrimos que a ordenação de pins era um ponto crítico que necessitava de flexibilidade, e a implementação das estratégias nos permitiu adicionar novos algoritmos de ordenação sem modificar o código existente.

### 📖 Princípio: Substituição de Liskov  

Aplicado na hierarquia de classes Pin, ImagePin, VideoPin e ArticlePin.

```javascript
public abstract class Pin {
    private Long id;
    private String title;
    private String description;
    private LocalDateTime createdAt;
    private int likes;
    private Long userId;
    
    public void incrementLikes() {
        this.likes++;
    }
    
    // Getters e setters
}

public class ImagePin extends Pin {
    private String imageUrl;
    
    public ImagePin(String title, String description, String imageUrl, Long userId) {
        super();
        setTitle(title);
        setDescription(description);
        setCreatedAt(LocalDateTime.now());
        setLikes(0);
        setUserId(userId);
        this.imageUrl = imageUrl;
    }
    
    // Métodos específicos que não quebram o comportamento esperado
}
```
A aplicação do Princípio de Substituição de Liskov na hierarquia de pins foi um desafio interessante. Precisamos garantir que todos os tipos específicos de pins mantivessem o contrato estabelecido pela classe base, permitindo que qualquer código que espere um Pin genérico funcione corretamente com ImagePin, VideoPin ou ArticlePin.

### 📖 Princípio: Inversão de Dependência 
 
Aplicado no uso de interfaces para desacoplar componentes de alto e baixo nível.

```javascript
public interface PinObserver {
  void update(String message, Long pinId);
}

// Classe de alto nível que depende da abstração, não da implementação
@Service
public class PinNotificationService implements PinSubject {
  private List<PinObserver> observers = new ArrayList<>();
  
  @Override
  public void registerObserver(PinObserver observer) {
    observers.add(observer);
  }
  
  // O serviço trabalha com a interface PinObserver, não com implementações específicas
  @Override
  public void notifyObservers(String message, Long pinId) {
    for (PinObserver observer : observers) {
      observer.update(message, pinId);
    }
  }
}
```
Um dos principais desafios na aplicação do Princípio de Inversão de Dependência foi encontrar o nível adequado de abstração. Inicialmente, criamos abstrações muito específicas ou muito genéricas, o que não trazia os benefícios esperados. Após algumas iterações, conseguimos abstrações equilibradas como PinObserver e SortingStrategy, que desacoplaram efetivamente os componentes do sistema.

### 📖 Princípio: Demeter  

Aplicado na comunicação entre componentes, evitando cadeias de acesso a objetos.

```javascript
@Component
public class ActivityLogObserver implements PinObserver {
  private List<String> activityLog = new ArrayList<>();
  
  @Override
  public void update(String message, Long pinId) {
    String logEntry = LocalDateTime.now() + " - Pin #" + pinId + ": " + message;
    activityLog.add(logEntry);
    System.out.println("Log registrado: " + logEntry);
  }
  
  public List<String> getRecentActivities() {
    int size = activityLog.size();
    return activityLog.subList(Math.max(0, size - 10), size);
  }
}
```
A aplicação da Lei de Demeter nos fez repensar várias partes do código onde tínhamos longas cadeias de chamadas de método. Percebemos que isso criava um acoplamento excessivo e tornava o código frágil a mudanças. Ao reestruturar para respeitar a Lei de Demeter, obtivemos um código mais resiliente e fácil de manter, embora às vezes isso tenha exigido a criação de métodos adicionais para encapsular comportamentos.


```javascript
// Método que utiliza o padrão Factory para criar um layout para exibição de pins
  public String renderBoardLayout(String layoutType, Board board) {
    PinLayout layout = LayoutFactory.createLayout(layoutType);
    return layout.renderWithPins(board.getPins(), board.getId());
  }

// Método original para retrocompatibilidade
  public String renderBoardLayout(String layoutType) {
    PinLayout layout = LayoutFactory.createLayout(layoutType);
    return layout.render();
  }
```

```javascript
public static void main(String[] args) {
    // Configura o Singleton antes de iniciar a aplicação
    ConfigurationManager configManager = ConfigurationManager.getInstance();
    configManager.setAppName("Pinboard");
    configManager.setVersion("1.0.0");
    configManager.setDebugMode(true);
    
    SpringApplication.run(DemoApplication.class, args);
  }

 // Obtém a instância do Singleton para configurações
  private final ConfigurationManager configManager = ConfigurationManager.getInstance();

  @GetMapping
  public String about(Model model) {
    // Adiciona informações da aplicação ao modelo
    model.addAttribute("appName", configManager.getAppName());
    model.addAttribute("appVersion", configManager.getVersion());

    // Adiciona informações sobre os padrões de projeto
    model.addAttribute("patternsSummary", getPatternsSummary());

    return "about";
  }
```
```javascript
@Component
public class ActivityLogObserver implements PinObserver {
  private List<String> activityLog = new ArrayList<>();

  @Override
  public void update(String message, Long pinId) {
    String logEntry = LocalDateTime.now() + " - Pin #" + pinId + ": " + message;
    activityLog.add(logEntry);
    System.out.println("Log registrado: " + logEntry);
  }

  public List<String> getRecentActivities() {
    // Retorna as últimas 10 atividades ou menos se não houver 10
    int size = activityLog.size();
    return activityLog.subList(Math.max(0, size - 10), size);
  }
```

```javascript
public interface SortingStrategy {
  <T> List<T> sort(List<T> items);
  String getDescription();
}

public class PopularityStrategy implements SortingStrategy;

public class PinService {

private SortingStrategy sortingStrategy

public void setSortingStrategy(SortingStrategy sortingStrategy) {
    this.sortingStrategy = sortingStrategy;
  }

  public List<Pin> getAllPins() {
    List<Pin> pins = pinRepository.findAll();
    if (sortingStrategy != null)  return sortingStrategy.sort(pins);
    return pins;
  }
```

```javascript
@Override
  public void update(String message, Long pinId) {
    String logEntry = LocalDateTime.now() + " - Pin #" + pinId + ": " + message;
    activityLog.add(logEntry);
    System.out.println("Log registrado: " + logEntry);
  }
```

```javascript
public abstract class PinDecorator implements PinComponent {
  protected PinComponent decoratedPin;

  public PinDecorator(PinComponent decoratedPin) {
    this.decoratedPin = decoratedPin;
  }

  @Override
  public String render() {
    return decoratedPin.render();
  }

  @Override
  public int getLikes() {
    return decoratedPin.getLikes();
  }
}

public String renderPin(Pin pin) {
    PinComponent basicPin = new BasicPin(pin.getTitle(), pin.getImageUrl(), pin.getLikes());

    // Se o pin for destacado, aplica o decorator de destaque
    if (pin.isFeatured()) basicPin = new FeaturedPinDecorator(basicPin);

    // Adiciona o decorator de compartilhamento social em todos os pins
    basicPin = new SocialSharingDecorator(basicPin);

    return basicPin.render();
  }
```