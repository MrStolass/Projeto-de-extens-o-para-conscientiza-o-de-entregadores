# Teste de QR Codes (Páginas Estáticas)

Projeto simples em HTML/CSS hospedado no **GitHub Pages** para testar o comportamento e a reação de usuários ao escanear diferentes QR Codes no celular.

O repositório conta com **4 rotas estáticas**: 1 página de validação legítima e 3 páginas de aviso educativo/pegadinha simulando links suspeitos.

## 📂 Estrutura do Projeto

```text
.
├── verdadeiro.html   # Tela de confirmação legítima
├── falso1.html       # Alerta visual vermelho ("Você caiu em um link malicioso")
├── falso2.html       # Estilo terminal/scanner simulado
├── falso3.html       # Aviso amarelo de atenção / teste falhou
└── README.md
```

## 🚀 Como Publicar no GitHub Pages

1. Faça o upload dos arquivos `.html` para a branch `main` deste repositório.
2. Acesse **Settings** > **Pages** no menu superior do repositório.
3. Em **Build and deployment**, selecione:
   * **Source:** `Deploy from a branch`
   * **Branch:** `main` e pasta `/ (root)`
4. Clique em **Save** e aguarde alguns instantes até o GitHub gerar a URL pública (`https://seu-usuario.github.io/nome-do-repositorio/`).

## 🔗 Rotas Disponíveis

Após ativar o GitHub Pages, cada arquivo responderá em sua própria URL estática:

* `.../verdadeiro.html`
* `.../falso1.html`
* `.../falso2.html`
* `.../falso3.html`

> **Dica:** Como o QR Code aponta para o nome do arquivo, você pode editar o texto ou o visual de qualquer `.html` a qualquer momento sem precisar gerar novos QR Codes.

## ⚠️ Aviso de Uso e Segurança

* **100% Estático e Inofensivo:** Nenhuma página coleta dados pessoais, cookies, localização ou informações do dispositivo.
* **Fins Educativos e Recreativos:** O projeto não imita telas de login, bancos, aplicativos de entrega ou sistemas de pagamento. O objetivo é apenas demonstrar, de forma segura, a importância de conferir o destino de um QR Code antes de acessá-lo.
