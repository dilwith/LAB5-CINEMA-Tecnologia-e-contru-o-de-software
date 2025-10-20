# Sistema Web de Controle de Cinema

## 📖 Descrição

Sistema web completo para controle de cinema desenvolvido com HTML, CSS, JavaScript e Bootstrap. O sistema permite gerenciar filmes, salas, sessões e venda de ingressos, com dados armazenados localmente via localStorage.

## 🚀 Funcionalidades

### ✅ Funcionalidades Implementadas

- **📝 Cadastro de Filmes**: Registro completo de filmes com título, descrição, gênero, classificação, duração e data de estreia
- **🏢 Cadastro de Salas**: Configuração de salas com nome, capacidade e tipo de tecnologia (2D, 3D, IMAX, etc.)
- **📅 Cadastro de Sessões**: Programação de sessões vinculando filmes e salas, com horários e preços
- **🎫 Venda de Ingressos**: Sistema completo de venda com validação de CPF e controle de assentos
- **📋 Listagem de Sessões**: Visualização de todas as sessões com filtros e informações detalhadas
- **🔄 Navegação Integrada**: Menu responsivo e navegação fluida entre todas as páginas

### 🎨 Características Técnicas

- **Responsive Design**: Interface adaptável para desktop, tablet e mobile
- **Bootstrap 5**: Framework CSS moderno para estilização
- **JavaScript Vanilla**: Sem dependências externas
- **LocalStorage**: Persistência de dados no navegador
- **Validações**: Controle de conflitos de horário, assentos ocupados e validação de CPF
- **UX/UI Moderno**: Animações, hover effects e design intuitivo

## 📁 Estrutura do Projeto

```
LAB5-Cinema/
├── index.html              # Página inicial com menu principal
├── cadastro-filmes.html     # Formulário de cadastro de filmes
├── cadastro-salas.html      # Formulário de cadastro de salas
├── cadastro-sessoes.html    # Formulário de cadastro de sessões
├── venda-ingressos.html     # Sistema de venda de ingressos
├── sessoes.html            # Listagem de sessões disponíveis
├── styles.css              # Estilos personalizados
└── README.md               # Documentação do projeto
```

## 🔧 Como Usar

### 1. **Iniciar o Sistema**
- Abra o arquivo `index.html` no navegador
- Navegue pelo menu principal para acessar cada funcionalidade

### 2. **Fluxo Recomendado de Uso**

#### Passo 1: Cadastrar Filmes
1. Clique em "Cadastro de Filmes"
2. Preencha todos os campos obrigatórios
3. Clique em "Salvar Filme"

#### Passo 2: Cadastrar Salas
1. Clique em "Cadastro de Salas"
2. Defina nome, capacidade e tipo da sala
3. Clique em "Salvar Sala"

#### Passo 3: Programar Sessões
1. Clique em "Cadastro de Sessões"
2. Selecione um filme e uma sala cadastrados
3. Defina data, horário, preço, idioma e formato
4. Clique em "Salvar Sessão"

#### Passo 4: Visualizar Sessões
1. Clique em "Sessões Disponíveis"
2. Use os filtros para encontrar sessões específicas
3. Visualize ocupação e disponibilidade em tempo real

#### Passo 5: Vender Ingressos
1. Clique em "Venda de Ingressos"
2. Selecione uma sessão disponível
3. Preencha dados do cliente e assento
4. Escolha forma de pagamento e confirme

## 📊 Dados Armazenados

O sistema utiliza o localStorage do navegador para armazenar:

- **filmes**: Array de objetos com dados dos filmes
- **salas**: Array de objetos com dados das salas
- **sessoes**: Array de objetos com dados das sessões
- **ingressos**: Array de objetos com dados dos ingressos vendidos

### Estrutura dos Dados

```javascript
// Exemplo de estrutura dos dados
{
  "filmes": [
    {
      "id": "uuid",
      "titulo": "Nome do Filme",
      "descricao": "Descrição do filme",
      "genero": "Ação",
      "classificacao": "12 anos",
      "duracao": 120,
      "dataEstreia": "2025-01-15"
    }
  ],
  "salas": [
    {
      "id": "uuid",
      "nomeSala": "Sala 1",
      "capacidade": 100,
      "tipo": "2D"
    }
  ],
  "sessoes": [
    {
      "id": "uuid",
      "filmeId": "filme-uuid",
      "salaId": "sala-uuid",
      "dataHora": "2025-01-15T20:00",
      "preco": 25.50,
      "idioma": "Dublado",
      "formato": "2D"
    }
  ],
  "ingressos": [
    {
      "id": "uuid",
      "sessaoId": "sessao-uuid",
      "nomeCliente": "João Silva",
      "cpf": "123.456.789-00",
      "assento": "A10",
      "tipoPagamento": "Cartão de Crédito",
      "dataVenda": "2025-01-10T15:30:00Z"
    }
  ]
}
```

## ⚡ Funcionalidades Avançadas

### Validações Implementadas
- **Conflito de Horários**: Verifica se há 3 horas de intervalo entre sessões na mesma sala
- **Assentos Ocupados**: Impede venda de ingressos para assentos já ocupados
- **Validação de CPF**: Algoritmo completo de validação de CPF
- **Sessões Futuras**: Apenas sessões futuras aparecem para venda

### Filtros e Buscas
- **Por Data**: Hoje, próximos 7 dias ou data específica
- **Por Filme**: Filtro dropdown com todos os filmes
- **Por Sala**: Filtro dropdown com todas as salas
- **Status da Sessão**: Disponível, quase esgotada, esgotada ou encerrada

### Recursos de UX
- **Alertas de Sucesso/Erro**: Feedback visual para todas as ações
- **Informações em Tempo Real**: Ocupação das salas e disponibilidade
- **Modal de Detalhes**: Informações completas sobre sessões
- **Navegação Intuitiva**: Breadcrumbs e links contextuais

## 🎯 Tecnologias Utilizadas

- **HTML5**: Estrutura semântica das páginas
- **CSS3**: Estilização com animações e efeitos
- **JavaScript ES6**: Lógica de negócio e manipulação do DOM
- **Bootstrap 5.3**: Framework CSS responsivo
- **Bootstrap Icons**: Ícones vetoriais
- **LocalStorage API**: Persistência de dados local

## 📱 Responsividade

O sistema foi desenvolvido com design responsivo, adaptando-se automaticamente a:
- **Desktop**: Layout em colunas com cards organizados
- **Tablet**: Adaptação do grid e redimensionamento de elementos
- **Mobile**: Layout empilhado com botões e formulários otimizados

## 🔒 Limitações Conhecidas

- **Dados Temporários**: Dados são perdidos ao limpar cache do navegador
- **Usuário Único**: Sistema não possui autenticação de usuários
- **Backup Manual**: Não há backup automático dos dados
- **Capacidade Local**: Limitado pelo tamanho do localStorage

## 🚀 Melhorias Futuras

- [ ] Sistema de autenticação de usuários
- [ ] Backup automático para servidor
- [ ] Relatórios de vendas e ocupação
- [ ] Sistema de reservas online
- [ ] Integração com pagamentos
- [ ] Notificações por email/SMS
- [ ] Modo escuro (dark mode)
- [ ] Suporte offline (PWA)

## 📞 Suporte

Este sistema foi desenvolvido como projeto acadêmico. Para dúvidas ou sugestões sobre implementação, consulte o código-fonte comentado em cada arquivo.

---

**Sistema de Controle de Cinema v1.0**  
Desenvolvido com ❤️ usando Bootstrap e JavaScript vanilla