# Conceito
Nesta seção, abordaremos o que é o Selenium, suas funcionalidades principais e como ele pode ser utilizado para automação de testes em aplicações web.

Selenium é um framework para testar aplicativos web. O Selenium fornece uma ferramenta de reprodução para a criação de testes funcionais sem a necessidade de aprender uma linguagem de script de teste. Ele executa testes de funcionalidades da aplicação web e testes de compatibilidade entre browser e plataformas diferentes.

# Instalação
Aqui, você encontrará um guia passo a passo para configurar o Selenium no seu ambiente de desenvolvimento, incluindo dicas e soluções para possíveis problemas.

## VISUAL CODE
Primeiramente é necessário fazer download do chrome driver, para isso pesquise chromedriver download, acesse o primeiro site, e clique em "[painel de disponibilidade do Chrome for Testing]". Após isso você sera encaminhado para outro site e dentro dele deve procurar pela coluna binary que tenha o nome chromedriver e a platform win64.
![image](https://github.com/user-attachments/assets/b547020a-9233-465c-a449-ba7764ebfa4e)
![image](https://github.com/user-attachments/assets/9891a2d6-bada-4bdc-bd02-a226a6a0c930)
![image](https://github.com/user-attachments/assets/e986ec49-86c0-4d1b-9f3e-76a2a19c6d4e)
Agora copie o link e cole em uma aba nova do google chrome, dessa forma vai baixar o arquivo do chrome driver.
Após isso entre no arquivo zipado, entre na pasta que tem la dentro e selecione o chromedriver, copie ele e cole em uma pasta que esteja aberta no seu Visual Studio Code. 

![image](https://github.com/user-attachments/assets/ec5dd00d-6beb-4139-a855-552dc94de294)
![image](https://github.com/user-attachments/assets/79bd3622-5f7e-4b9a-a6cf-2e4aa9caa232)
![image](https://github.com/user-attachments/assets/7d993531-875c-44d1-ba56-56e6ed8cb01f)
![image](https://github.com/user-attachments/assets/0b5c7e64-0164-49eb-b06f-1974580227b4)
Por fim entre no Visual Studio Code, baixe a biblioteca python, dê um pip install Selenium no terminal e crie um arquivo .py, dentro deste arquivo desenvolva seu código. Ao final tem o link de um código básico que pode ser usado, você pode mudar o link do site que quer entrar e o que quer pesquisar, ou se quiser pode fazer outras alterações que você desejar. Você pode rodar o projeto dando play no código ou através do python nome do arquivo.
![image](https://github.com/user-attachments/assets/d0936b8e-bcf8-4662-b924-999236a11cbf)
![image](https://github.com/user-attachments/assets/4fb37202-8599-48e9-bf28-096dc48e759b)
![image](https://github.com/user-attachments/assets/bdf54bb2-65bf-4bdf-a5e8-2e22a7072482)
![image](https://github.com/user-attachments/assets/ea001b46-ef44-41df-a39d-b1af5ce0226c)
https://docs.google.com/document/d/1ybrMQFffuQq9hZQDPjYVoSIdTOwakdQXWx7T6Di3xwI/edit?usp=sharing



## INTELLIJ
### Bainxando o Selenium pelo Plugin
OBS: IntelliJ Community não possui Selenium, por isso o passo a passo refere-se a versão 2024.2.4

Antes de acessar a documentação, é necessário verificar se o pluggin do Selenium está instalado, para isso siga os próximos passos:

![image](https://github.com/user-attachments/assets/600fa7e8-004b-4d91-bfad-bdc70c25866b)
Clique na opção Sellenium se já possuir e siga para a documentação, caso contrario, clique em Plugins, conforme a imagem abaixo:

![image](https://github.com/user-attachments/assets/87833f12-7954-458c-b982-73e3df4c3bd8)
Após isso em Marketplace procure por Test Automation e instale, após siga para a documentação.

![image](https://github.com/user-attachments/assets/455adeef-97fa-4129-890a-54f87861e5da)

### Baixando o selenium pelas dependencias do maven

Buscando as dependencias do selenium para o maven

Link WebDriverManager - https://mvnrepository.com/artifact/io.github.bonigarcia/webdrivermanager/5.9.2
Link SeleniumChromeDriver - https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-chrome-driver

Ao acessar um dos links clique no local indicado  e na ultima versão disponível 

![DowloadWebDriverManager](https://github.com/user-attachments/assets/bf7fb35a-378c-405b-9ad4-b5f22c4ba108)

Após escolher a versão, irá abrir a aba indicada abaixo, após isso, copie a dependencia que esta na caixa de teto indicada e adicione ela a suas dependencias no pom.xml 

![DependenciasImagem](https://github.com/user-attachments/assets/15d17237-3c9c-4c88-b195-97ed20494829)

Após fazer isso com o primeiro link, repita o processo para o segundo link.

Pronto! Ao adicionar as dependencias no maven voce precisa atualizar as dependencias.

### Atualizando as dependencias 

 Abra o painel do maven e clique no local indicado para atualizar as dependencias

![Atualizando Dependencias](https://github.com/user-attachments/assets/ba3f69e1-5ac0-4cf8-a1f1-1157f47654db)

 Pronto, você concluiu a instalação e está pronto para utilizar o selenium!

### Exemplo de código:
  import io.github.bonigarcia.wdm.WebDriverManager;
  import org.openqa.selenium.By;
  import org.openqa.selenium.WebDriver;
  import org.openqa.selenium.WebElement;
  import org.openqa.selenium.chrome.ChromeDriver;

  public class Teste {
    public static void main(String[] args) {

        WebDriverManager.chromedriver().setup();

        // Cria uma instância do WebDriver
        WebDriver driver = new ChromeDriver();

        try {
            // Acesse o site da WEG
            driver.get("https://www.weg.net/institutional/BR/pt/");

            // buscar um elemento (como um botão ou link) na página
            WebElement searchButton = driver.findElement(By.linkText("Saiba mais"));
            searchButton.click(); // Clica no botão de "Nossos Produtos"

            // Outra ação: pegar o título da página e imprimir
            System.out.println("Título da nova página: " + driver.getTitle());

        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            // Feche o navegador
            driver.quit();
        }
    }
  }



### Documentação do Intellij:
https://www.jetbrains.com/help/idea/selenium.html


## IDE
