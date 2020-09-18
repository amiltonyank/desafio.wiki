### Desafio Yank


**Considerações Técnicas**

O código desenvolvido na linguagem JAVA. 


***



**Ferramentas utilizadas no WebCrawler:**
* Jsoup
* Selenium

***

**IDE-Desenvolvimento** **Eclipse Standard 4.4**: [https://www.eclipse.org/downloads/packages/release/luna/r/eclipse-standard-44](https://www.eclipse.org/downloads/packages/release/luna/r/eclipse-standard-44)

***


**1- Projeto: Desafio E-Commerce**

O Crawler vai acessar o link [Amazon dos melhores vendedores de livro.](https://www.amazon.com/gp/bestsellers/books/283155/ref=s9%20acad%20ri%20bw%20clnk/)

Os dados que devem ser coletados são: **Sequencia, Titulo, Sub-Titulo, Preço, Avaliação, Tipo capa, Link**


***


**2- Projeto: Desafio Nicks**

Desenvolver um projeto que acesse
https://www.4devs.com.br/gerador_de_nicks

Formulário deve ser preenchido automaticamente pela automação: 

   - Metodo             :**Aleatório**

   - Nº de Nicks a gerar: **50**

   - Números de letra   : **8**

O fluxo deve clicar em “**Gerar Nicks**”, e capturar os **50 Nicks** gerados.

Depois o fluxo deverá acessar a URL:[https://www.4devs.com.br/gerador_de_cpf: ](https://www.4devs.com.br/gerador_de_cpf: )
 
E gerar um CPF para cada Nick capturado anteriormente, no final o fluxo do Nicks e CPFS devem ser armazenados em um arquivo TXT,
separando os campos por “;” com nome do arquivo "**nickscpf_yank.txt**" no diretório do projeto.