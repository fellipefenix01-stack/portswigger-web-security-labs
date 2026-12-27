# [PortSwigger XSS] <Nome do Lab> — <Tipo: Reflected / Stored / DOM>

- **Plataforma:** PortSwigger Web Security Academy
- **Dificuldade:** Apprentice / Practitioner / Expert
- **CWE:** CWE-79 (Improper Neutralization of Input During Web Page Generation)
- **Severidade (CVSS 3.1):** <Score> (<Vector, ex.: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N>)
- **Alvo / Parâmetro / Método:** `<METHOD> /caminho?parametro=`

## 1. Resumo Executivo
Nesse laboratório uma simples função de rolagem automática de um blog transforma um fragmento da URL em uma Injeção de HTML dentro de um seletor $(). Essa vulnerabilidade abre espaço para um ataque de Self-xss com um <iframe> com onload para entregar o exploit para a vítima 

## 2. Reconhecimento e Contexto da Entrada
- Onde o input entra (source) e onde é renderizado/executado (sink).
- Comportamento observado (encoding, stripping, WAF/filtro, aspas, atributos HTML, JS context).

## 3. Reprodução Passo a Passo (PoC)
1. Passo numerado e reprodutível.
2. Payload final utilizado e por que ele contornou a restrição.

### Evidência HTTP (Request / Response)
```http
GET /exemplo?q=... HTTP/1.1
Host: lab.example.net
