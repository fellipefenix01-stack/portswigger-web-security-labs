# Relatório de Cross-Site Scripting (XSS)
Laboratório: XSS refletido em atributo com colchetes angulares codificados em HTML

De : Fellipe Marques Sales 

Quando alguém tenta realizar um ataque (XSS) Cross site script, em sua maioria se utiliza de < > que são chamados de angle brackets. para assim fazer o navegador criar uma TAG NOVA. No caso desse laboratório o servidor web codifica ou bloqueia os < > . Por isso tentar injetar um tag HTML nesse caso seria completamente inútil. Chamamos esse tipo de controle de HTML encoded
<img width="1583" height="640" alt="image" src="https://github.com/user-attachments/assets/2e66e2ea-cd2e-4422-9a66-31ca43c8dad9" />


Como podemos ver o HTML encoded transforma entradas maliciosas em texto puro assim evitando possível vulnerabilidade XSS
Porém quando vamos analisar o código do lab a fundo podemos ver algo interessante após realizar uma busca na ferramenta de pesquisa do site e examinar o código.

<img width="1170" height="339" alt="image" src="https://github.com/user-attachments/assets/6789d834-51e2-4248-b30b-079611a285a9" />
<img width="982" height="128" alt="image" src="https://github.com/user-attachments/assets/9e32e931-cefc-427a-b193-f6b3f9383bf0" />
Aqui podemos notar que o que digitamos na caixa de pesquisa é refletido diretamente em uma TAG HTML já existente no código abrindo espaço que que possamos utilizar uma brecha para realizar um ataque XSS refletido utilizando " (aspas) para fechar a tag  ( value ) 
<img width="1076" height="151" alt="image" src="https://github.com/user-attachments/assets/e94b21f7-2847-4af4-85e5-c133d4738a14" />

Assim logo após fechar a tag value com aspas, podemos injetar um atributo HTML malicioso da nossa escolha. Nesse caso usaremos onmouseover então após realizar essa análise podemos da prosseguimento para o XSS que ficara assim 

<img width="906" height="292" alt="image" src="https://github.com/user-attachments/assets/5d829bed-b91a-420c-8f2d-466c38611c18" />

Deixamos a aspas aberta no final, pois ela será fechada pelo próprio código da aplicação que possui sua aspas de fechamento no final

Dessa forma resolvemos o lab aplicando a vulnerabilidade de XSS refletido! Após uma analise fria do código e burlando o HTML encoded. 

<img width="1739" height="664" alt="image" src="https://github.com/user-attachments/assets/82c6509e-d39b-43e5-a20b-b82ab34ab5ba" />

E como podemos evitar esse tipo de vulnerabilidade? 

1 - Codificação por contexto : Tratar os dados de forma diferente dependendo de onde eles aparecem na página, codificando aspas duplas e simples dentro de atributos HTML

2 - Validação de protocolos : Bloquear pseudo-protocolos 

3 - Implementar o cabeçalho HTTP de CSP para proibir a execução de scripts inline não autorizados 
















