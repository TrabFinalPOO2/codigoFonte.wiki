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
    // Configurações padrão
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

***

### 📖 Padrão: Factory
*Descrição breve de onde e como foi aplicado.*

```javascript
// Trecho de código que exemplifica a aplicação do padrão
```

---

### 📖 Padrão: Strategy
*Descrição breve de onde e como foi aplicado.*

```javascript
// Trecho de código que exemplifica a aplicação do padrão
```

---

### 📖 Padrão: Observer
*Descrição breve de onde e como foi aplicado.*

```javascript
// Trecho de código que exemplifica a aplicação do padrão
```

---

### 📖 Padrão: Decorator