# Site Institucional - Contabilidade Fumagalli

Site institucional simples, estático e responsivo para apresentação da **Contabilidade Fumagalli**, com foco em clareza das informações e conversão de contatos.

## Estrutura

- `index.html`: página principal com seções de **hero**, **sobre**, **serviços**, **diferenciais**, **clientes** e **contato**.
- `assets/css/style.css`: estilos globais, layout responsivo e tema escuro moderno.
- `assets/js/main.js`: navegação mobile, scroll suave e atualização automática do ano no rodapé.
- `docs/Apresentação Contabilidade Fumagalli.pdf`: material base de referência de conteúdo.

## Como visualizar o site

### Opção 1: Abrir direto no navegador

1. Abra o arquivo `index.html` diretamente no navegador (clique duas vezes ou use *Abrir com*).
2. A navegação e os estilos funcionarão normalmente (não há back-end).

### Opção 2: Servidor local com Node (recomendado)

1. Garanta que o **Node.js** esteja instalado.
2. No diretório do projeto, rode:

```bash
npm install
npm run dev
```

3. Acesse o endereço mostrado no terminal (normalmente `http://localhost:4173` ou similar, dependendo da ferramenta usada para servir).

> Caso prefira outra ferramenta de servidor estático (http-server, live-server, extensão do VS Code, etc.), basta apontar para a raiz do projeto.

## Personalização

- **Texto e seções**: ajuste os conteúdos diretamente no `index.html`.
- **Cores e fontes**: edite as variáveis CSS em `assets/css/style.css` (bloco `:root`).
- **Contato**: substitua e-mail, telefone e endereço reais na seção `#contato`.


