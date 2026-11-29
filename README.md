# Auto Layout Lab

Página educativa para quem usa Auto Layout no Figma e quer ver o flexbox equivalente no navegador.

🌐 **Site:** [https://autolayout-firstmobile.vercel.app/](https://autolayout-firstmobile.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/AutoLayout](https://github.com/JorgeRamalho/AutoLayout)

## Sobre

O Auto Layout Lab mostra, na hora, o CSS correspondente às propriedades de Auto Layout do Figma. Serve para quem está aprendendo flexbox ou passando um layout do Figma para a web. O diferencial é o playground: cada ajuste de direção, espaçamento e alinhamento atualiza a pré-visualização e o código, sem sair do navegador.

## Funcionalidades

- Playground com direção (horizontal ou vertical), gap, padding e alinhamento nos dois eixos, atualizando a pré-visualização e o CSS na hora
- Seção de conceitos com direction, gap, padding, alignment, sizing (HUG e FILL) e wrap, cada um ligado à propriedade CSS correspondente
- Tabela de referência que traduz Auto Layout do Figma para CSS
- Botão para alternar entre tema claro e tema escuro
- Cabeçalho fixo com navegação para Conceitos, Playground e Mapa
- Layout que empilha as seções em telas estreitas

## Tecnologias

- HTML, CSS e JavaScript, todos no arquivo `index.html`
- Flexbox e variáveis CSS de espaçamento, cor e tipografia
- Fontes DM Sans e JetBrains Mono (Google Fonts)

## Como executar

```bash
git clone https://github.com/JorgeRamalho/AutoLayout.git
cd AutoLayout
```

Abra o arquivo `index.html` no navegador. O projeto não tem `package.json` nem script de instalação.

Para servir a pasta em um endereço local:

```bash
python3 -m http.server 8000
```

O site abre em `http://localhost:8000`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página única: marcação, estilos, playground e script |
| `README.md` | Documentação do projeto |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
