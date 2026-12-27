# [PortSwigger XSS] DOM XSS in jQuery selector sink using a hashchange event — <Tipo: DOM XSS>
De : Fellipe Marques Sales
- **Plataforma:** PortSwigger Web Security Academy
- **Dificuldade:** Apprentice
- **CWE:** CWE-79 (Improper Neutralization of Input During Web Page Generation)
- **Severidade (CVSS 3.1):** alta
- **Alvo / Parâmetro / Método:** `GET /#<fragment> (DOM / location.hash via hashchange, sem query string no servidor)`

# 1. Resumo Executivo
Nesse laboratório uma simples função de rolagem automática de um blog transforma um fragmento da URL em uma Injeção de HTML dentro de um seletor $(). Essa vulnerabilidade abre espaço para um ataque de Self-xss com um <iframe> com onload para entregar o exploit para a vítima 

## 2. Reconhecimento e Contexto da Entrada
## Etapa 1
O evento window.onhashchange só dispara quando o trecho após "#" muda após a página já ter carregado. Pressionar Enter de novo na mesma URL não aciona o evento

<img width="545" height="119" alt="image" src="https://github.com/user-attachments/assets/ad8a6a3c-2d7b-4496-bd70-39b33a386b2d" />

` $(window).on('hashchange', function(){ `

## Etapa 2 · Source

Extração e decodificação da hash
location.hash.slice(1) remove o símbolo "#" inicial, e decodeURIComponent() desfaz a codificação de URL (como %20 ou %3C), entregando a string controlada pelo usuário.

<img width="544" height="124" alt="image" src="https://github.com/user-attachments/assets/2d591ade-2853-413a-b1d7-b9afdee050a8" />

`(' + decodeURIComponent(window.location.hash.slice(1)) + ')');`
## Etapa 3 · Sink Vulnerável

Injeção no seletor jQuery $()
Em vez de atuar apenas como seletor CSS buscando o h2 dentro de section.blog-list, o seletor $() do jQuery cria elementos HTML reais quando recebe tags como img src=x onerror=print().

<img width="544" height="124" alt="image" src="https://github.com/user-attachments/assets/0b50ff17-2b0d-4d27-b655-b6922fe1b6c9" />

`var post = $('section.blog-list h2:contains`

## Etapa 4 · Recurso Legítimo
Rolagem automática com scrollIntoView()
Quando a hash corresponde ao título de um post existente, o código obtém o elemento DOM via .get(0) e chama scrollIntoView() para rolar a página até a postagem.

<img width="548" height="122" alt="image" src="https://github.com/user-attachments/assets/db172160-a455-4ba4-8588-8429523cada5" />

`if (post) post.get(0).scrollIntoView();`

# 3. Reprodução Passo a Passo (PoC)
Se você copiar a URL `https://example.com/#<img src=x onerror=print()>` e enviá-la diretamente à vítima, o navegador abre a página já com aquela hash definida. Como o valor após # não mudou depois que o script carregou, window.onhashchange nunca dispara.
A solução do atacante é hospedar uma página própria (no Exploit Server) contendo um <iframe> que carrega a página do blog com uma hash vazia (/#) e, no evento onload, concatena o payload ao src.
<img width="960" height="320" alt="image" src="https://github.com/user-attachments/assets/c7771b9c-3393-4c5a-b4c2-40d99d25a39c" />

Monte o <iframe> malicioso e simule a entrega à vítima
<img width="837" height="411" alt="image" src="https://github.com/user-attachments/assets/26306856-cfa3-4358-a79e-2514dc655bbb" />

`<iframe src="https://example.com/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>`

`<iframe src="https://example.com/#`

Carregou https://example.com/# com sucesso.

`onload="this.src+='<img src=x onerror=print()>'">`

onload concatenou img src=x onerror=print() à hash.

hashchange & XSS
onhashchange disparou → print() executado!
Exploit entregue à vítima! O iframe carregou o blog com "#", alterou a hash no onload e disparou print() na sessão da vítima.

  
### 4. Recomendações Estruturadas para Remediação e Neutralização
1\. Eliminação do Seletor Vulnerável e Adoção de APIs Nativas
**Substituição da Função** **$()** **por Seletores Nativos**: O uso da função `$()` do jQuery para avaliar variáveis vindas do hash deve ser descontinuado. A busca de elementos no DOM deve ser feita com seletores nativos estritos, como `document.querySelector` ou `document.querySelectorAll`.


2\. Sanitização e Validação do Fragmento de Hash
**Validação por Lista de Permissões (Allowlist)**: Antes de processar qualquer valor extraído de `window.location.hash` ou `decodeURIComponent`, a aplicação deve validar rigorosamente o conteúdo contra uma lista de permissões (*allowlist*). A entrada deve aceitar exclusivamente caracteres alfanuméricos e hífens correspondentes a identificadores válidos, rejeitando qualquer caractere de marcação como `&lt;` ou `&gt;`.

3\. Manipulação Segura de Dados de URL
Todos os dados lidos a partir do fragmento de hash devem ser manipulados estritamente como strings literais. Caso haja necessidade de atribuir ou comparar textos na interface, deve-se utilizar a propriedade `textContent` dos nós do DOM, que interpreta o conteúdo puramente como texto sem executar marcações HTML.

