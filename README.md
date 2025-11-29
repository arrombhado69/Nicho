# Aura Natural - Site Estático

Um site completo de e-commerce para Aura Natural com todas as funcionalidades em arquivos estáticos (HTML, CSS, JavaScript).

## 📁 Estrutura

```
static-export/
├── index.html           # Arquivo HTML principal
├── assets/
│   ├── index-*.css     # Estilos compilados
│   └── index-*.js      # JavaScript compilado
├── images/             # Todas as imagens do site
└── README.md          # Este arquivo
```

## ✨ Funcionalidades Incluídas

✅ **Menu de Navegação** - Acessa todas as páginas  
✅ **Página Inicial** - Hero com apresentação elegante  
✅ **Sobre Nós** - Missão e valores da empresa  
✅ **5 Produtos Premium** - Com imagens reais:
   - Sabonete Facial
   - Argila Purificante
   - Óleos Naturais
   - Body Splash Summer
   - Creme Nutritivo

✅ **Assinatura Mensal** - Opções Feminino/Masculino com Essential e Premium  
✅ **Caixa Surpresa** - Produtos aleatórios em 2 versões  
✅ **Teste de Pele** - Quiz interativo para identificar tipo de pele  
✅ **Cadastro de Clientes** - Formulário completo  
✅ **Equipe** - Apresentação de todos os 9 membros  
✅ **Dark Mode** - Suporte a tema escuro  

## 🚀 Como Usar

### Opção 1: Abrir Direto no Navegador
1. Abra `index.html` diretamente no seu navegador
2. O site funciona completamente offline (menos requisições de fontes do Google)

### Opção 2: Servir Localmente
```bash
# Com Python 3
python -m http.server 8000

# Depois acesse: http://localhost:8000
```

### Opção 3: Deploy em Hosting
1. Faça upload da pasta `static-export` completa para seu hosting
2. Configure a raiz do site para apontar para essa pasta
3. Tudo funcionará normalmente

## 📊 Tamanho dos Arquivos

- **HTML**: 1.1 KB
- **CSS**: 81.77 KB (gzipped: 13.15 KB)
- **JavaScript**: 335.60 KB (gzipped: 103.52 KB)
- **Imagens**: ~1.4 MB (18 imagens otimizadas)
- **Total**: ~1.9 MB

## 🔧 Customizações

Para fazer mudanças, você precisa:
1. Editar os arquivos fonte no projeto React
2. Rodar `npm run build`
3. Copiar novamente os arquivos para `static-export`

## 📱 Responsividade

O site é totalmente responsivo e funciona perfeitamente em:
- ✅ Desktop (1920px+)
- ✅ Tablet (768px - 1024px)
- ✅ Mobile (até 767px)

## 🎨 Tema

- **Cores**: Turquesa, Roxo, Aqua e Bege
- **Fontes**: Playfair Display (títulos) e Poppins (corpo)
- **Design**: Elegante, orgânico com elementos florais

## 📧 Contato

- Email: contato@auranatural.com.br
- Telefone: +55 11 9999-9999
- Local: São Paulo, SP

---

**Criado com ❤️ para Aura Natural**
