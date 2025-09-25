# Gerador de QR Code

Uma aplicação web simples e elegante para gerar códigos QR a partir de URLs ou texto.

## 📱 Funcionalidades

-   ✅ Geração de QR Codes a partir de URLs ou texto
-   ✅ Interface limpa e responsiva
-   ✅ Validação de entrada (não permite gerar QR Code vazio)
-   ✅ Suporte a tecla Enter para gerar código
-   ✅ Animações suaves na interface
-   ✅ Design moderno com cores atrativas

## 🚀 Como usar

1. Abra o arquivo `index.html` em qualquer navegador web
2. Digite uma URL ou texto no campo de entrada
3. Clique em "Gerar QR Code" ou pressione Enter
4. O QR Code será exibido abaixo do formulário

## 🛠️ Tecnologias utilizadas

-   **HTML5** - Estrutura da página
-   **CSS3** - Estilização e animações
-   **JavaScript (Vanilla)** - Funcionalidades interativas
-   **Google Fonts** - Fonte Roboto
-   **QR Server API** - Geração dos códigos QR

## 📁 Estrutura do projeto

```
geradorQrCode/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos da aplicação
├── js/
│   └── scripts.js      # Lógica JavaScript
├── img/
│   └── qrcode.png      # Imagem padrão do QR Code
└── README.md           # Documentação do projeto
```

## 🎨 Características do design

-   **Cores**: Verde vibrante (#34db71) no fundo, branco no container
-   **Tipografia**: Roboto do Google Fonts
-   **Layout**: Centralizado e responsivo
-   **Animações**: Transições suaves no container e QR Code
-   **UX**: Feedback visual durante a geração do código

## 🔧 Funcionalidades técnicas

### Geração de QR Code

-   Utiliza a API gratuita do QR Server (`https://api.qrserver.com/v1/create-qr-code/`)
-   Tamanho padrão: 150x150 pixels
-   Suporte a qualquer tipo de texto ou URL

### Validações

-   Impede geração de QR Code com campo vazio
-   Limpa automaticamente a área do QR Code quando o campo é esvaziado
-   Feedback visual durante o processo de geração

### Interatividade

-   Clique no botão para gerar
-   Tecla Enter para gerar rapidamente
-   Hover effects nos elementos interativos

## 🌐 Compatibilidade

-   ✅ Chrome
-   ✅ Firefox
-   ✅ Safari
-   ✅ Edge
-   ✅ Dispositivos móveis

## 📝 Como contribuir

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👨‍💻 Autor

Desenvolvido com ❤️ para facilitar a geração de códigos QR.

---

**Nota**: Este projeto utiliza a API pública do QR Server para gerar os códigos QR. Certifique-se de ter conexão com a internet para o funcionamento da aplicação.
