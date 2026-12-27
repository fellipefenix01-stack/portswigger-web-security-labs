# [PortSwigger XSS] <Nome do Lab> — <Tipo: Reflected / Stored / DOM>
De : Fellipe Marques Sales
- **Plataforma:** PortSwigger Web Security Academy
- **Dificuldade:** Apprentice / Practitioner / Expert
- **CWE:** CWE-79 (Improper Neutralization of Input During Web Page Generation)
- **Severidade (CVSS 3.1):** <Score> (<Vector, ex.: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N>)
- **Alvo / Parâmetro / Método:** `<METHOD> /caminho?parametro=`

## 1. Resumo Executivo
Nesse laboratório uma simples função de rolagem automática de um blog transforma um fragmento da URL em uma Injeção de HTML dentro de um seletor $(). Essa vulnerabilidade abre espaço para um ataque de Self-xss com um <iframe> com onload para entregar o exploit para a vítima 

## 2. Reconhecimento e Contexto da Entrada
## Etapa 1
O evento window.onhashchange só dispara quando o trecho após "#" muda após a página já ter carregado. Pressionar Enter de novo na mesma URL não aciona o evento

<img width="542" height="92" alt="image" src="https://github.com/user-attachments/assets/fb3638a3-ade5-4f34-b6a0-78393e478489" />

` $(window).on('hashchange', function(){ `

## Etapa 2 · Source

Extração e decodificação da hash
location.hash.slice(1) remove o símbolo "#" inicial, e decodeURIComponent() desfaz a codificação de URL (como %20 ou %3C), entregando a string controlada pelo usuário.

<img width="560" height="102" alt="image" src="https://github.com/user-attachments/assets/5ca09bca-9ef4-43a6-bc51-e9641101b1ae" />

`var post = $('section.blog-list h2:contains(' + decodeURIComponent(window.location.hash.slice(1)) + ')');`
## Etapa 3 · Sink Vulnerável
Injeção no seletor jQuery $()
Em vez de atuar apenas como seletor CSS buscando o <h2> dentro de section.blog-list, o seletor $() do jQuery cria elementos HTML reais quando recebe tags como <img src=x onerror=print()>.
<img width="560" height="102" alt="image" src="https://github.com/user-attachments/assets/fcc7f58e-4b52-4bd1-b043-53398b2ddc1c" />








## 3. Reprodução Passo a Passo (PoC)
1. Passo numerado e reprodutível.
2. Payload final utilizado e por que ele contornou a restrição.

### Evidência HTTP (Request / Response)
```http
GET /exemplo?q=... HTTP/1.1
Host: lab.example.net
