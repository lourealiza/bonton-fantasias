# Instruções de Configuração - Bon Ton Fantasias

## 📍 Como Obter o Iframe Correto do Google Maps

1. Acesse [Google Maps](https://www.google.com/maps)
2. Digite no campo de busca: **Rua Nove de Julho, 393, Centro, Araraquara - SP**
3. Clique no endereço quando aparecer nos resultados
4. Clique no botão **"Compartilhar"**
5. Selecione a aba **"Incorporar um mapa"**
6. Escolha o tamanho desejado (recomendado: Médio)
7. Copie o código HTML fornecido
8. Substitua o iframe atual no arquivo `index.html` (linha 288-297)

## 📞 Configuração de Contatos

### Telefone e WhatsApp
No arquivo `index.html`, atualize os seguintes campos:

- **Linha 95**: Telefone fixo (se houver)
  ```html
  <a href="tel:+5516XXXXXXXX">(16) XXXX-XXXX</a>
  ```

- **Linha 99**: Link do WhatsApp
  ```html
  <a href="https://wa.me/5516999999999?text=...">
  ```
  Substitua `5516999999999` pelo número completo com DDD (formato: 5516999999999)

- **Linha 12**: Botão WhatsApp flutuante
  ```html
  <a href="https://wa.me/5516999999999?text=...">
  ```

### E-mail
- **Linha 103**: Atualize o endereço de e-mail
  ```html
  <a href="mailto:contato@bontonfantasias.com.br">
  ```

## 📸 Adicionando Imagens à Galeria

### Opção 1: Substituir Placeholders
1. Crie uma pasta `images/` na raiz do projeto
2. Adicione suas imagens nesta pasta
3. No arquivo `index.html`, substitua os elementos `.gallery-placeholder` por:
   ```html
   <img src="images/nome-da-imagem.jpg" alt="Descrição da imagem">
   ```

### Opção 2: Via JavaScript
1. Adicione as imagens na pasta `images/`
2. No arquivo `script.js`, atualize a função `addSampleImagesToGallery()` (linha 200)
3. Descomente e configure o código para carregar as imagens dinamicamente

## 🔗 Links de Redes Sociais

No arquivo `index.html`, atualize os links no footer:

- **Instagram** (linha ~350):
  ```html
  <a href="https://www.instagram.com/seu-usuario-instagram">
  ```

- **Facebook** (linha ~355):
  ```html
  <a href="https://www.facebook.com/sua-pagina-facebook">
  ```

## 📧 Configuração do Formulário de Contato

O formulário atualmente apenas exibe uma mensagem no console. Para funcionar em produção, você precisa:

### Opção 1: EmailJS (Recomendado - Gratuito)
1. Crie uma conta em [EmailJS](https://www.emailjs.com/)
2. Configure um serviço de email
3. Obtenha suas credenciais (Service ID, Template ID, Public Key)
4. No arquivo `script.js`, substitua o código do formulário (linha 150) por:
   ```javascript
   emailjs.send('SERVICE_ID', 'TEMPLATE_ID', formData, 'PUBLIC_KEY')
       .then(() => {
           // Sucesso
       })
       .catch((error) => {
           // Erro
       });
   ```

### Opção 2: Formspree (Gratuito)
1. Crie uma conta em [Formspree](https://formspree.io/)
2. Crie um novo formulário
3. Copie o endpoint fornecido
4. No arquivo `script.js`, atualize o fetch (linha 150):
   ```javascript
   fetch('https://formspree.io/f/SEU_ENDPOINT', {
       method: 'POST',
       headers: { 'Content-Type': 'application/json' },
       body: JSON.stringify(formData)
   })
   ```

### Opção 3: Backend Próprio
Configure um servidor backend para receber e processar os dados do formulário.

## 🎨 Personalização de Cores

As cores principais estão definidas no arquivo `styles.css` nas variáveis CSS (linhas 2-8):

```css
:root {
    --color-black: #000000;
    --color-white: #FFFFFF;
    --color-yellow: #FFD700;
    --color-yellow-dark: #FFC107;
    --color-yellow-light: #FFF9C4;
}
```

Você pode ajustar essas cores conforme necessário para corresponder exatamente à identidade visual da marca.

## 📱 Teste de Responsividade

Antes de publicar, teste o site em:
- Desktop (1920px+)
- Tablet (768px - 1024px)
- Mobile (320px - 767px)

Use as ferramentas de desenvolvedor do navegador (F12) para testar diferentes tamanhos de tela.

## 🚀 Publicação

### Opção 1: GitHub Pages (Gratuito)
1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Vá em Settings > Pages
4. Selecione a branch main
5. Seu site estará disponível em `https://seu-usuario.github.io/nome-do-repo`

### Opção 2: Netlify (Gratuito)
1. Acesse [Netlify](https://www.netlify.com/)
2. Faça drag-and-drop da pasta do projeto
3. Seu site estará online instantaneamente

### Opção 3: Hospedagem Tradicional
1. Contrate um serviço de hospedagem
2. Faça upload dos arquivos via FTP
3. Configure o domínio (se necessário)

## ✅ Checklist Antes de Publicar

- [ ] Logo adicionado (`BonTon Logo.jpg`)
- [ ] Telefone e WhatsApp atualizados
- [ ] E-mail atualizado
- [ ] Google Maps configurado corretamente
- [ ] Links de redes sociais atualizados
- [ ] Imagens da galeria adicionadas
- [ ] Formulário de contato configurado
- [ ] Testado em diferentes navegadores
- [ ] Testado em dispositivos móveis
- [ ] Todas as informações estão corretas

---

**Dúvidas?** Entre em contato com o desenvolvedor ou consulte a documentação do README.md

