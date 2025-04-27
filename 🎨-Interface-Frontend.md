# 📌 Tecnologias Utilizadas

O frontend da aplicação foi desenvolvido utilizando as seguintes tecnologias:

- **🛠️ HTML5**: Estruturação das páginas
- **🎨 CSS/Bootstrap**: Estilização e design responsivo
- **⚡ JavaScript**: Interatividade e funcionalidades dinâmicas
- **🍃 Thymeleaf**: Engine de templates para integração com backend Java
- **✨ FontAwesome**: Ícones utilizados na interface

---

# 🖥️ Estrutura das Telas

# 🏠 Página Inicial (home.html)

## 🚀 Hero Section
✔️ 📝 Descrição do aplicativo  
✔️ 🔘 Botões de ação rápida:
   - 🔍 Explorar
   - ➕ Criar Pin
   - 👤 Meu Perfil

## 🖼️ Grid de Imagens (apenas desktop)
✔️ 🎨 Imagens modelo para inspiração  
✔️ 💡 Dicas visuais para novos usuários  

## ⭐ Pins em Destaque
✔️ 🏷️ Implementado com padrão **Decorator**  
✔️ 📌 Pins selecionados pela equipe  
✔️ 🔥 Conteúdo premium destacado  

## 🔍 Descobrir Pins (Feed Principal)
✔️ 🔀 Ordenação com padrão **Strategy**:
   - ⏱️ Mais recentes
   - 🔥 Mais populares
✔️ 🧱 Layout Masonry Grid responsivo  
✔️ ❤️ Botões de interação rápida (like/save)  

![Página Inicial](link_imagem)

![Pagina_Inicial_Parte_1](https://github.com/user-attachments/assets/b648f428-3277-404f-9780-9330d0dde63f)
![Pagina_Inicial_Parte_2](https://github.com/user-attachments/assets/144594a6-11e7-417d-a876-5936b5dcceaf)

---

### 📲 Tela de Login
A tela de login apresenta um formulário simples e intuitivo para acesso à plataforma:

✔️ Campos para email e senha com validação  
✔️ Opção "Lembrar de mim" para sessões prolongadas  
✔️ Link para cadastro de novos usuários  
✔️ Sistema de alertas para feedback (sucesso/erro)  

![Tela_Login](https://github.com/user-attachments/assets/66f33544-cdd5-4ced-ae86-0d074a2b71a1)

---

### 📝 Tela de Cadastro
O formulário de cadastro coleta informações essenciais para criar uma nova conta:

✔️ Nome de usuário  
✔️ Email  
✔️ Senha (com recomendações de segurança)  
✔️ Bio (opcional)  
✔️ URL da imagem de perfil (opcional)  
✔️ Aceitação dos termos de uso  

![Tela_Cadastro](https://github.com/user-attachments/assets/999169ec-4b77-4e7f-9d7a-9d49eb586831)

---

## 📋 Gerenciamento de Boards

### 📜 Tela de Listagem de Boards
Exibe todos os boards disponíveis para o usuário com opções de visualização:

✔️ Três layouts disponíveis (Grade, Cascata e Lista) através do padrão Factory  
✔️ Botão para criação de novos boards  
✔️ Informações sobre o padrão Factory implementado na aplicação  

![Listagem_Board](https://github.com/user-attachments/assets/142b788c-4897-4d22-93aa-d1980311aa70)

---

### 🆕 Tela de Criação de Board
Formulário para criar um novo board com os seguintes campos:

✔️ Nome  
✔️ Descrição  
✔️ URL da imagem de capa  
✔️ Opção para torná-lo privado  
✔️ Prévia em tempo real das alterações feitas  

![Criar_Board](https://github.com/user-attachments/assets/fd5e3260-6b57-4fa6-b3e5-7b21f7e8b1de)

---

### ✏️ Tela de Edição de Board
Similar à tela de criação, permite modificar um board existente:

✔️ Todos os campos editáveis  
✔️ Prévia em tempo real das alterações  
✔️ Opção para excluir o board  
✔️ Navegação por breadcrumbs para fácil localização  

![Editar_Board](https://github.com/user-attachments/assets/c2e0d6c8-21fd-44dd-a3f6-5e287f35968b)

---

### 👀 Tela de Visualização de Board
Exibe detalhes completos de um board específico:

✔️ Imagem de capa em destaque  
✔️ Informações do board (nome, descrição, dono)  
✔️ Opções de layout para visualizar os pins (Grid, Masonry, List)  
✔️ Ações disponíveis para o dono do board (editar, excluir)  
✔️ Listagem dos pins pertencentes ao board  

![Visualizar_Board](https://github.com/user-attachments/assets/46c2bd4f-c83f-446c-b328-04ac03635bc7)

---

## 🧭 Navegação (Navbar)

**Barra de navegação fixa** (`sticky-top`) com os seguintes elementos:

- **Logo** do Pinboard 📌 com ícone de thumbtack
- **Menu principal** com links para:
  - 🏠 Início
  - 📌 Pins
  - 📋 Boards
  - 🔔 Atividades
  - ℹ️ Sobre
- 🔍 Campo de busca integrado
- 👤 Área de usuário com dropdown (quando autenticado)
- 🔑 Botões de **Login** e **Cadastro** (quando não autenticado)

![Navegacao](https://github.com/user-attachments/assets/bc575e70-f46d-4927-941d-84568fde2d4c)

## 🦶 Rodapé (Footer)

**Rodapé personalizado** em 3 colunas:

1. **ℹ️ Informações da marca**:
   - Logo
   - © Copyright

2. **🔗 Links úteis**:
   - **Explore** 🌍
   - **Sobre** ℹ️

3. **🔐 Área de acesso**:
   - Para visitantes: **Login/Cadastro**
   - Para usuários: Navegação da conta 👤

![Rodape](https://github.com/user-attachments/assets/5d2134fc-e750-4192-9182-224f835d0b52)

# 🏠 Página Principal 

A página principal apresenta uma grade de pins em estilo masonry (similar ao Pinterest) com as seguintes características:

## 🎛️ Barra Superior
✔️ Alternar entre visualização de "Todos" os pins ou apenas os "Seguindo"  
✔️ Opções de ordenação:  
   - ⏱️ Por data (mais recentes)  
   - 🔥 Por popularidade  

## 📊 Grid de Pins
✔️ Organizado em colunas responsivas  
✔️ Adapta-se à largura da tela  

## 🃏 Cards de Pins
Cada card contém:
✔️ 🖼️ Imagem principal  
✔️ 📝 Título e descrição  
✔️ 🏷️ Badge de destaque (para pins em destaque)  
✔️ 👤 Informações do autor (avatar e nome)  
✔️ 💖 Contador de likes  
✔️ 🔘 Botões de ação:  
   - 💾 Salvar  
   - 👍 Curtir  
   - ⋮ Menu de opções 
 
![Pin_Pagina_Inicial](https://github.com/user-attachments/assets/28aef960-2bdf-4bb5-9ddd-7be55de6422e)

# 🆕 Página de Criação 

Permite ao usuário criar um novo pin com:

## ✍️ Formulário de Criação
✔️ 📌 Campos para:  
   - Título  
   - Descrição  
   - URL da imagem  
✔️ ⭐ Opção de destaque (checkbox)  

## 👀 Prévia em Tempo Real
✔️ Visualização instantânea do pin  
✔️ Atualiza conforme edição  

## 💡 Dicas de Qualidade
✔️ Recomendações para criar pins de qualidade  

![Criacao_Pin](https://github.com/user-attachments/assets/fdc1d767-3ffc-4bd8-9dca-0712e17f3cf3)

---

# ✏️ Página de Edição 

Permite editar um pin existente:

## 📝 Formulário de Edição
✔️ Campos pré-preenchidos com dados atuais  
✔️ 🖼️ Mesmas opções da criação  

## 🔄 Prévia Atualizada
✔️ Visualização das alterações em tempo real  

## ⚠️ Zona de Perigo
✔️ 🗑️ Área destacada para exclusão do pin  
✔️ Confirmação requerida  

![Edicao_Pin_Parte_1](https://github.com/user-attachments/assets/46e1ad10-ea28-4fa2-948d-3890d5267876)
![Edicao_Pin_Parte_2](https://github.com/user-attachments/assets/ef0a48d4-7990-494c-a7cd-6c42a1d9818e)

---

# 🔍 Página de Resultados de Busca

Exibe os resultados de uma busca:

## 🔎 Cabeçalho de Resultados
✔️ Quantidade de pins encontrados  
✔️ 📌 Palavra-chave pesquisada  

## 📊 Grid de Pins
✔️ Mesmo layout da página principal  
✔️ Filtrado por resultados da busca  

## 😕 Estado Vazio
✔️ Mensagem amigável quando sem resultados  
✔️ 💡 Sugestões de busca alternativas  

![Resultado_Busca](https://github.com/user-attachments/assets/6f779c4f-924c-4ec4-9353-b2989b02e359)

# 📌 Página de Detalhes do Pin

A página de detalhes do pin é uma das principais interfaces do sistema, apresentando uma estrutura bem definida e organizada:

## 🧭 1. Cabeçalho e Navegação

✔️ 🍞 **Breadcrumb**: Facilita a navegação hierárquica  
   `Home > Pins > [Nome do Pin]`  
✔️ 💬 **Sistema de Alertas**: Exibe mensagens de feedback  
   - ✅ Sucesso  
   - ❌ Erro  
   - ℹ️ Informação  

## 🖼️ 2. Visualização Principal

✔️ 📱 **Layout Responsivo**:  
   - 🖥️ Desktop: Distribuição em duas colunas (8-4)  
   - 📱 Mobile: Stack vertical  
✔️ 🖼️ **Visualização de Imagem**:  
   - Imagem principal com alta qualidade  
   - 🔍 Opção de ampliação  
✔️ 🪟 **Modal de Visualização**:  
   - 🖥️ Tela cheia  
   - 🔍 Controles de zoom  

## ℹ️ 3. Informações do Pin

✔️ 📝 **Metadados**:  
   - ✏️ Título  
   - 📄 Descrição  
   - 👤 Criador  
   - 📅 Data de criação  
   - ❤️ Contagem de likes  
✔️ 🏆 **Badge de Destaque**:  
   - Indicação visual para pins em destaque  
✔️ 👤 **Perfil do Criador**:  
   - 🖼️ Avatar  
   - 🔗 Link para perfil  

## 🔘 4. Ações Interativas

✔️ 🤝 **Botões de Interação**:  
   - ❤️ Curtir  
   - ⭐ Favoritar  
   - 💾 Salvar  
   - 📋 Adicionar a Board  
✔️ ↗️ **Menu Compartilhar**:  
   - Opções para redes sociais  
✔️ 🛠️ **Ações do Criador** (visíveis apenas para o criador):  
   - ✏️ Editar  
   - 🗑️ Excluir  

## 💬 5. Seção de Comentários

✔️ 📝 **Formulário de Comentário**:  
   - Disponível para usuários logados  
✔️ 📜 **Lista de Comentários**:  
   - 👤 Avatar  
   - 🏷️ Nome de usuário  
   - 📅 Data  
   - 🔼 Hierarquia de respostas  
✔️ 🔄 **Interações em Comentários**:  
   - ❤️ Curtir  
   - ✏️ Editar (próprios)  
   - 🗑️ Excluir (próprios)  

## 🔗 6. Conteúdo Relacionado

✔️ 🖼️ **Pins Relacionados**:  
   - Grid de 4 colunas para desktop  
   - 2 colunas para mobile  
   - 📌 Pins similares por tema/tags  

## 🪟 7. Modais

✔️ 📋 **Modal de Board**:  
   - ➕ Adicionar a board existente  
   - 🆕 Criar novo board  
✔️ 🖼️ **Modal de Visualização**:  
   - 🖥️ Tela cheia  
   - 🔍 Zoom in/out  
   - 🔄 Rotação  

![Detalhe_Pins_Parte_1](https://github.com/user-attachments/assets/bb0ad8d1-c56c-4e87-bfba-bb60ae30f8e5)
![Detalhe_Pins_Parte_2](https://github.com/user-attachments/assets/116f7662-4be3-4dc7-bc69-94f1b943a219)

# 👤 Visualização de Perfil 

## 🖼️ Cabeçalho do Perfil
✔️ 📸 Foto do perfil  
✔️ 🏷️ Nome de usuário  
✔️ 📝 Biografia (se disponível)  

## 📊 Estatísticas do Usuário
✔️ 📋 Contagem de boards  
✔️ 📌 Contagem de pins  
✔️ 👥 Seguidores  
✔️ ➕ Seguindo  

## 🗂️ Sistema de Navegação em Guias
Alterna entre visualizações:
- 📌 **Pins**: Criados pelo usuário  
- 💾 **Salvos**: Pins salvos pelo usuário  
- ⭐ **Favoritos**: Pins favoritados  
- 📋 **Boards**: Coleções organizadas  

## 🔘 Botões de Interação
✔️ ➕ Seguir (para outros usuários)  
✔️ ✏️ Editar (para o próprio perfil)  

![Vizualizar_Perfil](https://github.com/user-attachments/assets/758e2ab5-b8e7-4688-ba1b-440feb92bc71)

---

# ✏️ Edição de Perfil 

## 📝 Formulário de Edição
✔️ ✏️ Modificar nome de usuário  
✔️ 📝 Adicionar/editar biografia  
✔️ 🖼️ Definir URL da imagem de perfil  

## 👀 Prévia em Tempo Real
✔️ Visualização instantânea das alterações  

## 🔒 Acesso Adicional
✔️ 🔑 Link para alteração de senha  

![Editar_Perfil](https://github.com/user-attachments/assets/214240b5-d16b-46e4-acf2-89d281ec8b6f)

---

# 🔐 Alteração de Senha 

## 🔒 Campos Obrigatórios
✔️ 🔏 Senha atual  
✔️ 🆕 Nova senha  
✔️ ✅ Confirmação da nova senha  

## 🛡️ Orientações de Segurança
✔️ 💡 Dicas para senha forte  
✔️ ⚠️ Mensagens de validação em tempo real  

![Mudar_Senha](https://github.com/user-attachments/assets/77d05060-8777-491d-a527-ecc5350dc967)

# ℹ️ Página Sobre 

## 📝 Informações Gerais
✔️ 🏷️ Nome: Pinboard  
✔️ 🔢 Versão: 2.0  
✔️ 📅 Data de lançamento  

## 🏗️ Padrões de Projeto Implementados
✔️ 🏰 **Singleton**:
   - Gerenciamento de configurações globais
✔️ 👀 **Observer**:
   - Sistema de notificações
   - Registro de atividades
✔️ 🏭 **Factory**:
   - Criação de layouts diversos
✔️ 🎁 **Decorator**:
   - Adição dinâmica de recursos
✔️ 🧠 **Strategy**:
   - Algoritmos intercambiáveis

## 🗃️ Banco de Dados
✔️ 🎯 Tecnologia: H2 Database  
✔️ ⚡ Desempenho otimizado  
✔️ 🔄 Persistência de dados  

![Sobre_Parte_1](https://github.com/user-attachments/assets/8c31daed-ab5e-4858-a57b-6eab59418007)
![Sobre_Parte_2](https://github.com/user-attachments/assets/7e1f0065-f9e0-4656-953a-005befad88ac)
![Sobre_Parte_3](https://github.com/user-attachments/assets/58158a3c-5aa8-4da4-8861-4ceb56545450)
![Sobre_Parte_4](https://github.com/user-attachments/assets/5f4991a5-6d11-413d-863a-02b6e8e8fa30)

---

# 🔔 Página de Atividades 

## 📜 Log de Atividades
✔️ 📅 Lista cronológica de ações  
✔️ 👤 Identificação do usuário  
✔️ ⏱️ Carimbo de tempo  

## 🧩 Explicação do Padrão Observer
✔️ 🎯 Objetivo: Notificação de eventos  
✔️ ⚙️ Implementação:
   - Sistema de publish/subscribe
   - Atualizações em tempo real
✔️ 💡 Benefícios:
   - Baixo acoplamento
   - Extensibilidade

![Atividades](https://github.com/user-attachments/assets/64ec7494-3872-4d83-97a0-d5b4273f0c11)

