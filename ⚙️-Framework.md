## 📌 Framework Utilizado 
 
O projeto utiliza o Spring Boot como framework principal, integrado com Hibernate para o mapeamento objeto-relacional e persistência de dados.

---

## 📌 Motivação para a Escolha  

A escolha pelo Spring Boot foi motivada por sua capacidade de simplificar significativamente o desenvolvimento de aplicações Java, oferecendo uma estrutura completa e opiniativa para a criação de aplicações web e APIs RESTful. O Hibernate, como implementação JPA, foi selecionado para facilitar o mapeamento entre o modelo de objetos do domínio e o banco de dados relacional, reduzindo consideravelmente o código boilerplate necessário para operações de persistência.

Ao combinar Spring Boot e Hibernate, conseguimos um ambiente de desenvolvimento produtivo que nos permitiu focar mais nas regras de negócio e menos em configurações de infraestrutura. Esta stack tecnológica também foi escolhida considerando a experiência prévia da equipe e a robusta comunidade de suporte disponível para ambas as tecnologias.

---

## 📌 Exemplo de Código  

```javascript
// Controller Spring Boot para gerenciar operações de Pins
@RestController
@RequestMapping("/api/pins")
public class PinController {
    
    @Autowired
    private PinService pinService;
    
    @Autowired
    private PinFactory pinFactory;
    
    @Autowired
    private PinNotificationService notificationService;
    
    @GetMapping
    public ResponseEntity<List<Pin>> getAllPins(
            @RequestParam(required = false) String sortBy,
            @RequestParam(required = false) String tag) {
        
        List<Pin> pins = pinService.getAllPins();
        
        // Aplicação do padrão Strategy para ordenação
        if (sortBy != null) {
            SortingStrategy strategy = null;
            if ("date".equals(sortBy)) {
                strategy = new DateStrategy();
            } else if ("popularity".equals(sortBy)) {
                strategy = new PopularityStrategy();
            }
            
            if (strategy != null) {
                pins = strategy.sort(pins);
            }
        }
        
        return ResponseEntity.ok(pins);
    }
    
    @PostMapping
    public ResponseEntity<Pin> createPin(@RequestBody PinRequest request) {
        // Uso do padrão Factory para criar o pin apropriado
        Pin newPin = pinFactory.createPin(
            request.getType(),
            request.getTitle(),
            request.getDescription(),
            request.getUrl(),
            request.getUserId()
        );
        
        Pin savedPin = pinService.savePin(newPin);
        
        // Notificação usando o padrão Observer
        notificationService.notifyObservers("Pin criado", savedPin.getId());
        
        return ResponseEntity.status(HttpStatus.CREATED).body(savedPin);
    }
}

// Entidade JPA gerenciada pelo Hibernate
@Entity
@Table(name = "pins")
public abstract class Pin {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String title;
    private String description;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    private int likes;
    
    @Column(name = "user_id")
    private Long userId;
    
    // Getters e setters
}
```
---

## 📌 Vantagens e Desvantagens  

> 1. Vantagens:

Produtividade: O Spring Boot reduz significativamente o tempo de configuração e desenvolvimento através de convenções e configuração automática.
Ecossistema Completo: Acesso a módulos integrados para segurança, testes, acesso a dados, entre outros.
Injeção de Dependências: Facilita a aplicação de padrões de projeto e princípios SOLID através do gerenciamento de dependências.
Mapeamento Objeto-Relacional: O Hibernate simplifica as operações de persistência, eliminando a necessidade de escrever código SQL manualmente.
Comunidade Ativa: Amplo suporte da comunidade, documentação extensa e inúmeras soluções para problemas comuns.
Escalabilidade: Facilidade para evoluir a aplicação de monolítica para microserviços.

---