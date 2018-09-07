### Configuração do ambiente para um novo projeto (Windows)

#### Instalando e configurando o Maven

É necessário ter o **[JDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html)** instalado, a variável de ambiente `JAVA_HOME` já definida e baixar o **[binary zip archive](maven.apache.org/download.cgi)** do **Maven**. Algo parecido com `apache-maven-3.5.4-bin.zip`.

Crie a variável `M2_HOME` e o caminho para a pasta do Maven.

<img src="https://github.com/dekxside/StockpileDrySlept/blob/master/Misc/mv1.png" alt="MVN-1" width="380" height="380">

Depois adicione `%M2_HOME%\bin` à variável `Path`.

<img src="https://github.com/dekxside/StockpileDrySlept/blob/master/Misc/mv2.png" alt="MVN-1" width="380" height="380">

Após isso use o comando `mvn -version` no terminal para confirmar a instalação.

Caso apareça um erro dizendo que o `JAVA_HOME` não foi encontrado no ambiente, crie uma nova variável chamada `JAVA_HOME` (sem excluir a anterior) e adicione o caminho do jdk. 

#### Criando um projeto Maven

No **Eclipse EE**, crie um projeto **Maven**.

<img src="https://github.com/dekxside/StockpileDrySlept/blob/master/Misc/g1.jpg" alt="Img-1" width="380" height="380">

Na tela de seleção do archetype, escolha *maven-archetype-webapp*.

<img src="https://github.com/dekxside/StockpileDrySlept/blob/master/Misc/g2.jpg" alt="Img-2" width="380" height="380">

Nomeie o **Group Id**, *com.sicone* no nosso caso, e no **Artifact Id** coloque *sicone*. Caso tenha dúvidas quanto ao que colocar nesses campos, veja o [guia de convenção](https://maven.apache.org/guides/mini/guide-naming-conventions.html) do Maven.

<img src="https://github.com/dekxside/StockpileDrySlept/blob/master/Misc/g3.jpg" alt="Img-3" width="380" height="380">

##### Solução do erro relacionado a plugins do Maven
````
Could not calculate build plan: Plugin org.apache.maven.plugins:maven-resources-plugin:2.6 or one of its dependencies could not be resolved: Failed to read artifact descriptor for org.apache.maven.plugins:maven-resources-plugin:jar:2.6
Plugin org.apache.maven.plugins:maven-resources-plugin:2.6 or one of its dependencies could not be resolved: Failed to read artifact descriptor for org.apache.maven.plugins:maven-resources-plugin:jar:2.6
````

Clique com o botão direito no projeto, vá em ***Maven*** e ***Update project***.

<img src="https://github.com/dekxside/StockpileDrySlept/blob/master/Misc/e1.jpg" alt="Erro-1" width=380 heigth=380>

Selecione a opção ***Force update of Snapshots/Releases*** e de Ok.

<img src="https://github.com/dekxside/StockpileDrySlept/blob/master/Misc/e2.jpg" alt="Erro-2" width=380 heigth=380>

Deve aparecer um aviso sobre o `Java Build Path`. Abra o arquivo `pom.xml` e adicione a seguinte dependência dentro de `<dependencies>`:
````
<dependency>
  <groupId>javax.servlet</groupId>
  <artifactId>javax.servlet-api</artifactId>
  <version>3.1.0</version>
  <scope>provided</scope>
</dependency>
 ````

##### Adicionando o Spring



##### Adicionando o Hibernate


>Referência: http://luizricardo.org/2014/06/instalando-configurando-e-usando-o-maven-para-gerenciar-suas-dependencias-e->seus-projetos-java/
>http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html