
## 📌 Tecnologias Utilizadas
O frontend da aplicação foi desenvolvido utilizando as seguintes tecnologias:

- **HTML5**: Estruturação das páginas
- **CSS/Bootstrap**: Estilização e design responsivo
- **JavaScript**: Interatividade e funcionalidades dinâmicas
- **Thymeleaf**: Engine de templates para integração com backend Java
- **FontAwesome**: Ícones utilizados na interface

## 📌 Estrutura das Telas

### Sistema de Autenticação

#### Tela de Login
A tela de login apresenta um formulário simples e intuitivo para acesso à plataforma:

- Campos para email e senha com validação
- Opção "Lembrar de mim" para sessões prolongadas
- Link para cadastro de novos usuários
- Sistema de alertas para feedback (sucesso/erro)

![Tela_Login](https://github.com/user-attachments/assets/66f33544-cdd5-4ced-ae86-0d074a2b71a1)


#### Tela de Cadastro
O formulário de cadastro coleta informações essenciais para criar uma nova conta:

- Nome de usuário
- Email
- Senha (com recomendações de segurança)
- Bio (opcional)
- URL da imagem de perfil (opcional)
- Aceitação dos termos de uso

![Tela_Cadastro](https://github.com/user-attachments/assets/999169ec-4b77-4e7f-9d7a-9d49eb586831)

### Gerenciamento de Boards

#### Tela de Listagem de Boards
Exibe todos os boards disponíveis para o usuário com opções de visualização:

- Três layouts disponíveis (Grade, Cascata e Lista) através do padrão Factory
- Botão para criação de novos boards
- Informações sobre o padrão Factory implementado na aplicação

![Listagem_Board](https://github.com/user-attachments/assets/142b788c-4897-4d22-93aa-d1980311aa70)

#### Tela de Criação de Board
Formulário para criar um novo board com os seguintes campos:

- Nome
- Descrição
- URL da imagem de capa
- Opção para torná-lo privado
- Prévia em tempo real das alterações feitas

![Criar_Board](https://github.com/user-attachments/assets/fd5e3260-6b57-4fa6-b3e5-7b21f7e8b1de)


#### Tela de Edição de Board
Similar à tela de criação, permite modificar um board existente:

- Todos os campos editáveis
- Prévia em tempo real das alterações
- Opção para excluir o board
- Navegação por breadcrumbs para fácil localização

![Editar_Board](https://github.com/user-attachments/assets/c2e0d6c8-21fd-44dd-a3f6-5e287f35968b)


#### Tela de Visualização de Board
Exibe detalhes completos de um board específico:

- Imagem de capa em destaque
- Informações do board (nome, descrição, dono)
- Opções de layout para visualizar os pins (Grid, Masonry, List)
- Ações disponíveis para o dono do board (editar, excluir)
- Listagem dos pins pertencentes ao board

## 📌 Componentes de Interface

### Sistema de Layout
A aplicação implementa o padrão Factory para gerar diferentes layouts de visualização:

- **Grid Layout**: Exibição em grade uniforme
- **Masonry Layout**: Exibição em cascata com altura variável
- **List Layout**: Exibição em formato de lista

### Componentes Reutilizáveis
Vários componentes são reutilizados em diferentes partes da aplicação:

- **Cards**: Utilizados para exibir boards e pins
- **Alertas**: Sistema de feedback para usuários
- **Breadcrumbs**: Navegação hierárquica
- **Botões de Ação**: Com ícones e estilos consistentes

### Sistema de Pré-visualização
As telas de criação e edição de boards incluem um sistema de prévia em tempo real:

```javascript
function updatePreview() {
  previewName.textContent = nameInput.value || 'Nome do Board';
  previewDesc.textContent = descInput.value || 'Descrição do board...';

  if (coverInput.value) previewCover.src = coverInput.value;

  if (privateInput.checked) previewPrivate.classList.remove('d-none');
  else previewPrivate.classList.add('d-none');
}
```

## 📌 Interatividade e UX

### Validação de Formulários
Os formulários implementam validação nos campos obrigatórios:

- Validação HTML5 com atributos `required`
- Indicação visual de campos obrigatórios
- Mensagens informativas para guiar o usuário

### Feedback ao Usuário
O sistema fornece feedback constante através de:

- Alertas para ações bem-sucedidas ou erros
- Confirmações para ações destrutivas (ex: excluir board)
- Indicações visuais do estado atual (ex: layout selecionado)

### Design Responsivo
A interface foi desenvolvida com responsividade em mente:

- Uso do sistema de grid do Bootstrap
- Adaptação para diferentes tamanhos de tela
- Elementos flexíveis que se ajustam ao espaço disponível

## 📌 Integração com Backend

### Thymeleaf
O sistema utiliza Thymeleaf como engine de templates para integração com o backend:

- Expressões `th:text` para exibir dados dinâmicos
- Atributos `th:if` e `th:unless` para renderização condicional
- Iteração com `th:each` para listas de dados
- Fragmentos reutilizáveis com `th:replace`

### Formulários
Os formulários são configurados para interagir com o controller:

- Atributos `th:action` para definir a URL de submissão
- Mapeamento de campos com `th:field` para binding com objetos do modelo
- Submissão via método POST para operações de criação/edição
```