# ⚙️ Como Fazer Deploy no GitHub Pages

## Passo 1: Preparar seu repositório

```bash
# Clone seu repositório
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio

# Copie a pasta static-export para a raiz do repositório
```

## Passo 2: Configurar GitHub Pages

No repositório GitHub:
1. Vá em **Settings**
2. Clique em **Pages** no menu esquerdo
3. Em "Branch", selecione a branch onde estão os arquivos
4. Em "Folder", escolha `/static-export` (ou a pasta onde colocou os arquivos)
5. Clique em **Save**

## Passo 3: Aguardar o deploy

GitHub Pages levará alguns minutos para fazer o deploy. Após concluído, seu site estará em:

```
https://seu-usuario.github.io/seu-repositorio/
```

## 🔴 Se a página ficar branca:

### Solução 1: Limpar Cache
1. Ctrl+Shift+Delete (abra histórico)
2. Limpe "Cookies e outros dados de site"
3. Recarregue a página

### Solução 2: Verificar console do navegador
1. Pressione **F12** para abrir o DevTools
2. Vá na aba **Console**
3. Procure por erros vermelhos
4. Envie uma screenshot dos erros

### Solução 3: Verificar os arquivos foram copiados
```bash
# Na sua pasta static-export, você deve ter:
ls
# index.html ✅
# 404.html ✅
# assets/ ✅ (com CSS e JS)
# images/ ✅ (com 18 imagens)
```

## ✅ Se funcionou:

Acesse: `https://seu-usuario.github.io/seu-repositorio/#/`

- Home: `https://seu-usuario.github.io/seu-repositorio/#/`
- Produtos: `https://seu-usuario.github.io/seu-repositorio/#/`
- Assinatura: `https://seu-usuario.github.io/seu-repositorio/#/subscriptions`
- Caixa Surpresa: `https://seu-usuario.github.io/seu-repositorio/#/surprise-box`
- Quiz: `https://seu-usuario.github.io/seu-repositorio/#/skin-quiz`
- Cadastro: `https://seu-usuario.github.io/seu-repositorio/#/register`

## 💡 Dica importante:

Se você está usando um **domínio personalizado** no GitHub Pages, as URLs podem ser diferentes. Nesse caso:
- Remova `/seu-repositorio` das URLs acima

---

**Pronto! Seu site estático estará online!** 🚀
