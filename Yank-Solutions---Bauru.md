### Desafio Yank


**Considerações Técnicas**

O código desenvolvido na linguagem JAVA. 


***



**Ferramentas utilizadas no WebCrawler:**
* Jsoup
* Selenium

***


**Banco de Dado utilizado: Mysql** 


 Host      : **develooper.com.br**

 Banco  : **amilton_yank**

 user_name : **amilton_yank**

 password  : **123456**

 port      : **3306**

***


**Tabela Ecommerce:**

 CREATE TABLE `Ecommerce` (

  `id_ecommerce` int(11) NOT NULL AUTO_INCREMENT,

  `seq` varchar(20) COLLATE utf8_unicode_ci DEFAULT NULL,

  `title` varchar(200) COLLATE utf8_unicode_ci DEFAULT NULL,

  `subTitle` varchar(200) COLLATE utf8_unicode_ci DEFAULT NULL,

  `preco` decimal(18,4) DEFAULT NULL,

  `avaliacao` varchar(100) COLLATE utf8_unicode_ci DEFAULT NULL,

  `tipocapa` varchar(100) COLLATE utf8_unicode_ci DEFAULT NULL,

  `link` text COLLATE utf8_unicode_ci,

  PRIMARY KEY (`id_ecommerce`)

) ENGINE=InnoDB AUTO_INCREMENT=1426 DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;


***

**IDE-Desenvolvimento** **Eclipse Standard 4.4**: [https://www.eclipse.org/downloads/packages/release/luna/r/eclipse-standard-44](https://www.eclipse.org/downloads/packages/release/luna/r/eclipse-standard-44)

***


**1- Projeto: Desafio E-Commerce**

O Crawler vai acessar o link [Amazon dos melhores vendedores de livro.](https://www.amazon.com/gp/bestsellers/books/283155/ref=s9%20acad%20ri%20bw%20clnk/)

Os dados que devem ser coletados são: **Sequencia, Titulo, Sub-Titulo, Preço, Avaliação, Tipo capa, Link**
Projeto vai extrair os dados e salvar no banco de dados conforme as informação de acesso acima.

Relatório em tela:

1. QUATRO MELHORES VENDEDORES DE LIVROS MAIS BEM AVALIADOS.
2. MAIOR E MENOR PREÇO.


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


***

**Conclusão Final:**
 Foi desenvolvido 2 desafio de Analise, logica de programação e desenvolvimento na linguagem Java.
 
 **Etapa para Desenvolvimento**:

  12 e 13 -> Conhecimento da linguagem JAVA e ambiente de desenvolvimento.  

  14 e 15 -> Analisando as ferramentas e instalando as libs.  

  16 e 17 -> Desenvolvendo o Desafio E-Commerce e Desafio dos Nicks.  

  17 e 18 -> Criando repositório GitHab e Google Drive
 