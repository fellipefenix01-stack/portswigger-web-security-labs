# [PortSwigger XSS] <Nome do Lab> — <Tipo: Reflected / Stored / DOM>

- **Plataforma:** PortSwigger Web Security Academy
- **Dificuldade:** Apprentice / Practitioner / Expert
- **CWE:** CWE-79 (Improper Neutralization of Input During Web Page Generation)
- **Severidade (CVSS 3.1):** <Score> (<Vector, ex.: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N>)
- **Alvo / Parâmetro / Método:** `<METHOD> /caminho?parametro=`

## 1. Resumo Executivo
Nesse laboratório uma simples função de rolagem automática de um blog transforma um fragmento da URL em uma Injeção de HTML dentro de um seletor $(). Essa vulnerabilidade abre espaço para um ataque de Self-xss com um <iframe> com onload para entregar o exploit para a vítima 

## 2. Reconhecimento e Contexto da Entrada
O evento window.onhashchange só dispara quando o trecho após "#" muda após a página já ter carregado. Pressionar Enter de novo na mesma URL não aciona o evento.
<img width="542" height="92" alt="image" src="https://github.com/user-attachments/assets/fb3638a3-ade5-4f34-b6a0-78393e478489" />
` $(window).on('hashchange', function(){ `

Extração e decodificação da hash
location.hash.slice(1) remove o símbolo "#" inicial, e decodeURIComponent() desfaz a codificação de URL (como %20 ou %3C), entregando a string controlada pelo usuário.
<img width="536" height="95" alt="image" src="https://github.com/user-attachments/assets/36625853-a099-44b5-87f4-5f37d23587b1" />




## 3. Reprodução Passo a Passo (PoC)
1. Passo numerado e reprodutível.
2. Payload final utilizado e por que ele contornou a restrição.

### Evidência HTTP (Request / Response)
```http
GET /exemplo?q=... HTTP/1.1
Host: lab.example.net
