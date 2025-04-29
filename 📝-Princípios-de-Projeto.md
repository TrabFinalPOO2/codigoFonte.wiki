## 📌 Descrição dos Princípios Utilizados

### 1. Responsabilidade Única
> O Princípio da Responsabilidade Única (SRP) estabelece que uma classe deve ter apenas um motivo para mudar.
> * Implementado no Singleton ConfigurationManager que centraliza exclusivamente a gestão de configurações da aplicação.
> * Facilita manutenção e testabilidade ao isolar funcionalidades específicas em classes dedicadas.
> * Exemplo: Separação clara entre classes que gerenciam configurações, criam pins e implementam algoritmos de ordenação.

### 2. Aberto/Fechado
> O Princípio Aberto/Fechado (OCP) define que entidades de software devem estar abertas para extensão, mas fechadas para modificação.
> * Aplicado nas classes BoardLayoutFactory e LayoutFactory que possibilitam a criação de diferentes layouts sem alterar o código existente.
> * Permite adicionar novos tipos de layouts e estratégias de ordenação sem impactar o funcionamento atual do sistema.
> * Reduz riscos de introdução de erros em código já estabilizado e testado.

### 3. Substituição de Liskov
> O Princípio de Substituição de Liskov (LSP) determina que objetos de uma classe derivada devem ser substituíveis por objetos da classe base sem alterar a correção do programa.
> * Demonstrado na hierarquia de pins (ImagePin, VideoPin, ArticlePin) que podem ser utilizados de forma polimórfica onde um Pin genérico é esperado.
> * Garante que o comportamento esperado é mantido independentemente do tipo específico de pin utilizado.
> * Preserva a integridade do sistema e facilita a extensão com novos tipos de conteúdo.

### 4. Inversão de Dependência
> O Princípio de Inversão de Dependência (DIP) estabelece que módulos de alto nível não devem depender de módulos de baixo nível; ambos devem depender de abstrações.
> * Implementado através de interfaces como SortingStrategy, PinObserver e PinComponent.
> * Permite que componentes de alto nível operem com abstrações em vez de implementações concretas.
> * Facilita a substituição de implementações e testes unitários através de mock objects.
> * Torna o sistema significativamente mais flexível e desacoplado.

### 5. Lei de Demeter
> A Lei de Demeter (LoD) orienta que um objeto deve interagir apenas com seus "amigos próximos", evitando cadeias de acesso a objetos.
> * Aplicado na forma como os componentes do sistema se comunicam, especialmente no padrão Observer.
> * Cada observador interage apenas com as informações recebidas diretamente via interface de notificação.
> * Reduz o acoplamento entre componentes e aumenta a robustez do código.
> * Facilita modificações localizadas sem efeitos colaterais em partes distantes do sistema.

### 6. Prefira Composição à Herança
> Este princípio recomenda o uso de composição de objetos em vez de herança para reutilização de código.
> * Implementado através do padrão Decorator que envolve objetos dentro de outros objetos.
> * Permite adicionar comportamentos em tempo de execução sem criar uma explosão de subclasses.
> * Exemplo: PinDecorators que adicionam funcionalidades como destaque e compartilhamento social aos pins.
> * Oferece maior flexibilidade e evita os problemas associados a hierarquias de herança profundas.

---

## 📌 Exemplos de Código

### 📖 Princípio: Responsabilidade Única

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

Este exemplo demonstra claramente o Princípio de Responsabilidade Única através do ConfigurationManager implementado como Singleton. Esta classe tem uma única responsabilidade bem definida: gerenciar as configurações globais da aplicação. A configuração é inicializada no início da aplicação e depois utilizada em diferentes partes do sistema, como no controlador que renderiza a página "about". O padrão Singleton garante que exista apenas uma instância das configurações, mantendo a consistência em toda a aplicação. Antes desta implementação, as configurações estavam espalhadas por diferentes classes, dificultando a manutenção. Com a centralização, conseguimos simplificar a gestão de configurações e facilitar atualizações futuras.

### 📖 Princípio: Aberto/Fechado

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

Este código exemplifica o Princípio Aberto/Fechado através do padrão Factory. O LayoutFactory cria diferentes tipos de layouts (Grid, List, Masonry) sem expor seus detalhes de implementação. O sistema está fechado para modificação pois não precisamos alterar o código do factory quando adicionamos um novo tipo de layout - basta criar uma nova classe concreta que implemente a interface PinLayout. Ao mesmo tempo, está aberto para extensão, permitindo a adição de novos layouts sem impactar o código existente. A sobrecarga do método renderBoardLayout demonstra como mantivemos a retrocompatibilidade enquanto expandimos a funcionalidade, permitindo agora renderizar layouts com pins específicos de um quadro. Esta abordagem reduziu significativamente a necessidade de modificar código existente quando novos tipos de layout foram implementados.

### 📖 Princípio: Inversão de Dependência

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

Este exemplo ilustra perfeitamente o Princípio de Inversão de Dependência. O PinService (módulo de alto nível) não depende diretamente de implementações concretas de algoritmos de ordenação, mas sim da abstração SortingStrategy. A estratégia de ordenação pode ser injetada através do método setSortingStrategy, permitindo trocar a lógica de ordenação em tempo de execução. Esta abordagem torna o sistema muito mais flexível e facilita os testes unitários, pois podemos facilmente substituir a estratégia real por um mock durante os testes. Inicialmente, o PinService tinha múltiplos métodos condicionais para diferentes ordenações (por data, popularidade, etc.), o que tornava a classe complexa e difícil de manter. Com a implementação do DIP, conseguimos uma separação clara de responsabilidades e um código mais limpo e extensível.

### 📖 Princípio: Lei de Demeter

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
}
```

Este código demonstra a Lei de Demeter (Princípio do Menor Conhecimento) em ação. O observer ActivityLogObserver interage apenas com objetos diretamente associados a ele, evitando cadeias de chamadas que criariam acoplamento excessivo. Quando recebe uma notificação através do método update(), ele trabalha apenas com os parâmetros fornecidos (message e pinId) e seus próprios atributos internos (activityLog), sem precisar navegar por estruturas de objetos complexas. O método getRecentActivities() também segue este princípio, manipulando apenas a lista interna. Esta implementação reduz significativamente o acoplamento entre componentes do sistema. Anteriormente, tínhamos observadores que acessavam diretamente o estado interno de outros objetos através de longas cadeias de chamadas de método, o que tornava o código frágil a mudanças. Com a aplicação da Lei de Demeter, conseguimos um código mais robusto e modular.

### 📖 Princípio: Prefira Composição à Herança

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

Este exemplo demonstra perfeitamente o princípio "Prefira Composição à Herança" através do padrão Decorator. Em vez de criar uma hierarquia complexa de subclasses para cada combinação possível de funcionalidades (como PinComDestaque, PinComCompartilhamentoSocial, PinComDestaqueECompartilhamentoSocial), utilizamos a composição para adicionar comportamentos dinamicamente. O PinDecorator encapsula um componente PinComponent e delega chamadas para ele, permitindo o encadeamento de múltiplos decoradores. No método renderPin(), vemos como essa abordagem permite adicionar comportamentos condicionalmente em tempo de execução: primeiro criamos um pin básico, depois adicionamos o destaque se necessário, e por fim adicionamos o compartilhamento social. Este modelo evita a "explosão de classes" que teríamos com herança e oferece muito mais flexibilidade. Inicialmente tentamos uma abordagem baseada puramente em herança, mas rapidamente percebemos que ficaria inviável à medida que novas funcionalidades fossem adicionadas.