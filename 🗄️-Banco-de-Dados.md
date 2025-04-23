## 📌 Modelo de Dados  

O modelo de dados da aplicação Pinboard é centrado nas entidades Pin, User e Board, estabelecendo um sistema de relacionamentos que permite a organização e interação com conteúdo visual. A entidade Pin é a base do sistema, sendo abstrata e estendida por tipos específicos (ImagePin, VideoPin, ArticlePin). Users podem criar diversos pins e organizá-los em boards (pastas) temáticas. O sistema também mantém registro de likes e tags associadas aos pins, permitindo interações sociais e categorização de conteúdo.

> _**Principais Entidades e Relacionamentos:**_

* **User:** Armazena informações dos usuários (nome, email, senha)
* **Pin:** Entidade abstrata com atributos comuns (título, descrição, data de criação, likes)
* **Board:** Representa coleções de pins organizados por temas
* **Tag:** Permite categorizar pins para facilitar buscas
* **User-Pin:** Relação de autoria (N:1)
* **Board-Pin:** Relação de organização (N)
* **Pin-Tag:** Relação de categorização (N)

---

## 📌 Scripts de Criação  

O projeto utiliza o Hibernate como ORM, que gera automaticamente as tabelas a partir das classes de entidade anotadas. Abaixo estão as definições de esquema equivalentes ao mapeamento utilizado:

```sql
CREATE TABLE users (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL UNIQUE,
  email VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE pins (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(100) NOT NULL,
  description VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  likes INT DEFAULT 0,
  user_id BIGINT,
  pin_type VARCHAR(20) NOT NULL,
  url VARCHAR(255) NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE boards (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  description VARCHAR(255),
  user_id BIGINT,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Tabela de relação entre boards e pins
CREATE TABLE board_pins (
  board_id BIGINT,
  pin_id BIGINT,
  PRIMARY KEY (board_id, pin_id),
  FOREIGN KEY (board_id) REFERENCES boards(id),
  FOREIGN KEY (pin_id) REFERENCES pins(id)
);

CREATE TABLE tags (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL UNIQUE
);

-- Tabela de relação entre pins e tags
CREATE TABLE pin_tags (
  pin_id BIGINT,
  tag_id BIGINT,
  PRIMARY KEY (pin_id, tag_id),
  FOREIGN KEY (pin_id) REFERENCES pins(id),
  FOREIGN KEY (tag_id) REFERENCES tags(id)
);
```
---

## 📌 Tecnologias e SGBD  

O projeto utiliza o H2 Database como sistema gerenciador de banco de dados, uma escolha estratégica para o desenvolvimento da aplicação.

_**Características do H2 Database:**_

> **Banco de dados em memória:** Ideal para desenvolvimento e testes, com opção de persistência em arquivo quando necessário

> **Compatibilidade JDBC:** Completa integração com Java e frameworks como Hibernate/JPA

> **Console web embutido:** Facilita a visualização e manipulação de dados durante o desenvolvimento

> **Baixo footprint:** Consumo mínimo de recursos, ideal para ambiente de desenvolvimento

> **Suporte a SQL padrão:** Implementação completa de SQL, incluindo subqueries, joins e transações

_**Motivação para a escolha:**_

> A escolha do H2 Database foi motivada principalmente pela agilidade que proporciona ao ciclo de desenvolvimento. Por ser um banco de dados embutido, elimina a necessidade de instalação e configuração de servidores externos, permitindo que cada desenvolvedor trabalhe com uma instância isolada do banco. Sua capacidade de inicializar com dados de teste pré-definidos e a compatibilidade total com JPA/Hibernate também foram fatores decisivos para sua adoção.

Para ambiente de produção, a estrutura do projeto permite uma migração relativamente simples para SGBDs como PostgreSQL ou MySQL, bastando alterar as configurações de conexão sem modificar significativamente o código da aplicação, graças à abstração fornecida pelo Hibernate.

---